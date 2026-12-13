---
layout: default
title:  "Extensibility- Add New Element Wait Methods"
excerpt: "Learn how to extend BELLATRIX adding new element wait methods."
date:   2018-06-23 06:50:17 +0200
parent: desktop-automation
permalink: /desktop-automation/extensibility-add-new-element-wait-methods/
anchors:
  introduction: Introduction
  example: Example
  usage: Usage
---
Introduction
------------
Imagine that you want to wait for an element to have a specific content. First, you need to create a new wait strategy class that extends the **WaitStrategy** base class.

Example
-------
```java
public class ToHaveSpecificContentWaitStrategy extends WaitStrategy {
    private final String elementContent;

    public ToHaveSpecificContentWaitStrategy(String elementContent) {
        timeoutInterval = ConfigurationService.get(DesktopSettings.class).getTimeoutSettings().getElementToHaveContentTimeout();
        sleepInterval = ConfigurationService.get(DesktopSettings.class).getTimeoutSettings().getSleepInterval();
        this.elementContent = elementContent;
    }

    public ToHaveSpecificContentWaitStrategy(String elementContent, long timeoutIntervalSeconds, long sleepIntervalSeconds) {
        super(timeoutIntervalSeconds, sleepIntervalSeconds);
        this.elementContent = elementContent;
    }

    public static ToHaveSpecificContentWaitStrategy of(String elementContent) {
        return new ToHaveSpecificContentWaitStrategy(elementContent);
    }

    @Override
    public <TFindStrategy extends FindStrategy> void waitUntil(TFindStrategy findStrategy) {
        Function<WebDriver, Boolean> func = (w) -> elementHasSpecificContent(DriverService.getWrappedDriver(), findStrategy);
        waitUntil(func);
    }

    private <TFindStrategy extends FindStrategy> boolean elementHasSpecificContent(WindowsDriver searchContext, TFindStrategy findStrategy) {
        try {
            var element = findStrategy.findElement(searchContext);
            return element != null && element.getText().equals(elementContent);
        } catch (Exception e) {
            return false;
        }
    }
}
```
Find the element and check its current text. The protected **waitUntil** method of the base class will wait until the text matches in the specified time. The default constructor reads the timeout and the sleep interval from the **elementToHaveContentTimeout** and **sleepInterval** keys of the **timeoutSettings** section in **testFrameworkSettings.\<env\>.json**. The second constructor lets you pass them explicitly in seconds.

The next and final step is to pass the new wait strategy to the component's **ensureState** method. The static **of** factory method makes the call shorter. BELLATRIX applies all wait strategies added this way the next time the component looks up its native element.

Usage
------------
```java
public class AddNewElementWaitMethodsTests extends DesktopTest {
    @Test
    public void messageChanged_When_ButtonHovered_Wpf() {
        var button = app().create().byName(Button.class, "E Button");
        button.ensureState(ToHaveSpecificContentWaitStrategy.of("E Button"));

        button.hover();

        var label = app().create().byAutomationId(Label.class, "ResultLabelId");
        Assert.assertEquals(label.getText(), "ebuttonHovered");
    }
}
```
Import your wait strategy class like any other Java class. After that, you can use the new wait method as it was originally part of BELLATRIX.
```java
var button = app().create().byName(Button.class, "E Button");
button.ensureState(ToHaveSpecificContentWaitStrategy.of("E Button"));
```

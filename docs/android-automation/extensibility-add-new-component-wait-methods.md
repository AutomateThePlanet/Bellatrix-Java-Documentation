---
layout: default
title:  "Extensibility – Add New Component Wait Methods"
excerpt: "Learn how to extend BELLATRIX adding new component wait methods."
date:   2018-06-23 06:50:17 +0200
parent: android-automation
permalink: /android-automation/extensibility-add-new-component-wait-methods/
anchors:
  introduction: Introduction
  example: Example
  usage: Usage
---
Introduction
------------
Imagine that you want to wait for an element to have a specific content. First, you need to create a new wait strategy class that extends the **WaitStrategy** class.

Example
-------
```java
public class ToHaveSpecificContentWaitStrategy extends WaitStrategy {
    private final String elementContent;

    public ToHaveSpecificContentWaitStrategy(String elementContent) {
        timeoutInterval = ConfigurationService.get(AndroidSettings.class).getTimeoutSettings().getElementToHaveContentTimeout();
        sleepInterval = ConfigurationService.get(AndroidSettings.class).getTimeoutSettings().getSleepInterval();
        this.elementContent = elementContent;
    }

    public static ToHaveSpecificContentWaitStrategy of(String elementContent) {
        return new ToHaveSpecificContentWaitStrategy(elementContent);
    }

    @Override
    public <TFindStrategy extends FindStrategy> void waitUntil(TFindStrategy findStrategy) {
        Function<WebDriver, Boolean> func = (w) -> elementHasSpecificContent(DriverService.getWrappedAndroidDriver(), findStrategy);
        waitUntil(func);
    }

    private <TFindStrategy extends FindStrategy> Boolean elementHasSpecificContent(AndroidDriver driver, TFindStrategy findStrategy) {
        try {
            var element = findStrategy.findElement(driver);
            return element != null && elementContent.equalsIgnoreCase(element.getText());
        } catch (Exception e) {
            return false;
        }
    }
}
```
The constructor reads the timeout and the sleep interval from the **timeoutSettings** section of the **androidSettings** in **testFrameworkSettings.&lt;env&gt;.json**. In the **waitUntil** method, find the element and compare its text with the expected content, ignoring case. The internal **waitUntil** will wait until the condition is true in the specified time.

After **ToHaveSpecificContentWaitStrategy** is created, pass an instance of it to the component's **ensureState** method.

Usage
------------
```java
public class AddNewComponentWaitMethodsTests extends AndroidTest {
    @Test
    public void buttonClicked_When_ButtonHasSpecificContent() {
        var button = app().create().byIdContaining(Button.class, "button");

        button.ensureState(ToHaveSpecificContentWaitStrategy.of("Save"));
        button.click();
    }
}
```
After that, you can use the new wait strategy as it was originally part of BELLATRIX. BELLATRIX runs it the next time the component is located, before the action.
```java
var button = app().create().byIdContaining(Button.class, "button");
button.ensureState(ToHaveSpecificContentWaitStrategy.of("Save"));
```

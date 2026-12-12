---
layout: default
title:  "Extensibility- Add New Find Locators"
excerpt: "Learn how to extend BELLATRIX adding new custom find locators."
date:   2018-11-23 06:50:17 +0200
parent: ios-automation
permalink: /ios-automation/extensibility-add-new-find-locators/
anchors:
  introduction: Introduction
  example: Example
  usage: Usage
---
Introduction
------------
Imagine that you want to create a new locator for finding all elements with name starting with specific value. First, you need to create a new class that extends the **FindStrategy** class.

Example
-------
```java
public class NameStartingWithFindStrategy extends FindStrategy {
    public NameStartingWithFindStrategy(String value) {
        super(value);
    }

    @Override
    public WebElement findElement(IOSDriver driver) {
        return driver.findElement(convert());
    }

    @Override
    public List<WebElement> findAllElements(IOSDriver driver) {
        return driver.findElements(convert());
    }

    @Override
    public WebElement findElement(WebElement element) {
        return element.findElement(convert());
    }

    @Override
    public List<WebElement> findAllElements(WebElement element) {
        return element.findElements(convert());
    }

    @Override
    public String toString() {
        return String.format("name starting with = %s", getValue());
    }

    private By convert() {
        return By.xpath(String.format("//*[starts-with(@name, '%s')]", getValue()));
    }
}
```
We override all four abstract methods of **FindStrategy** (finding one or all elements from the driver or from a parent element) and use an XPath expression for finding an element with name starting with the given value.

You do not need any extra wrapper methods to use the new locator. Pass an instance of it to the generic **by** and **allBy** methods of the component create service:
```java
var button = app().create().by(Button.class, new NameStartingWithFindStrategy("Compute"));
var buttons = app().create().allBy(Button.class, new NameStartingWithFindStrategy("Compute"));
```
To find elements inside an existing component, pass the class of the new find strategy and its constructor arguments to the component's **create** and **createAll** methods:
```java
var childButton = parent.create(NameStartingWithFindStrategy.class, Button.class, "Compute");
var childButtons = parent.createAll(NameStartingWithFindStrategy.class, Button.class, "Compute");
```

Usage
------------
```java
@ExecutionApp(lifecycle = Lifecycle.RESTART_EVERY_TIME)
public class AddNewFindLocatorsTests extends IOSTest {
    @Test
    public void buttonClicked_When_CallClickMethod() {
        var button = app().create().by(Button.class, new NameStartingWithFindStrategy("Compute"));

        button.click();
    }
}
```
After that, you can use the new locator as it was originally part of BELLATRIX.
```java
var button = app().create().by(Button.class, new NameStartingWithFindStrategy("Compute"));
```

---
layout: default
title:  "Extensibility – Add New Find Locators"
excerpt: "Learn how to extend BELLATRIX adding new custom find locators."
date:   2018-10-23 06:50:17 +0200
parent: android-automation
permalink: /android-automation/extensibility-add-new-find-locators/
anchors:
  introduction: Introduction
  example: Example
  usage: Usage
---
Introduction
------------
Imagine that you want to create a new locator for finding all components with ID starting with specific value. First, you need to create a new 'FindStrategy' class.

Example
-------
```java
public class IdStartingWithFindStrategy extends FindStrategy {
    public IdStartingWithFindStrategy(String value) {
        super(value);
    }

    @Override
    public WebElement findElement(AndroidDriver driver) {
        return driver.findElement(AppiumBy.androidUIAutomator(getUiSelector()));
    }

    @Override
    public List<WebElement> findAllElements(AndroidDriver driver) {
        return driver.findElements(AppiumBy.androidUIAutomator(getUiSelector()));
    }

    @Override
    public WebElement findElement(WebElement element) {
        return element.findElement(By.xpath(getXPath()));
    }

    @Override
    public List<WebElement> findAllElements(WebElement element) {
        return element.findElements(By.xpath(getXPath()));
    }

    @Override
    public String toString() {
        return String.format("id starting with %s", getValue());
    }

    private String getUiSelector() {
        return String.format("new UiSelector().resourceIdMatches(\"%s.*\");", getValue());
    }

    private String getXPath() {
        return String.format(".//*[starts-with(@resource-id, '%s')]", getValue());
    }
}
```
An Android **FindStrategy** implements four methods: **findElement** and **findAllElements** that search from the driver, and the same two methods that search inside another element. For the driver searches we use an Appium **AppiumBy.androidUIAutomator** locator, so in this case we implement our requirements through Android UI Automator. For the searches inside another element we use a relative XPath expression.

Usage
------------
```java
public class AddNewFindLocatorsTests extends AndroidTest {
    @Test
    public void buttonClicked_When_CallClickMethod() {
        var button = app().create().by(Button.class, new IdStartingWithFindStrategy("button"));

        button.click();
    }
}
```
You can use the new **FindStrategy** in the default **create().by** and **create().allBy** methods like in this example:
```java
var button = app().create().by(Button.class, new IdStartingWithFindStrategy("button"));
```

To search inside another component, pass the strategy class and its constructor argument to the component's **create** and **createAll** methods. BELLATRIX creates the strategy for you, so its constructor must be public.
```java
var mainView = app().create().byId(AndroidComponent.class, "android:id/content");
var button = mainView.create(IdStartingWithFindStrategy.class, Button.class, "button");
var buttons = mainView.createAll(IdStartingWithFindStrategy.class, Button.class, "button");
```

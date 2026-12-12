---
layout: default
title:  "Extensibility- Add New Find Locators"
excerpt: "Learn how to extend BELLATRIX adding new custom find locators."
date:   2018-06-23 06:50:17 +0200
parent: desktop-automation
permalink: /desktop-automation/extensibility-add-new-find-locators/
anchors:
  introduction: Introduction
  example: Example
  usage: Usage
---
Introduction
------------
Imagine that you want to create a new locator for finding all elements with a name starting with specific value. First, you need to create a new class that extends the **FindStrategy** base class.

Example
-------
```java
public class NameStartingWithFindStrategy extends FindStrategy {
    private static final String XPATH_STARTING_WITH_EXPRESSION = "//*[starts-with(@Name, '%s')]";

    public NameStartingWithFindStrategy(String value) {
        super(value);
    }

    @Override
    public WebElement findElement(WindowsDriver driver) {
        return driver.findElement(By.xpath(String.format(XPATH_STARTING_WITH_EXPRESSION, getValue())));
    }

    @Override
    public List<WebElement> findAllElements(WindowsDriver driver) {
        return driver.findElements(By.xpath(String.format(XPATH_STARTING_WITH_EXPRESSION, getValue())));
    }

    @Override
    public WebElement findElement(WebElement element) {
        return element.findElement(By.xpath(String.format(XPATH_STARTING_WITH_EXPRESSION, getValue())));
    }

    @Override
    public List<WebElement> findAllElements(WebElement element) {
        return element.findElements(By.xpath(String.format(XPATH_STARTING_WITH_EXPRESSION, getValue())));
    }

    @Override
    public String toString() {
        return String.format("name starting with %s", getValue());
    }
}
```
We override all abstract methods and use an XPath expression for finding an element with a name starting with the given value. The first two methods search from the root of the app through the **WindowsDriver**, the last two search inside a parent element.

You do not need extra helper methods to use the new locator. The **ComponentCreateService** returned by **app().create()** accepts any find strategy instance in its **by** and **allBy** methods.

```java
var buttons = app().create().allBy(Button.class, new NameStartingWithFindStrategy("E"));
```

You can also pass the find strategy class and its constructor arguments. Every desktop component offers the same **create** and **createAll** methods for finding child components inside it. In the snippet below **parent** is a component you already created.

```java
var button = app().create().create(NameStartingWithFindStrategy.class, Button.class, "E Button");
var childButton = parent.create(NameStartingWithFindStrategy.class, Button.class, "E Button");
var childButtons = parent.createAll(NameStartingWithFindStrategy.class, Button.class, "E");
```

Usage
------------
```java
public class AddNewFindLocatorsTests extends DesktopTest {
    @Test
    public void messageChanged_When_ButtonHovered_Wpf() {
        var button = app().create().by(Button.class, new NameStartingWithFindStrategy("E Button"));

        button.hover();

        var label = app().create().byAutomationId(Label.class, "ResultLabelId");
        Assert.assertEquals(label.getText(), "ebuttonHovered");
    }
}
```
Import your find strategy class like any other Java class. After that, you can use the new locator as it was originally part of BELLATRIX.
```java
var button = app().create().by(Button.class, new NameStartingWithFindStrategy("E Button"));
```

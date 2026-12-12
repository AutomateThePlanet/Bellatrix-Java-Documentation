---
layout: default
title:  "Extensibility – Add New Find Locators"
excerpt: "Learn how to extend BELLATRIX adding new custom find locators."
date:   2018-10-23 06:50:17 +0200
parent: web-automation
permalink: /web-automation/extensibility-add-new-find-locators/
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
    public By convert() {
        return By.cssSelector(String.format("[id^='%s']", getValue()));
    }

    @Override
    public String toString() {
        return String.format("id starting with %s", getValue());
    }
}
```
In the **convert** method, we use a standard WebDriver **By** locator, and in this case we implement our requirements through a little CSS.

Usage
------------
```java
public class NewFindLocatorsTests extends WebTest {
    @Test
    public void promotionsPageOpened_When_PromotionsButtonClicked() {
        app().navigate().to("http://demos.bellatrix.solutions/");

        var promotionsLink = app().create().by(Anchor.class, new IdStartingWithFindStrategy("promo"));

        promotionsLink.click();
    }
}
```
You can use the new **FindStrategy** in the default **create().by** and **create().allBy** methods like in this example:
```java
var promotionsLink = app().create().by(Anchor.class, new IdStartingWithFindStrategy("promo"));
```

To find all components that match the new locator, pass it to **create().allBy**:
```java
var promotionLinks = app().create().allBy(Anchor.class, new IdStartingWithFindStrategy("promo"));
```
To search inside another component, pass the strategy class and its constructor argument to the component's **create** and **createAll** methods. BELLATRIX creates the strategy for you, so its constructor must be public.
```java
var mainContent = app().create().byId(Div.class, "main");
var promotionsLink = mainContent.create(IdStartingWithFindStrategy.class, Anchor.class, "promo");
var allPromotionLinks = mainContent.createAll(IdStartingWithFindStrategy.class, Anchor.class, "promo");
```

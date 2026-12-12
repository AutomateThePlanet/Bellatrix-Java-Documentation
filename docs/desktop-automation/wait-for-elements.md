---
layout: default
title:  "Wait for Elements"
excerpt: "Learn how to wait for desktop elements with BELLATRIX desktop module."
date:   2018-06-22 06:50:17 +0200
parent: desktop-automation
permalink: /desktop-automation/wait-for-elements/
anchors:
  example: Example
  explanations: Explanations
---
Example
-------
```java
@Test
@ExecutionApp(appPath = "C:\\demo-apps\\WPFSampleApp.exe", lifecycle = Lifecycle.RESTART_EVERY_TIME)
public void waitForElementToExist_When_ElementIsNotVisibleInitially_Wpf() {
    Button button = app().create().byName(Button.class, "ShowAfterButton").toExist();

    button.click();

    Assert.assertTrue(button.isVisible());
}

@Test
@ExecutionApp(appPath = "C:\\demo-apps\\WPFSampleApp.exe", lifecycle = Lifecycle.RESTART_EVERY_TIME)
public void waitForElementToNotExist_When_ElementIsVisibleInitially_Wpf() {
    var button = app().create().byName(Button.class, "DisappearAfterButton1");

    button.toNotExist().waitToBe();
}
```

Explanations
------------
```java
Button button = app().create().byName(Button.class, "ShowAfterButton").toExist();
button.click();
```
Besides the **to** methods that you can use on component creation, you have a couple of other options if you need to wait for elements. For example, if you want to reuse your element in multiple tests or if you use it through page objects (more about that in later chapters), you may not want to wait for all conditions to be executed every time. Sometimes the mentioned conditions during creation may not be correct for some specific test case. E.g. button wait to be disabled, but in most cases, you need to wait for it to be enabled. To give you more options BELLATRIX has a special method called **waitToBe**. The big difference compared to the **to** methods is that it forces BELLATRIX to locate your element immediately and wait for the condition to be satisfied.
```java
var button = app().create().byName(Button.class, "DisappearAfterButton1");
button.toNotExist().waitToBe();
```
Why we have two syntaxes for almost the same thing? Because sometimes you do not need to perform an action or assertion against the element. In the first example, the button is waited to exist before the click. However, in some cases, you want some element to show up or disappear but not act on it. This means the first syntax does not help you since the element is not searched at all because of the lazy loading.
Using the **waitToBe** method forces BELLATRIX to locate your element and wait for the condition without the need to do an action or assertion.

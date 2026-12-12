---
layout: default
title:  "Touch Actions Service"
excerpt: "Learn how to use BELLATRIX iOS touch actions service."
date:   2018-11-22 06:50:17 +0200
parent: ios-automation
permalink: /ios-automation/touch-actions-service/
anchors:
  example: Example
  explanations: Explanations
---
Example
-------
```java
public class TouchActionsServiceTests extends IOSTest {
    @Test
    public void componentSwiped_When_CallSwipeByCoordinatesMethod() {
        var textField = app().create().byId(TextField.class, "IntegerA");
        var point = textField.getLocation();
        var size = textField.getSize();
        int left = (int)point.getX();
        int top = (int)point.getY();
        int width = (int)size.getWidth();
        int height = (int)size.getHeight();

        app().touch().swipe(left + 5, top + 5, left + width - 5, top + height - 5, 200);

        app().touch().swipe(left + width - 5, top + 5, left + 5, top + height - 5, 2000);
    }

    @Test
    public void componentTapped_When_CallTap() {
        var buttons = app().create().allByClass(Button.class, "XCUIElementTypeButton");

        app().touch().tap(buttons.get(0), 10).perform();
    }

    @Test
    public void componentSwiped_When_CallPressAndReleaseByCoordinates() {
        var component = app().create().byName(IOSComponent.class, "AppElem");
        int end = (int)component.getSize().getWidth();
        int y = (int)component.getLocation().getY();
        int moveTo = end * 9 / 100;

        app().touch().press(moveTo, y).release().perform();
    }

    @Test
    public void pressAndReleasePerformed_When_CallPerformOnStoredService() {
        var component = app().create().byName(IOSComponent.class, "AppElem");
        int end = (int)component.getSize().getWidth();
        int y = (int)component.getLocation().getY();
        int moveTo = end * 9 / 100;

        var touch = app().touch();
        touch.press(moveTo, y).release();
        touch.perform();
    }

    @Test
    public void twoTapsExecutedInOneMultiAction_When_CallPerform() {
        var buttons = app().create().allByClass(Button.class, "XCUIElementTypeButton");

        app().touch()
                .tap(buttons.get(0), 10)
                .tap(buttons.get(1), 10)
                .perform();
    }
}
```

Explanations
------------
BELLATRIX gives you an interface for easier work with touch actions through the **TouchActionsService**, which you get with **app().touch()**. Performing a series of touch actions can be one of the most complicated jobs in automating mobile apps. BELLATRIX touch APIs are simplified and made to be user-friendly as possible. Their usage can eliminate lots of code duplication and boilerplate code.
```java
app().touch().swipe(left + 5, top + 5, left + width - 5, top + height - 5, 200);
```
Performs swipe by using coordinates. The last argument is the duration of the swipe in milliseconds. The swipe is performed right away, so you do not call **perform** after it. The **getLocation** and **getSize** methods of the component return **java.awt** types with **double** getters, which is why the example casts them to **int**.
```java
app().touch().tap(buttons.get(0), 10).perform();
```
Tap 10 times using BELLATRIX UI component directly.
```java
app().touch().press(moveTo, y).release().perform();
```
Performs a series of actions using the component's coordinates.
```java
var touch = app().touch();
touch.press(moveTo, y).release();
touch.perform();
```
Performs multiple actions. Every **press**, **longPress**, **moveTo**, **release** and **tap** call adds an action to the same service instance, and **perform** executes all of them together as one multi action. Each **app().touch()** call returns a new service, so keep the instance in a variable when you add the actions in separate statements.
```java
app().touch()
        .tap(buttons.get(0), 10)
        .tap(buttons.get(1), 10)
        .perform();
```
Executes two taps in one multi action.

---
layout: default
title:  "Locate And Wait Elements"
excerpt: "Learn how to locate and wait desktop elements with BELLATRIX desktop module."
date:   2018-06-22 06:50:17 +0200
parent: desktop-automation
permalink: /desktop-automation/locate-and-wait-elements/
anchors:
  example: Example
  explanations: Explanations
  all-available-tobe-methods: All Available ToBe Methods
  configuration: Configuration
---
Example
-------
```java
@Test
public void messageChanged_When_ButtonHovered_Wpf() {
    Button button = app().create().byName(Button.class, "E Button").toBeVisible();

    button.hover();

    Label label = app().create().byAutomationId(Label.class, "ResultLabelId").toHaveContent(40, 1);
    Assert.assertEquals(label.getText(), "ebuttonHovered");
}
```

Explanations
------------
```java
Button button = app().create().byName(Button.class, "E Button").toBeVisible();
```
Sometimes you need to perform an action against an element only when a specific condition is true. As mentioned in previous part of the guide, BELLATRIX by default always waits for elements to exist. However, sometimes this may not be enough. For example, you may want to click on a button once it is clickable. It may be disabled at the beginning of the tests because some validation is not met. Your test fulfil the initial condition and if you use vanilla WebDriver the test most probably fails because WebDriver clicks too fast before your button is enabled by your code. So we created additional syntax sugar methods to help you deal with this. You can use the component "**to**" methods after the **app().create().by** methods. You can chain multiple of these methods:
```java
Button button = app().create().byName(Button.class, "E Button").toExist().toBeClickable();
```
The **to** methods are generic, so assign the result to a variable of the component type (as above) instead of using **var**, to keep the component specific methods such as **getText()**.

**Note**: *Since BELLATRIX, elements creation logic is lazy loading as mentioned before, BELLATRIX waits for the conditions to be true on the first action you perform with the element.*

**Note**: *Keep in mind that with this syntax these conditions are checked everytime you perform an action with the element. Which can lead to small execution delays.*

```java
Label label = app().create().byAutomationId(Label.class, "ResultLabelId").toHaveContent(40, 1);
```
You can always override the timeout settings for each method. The first value is the timeout in seconds and the second one controls how often (in seconds) the engine checks the condition.

All Available ToBe Methods
--------------------------
### toExist ###
```java
app().create().byName(Button.class, "E Button").toExist();
```
Waits for the element to exist on the screen. BELLATRIX always does it by default. But if you use another **to** method you need to add it again since you have to override the default behaviour.
### toNotExist ###
```java
app().create().byName(Button.class, "DisappearAfterButton").toNotExist();
```
Waits for the element to disappear. Usually, we use in assertion methods.
### toBeVisible ###
```java
app().create().byName(Button.class, "E Button").toBeVisible();
```
Waits for the element to be visible.
### toNotBeVisible ###
```java
app().create().byName(Button.class, "DisappearAfterButton").toNotBeVisible();
```
Waits for the element to be invisible.
### toBeClickable ###
```java
app().create().byName(Button.class, "E Button").toBeClickable();
```
Waits for the element to be clickable (may be disabled at first).
### toHaveContent ###
```java
app().create().byName(Button.class, "E Button").toHaveContent();
```
Waits for the element to have some content in it. For example, some validation label.
### toBeDisabled ###
```java
app().create().byName(Button.class, "D Button").toBeDisabled();
```
Waits for the element to be disabled.

Configuration
-------------
The default timeouts that BELLATRIX use are placed inside the **testFrameworkSettings.\<env\>.json** file. Inside it, in the **desktopSettings** section, is the **timeoutSettings** section. All values are in seconds.
```json
"desktopSettings": {
    "timeoutSettings": {
        "sleepInterval": "1",
        "elementToBeVisibleTimeout": "30",
        "elementToExistTimeout": "30",
        "elementToNotExistTimeout": "30",
        "elementToBeClickableTimeout": "30",
        "elementNotToBeVisibleTimeout": "30",
        "elementToHaveContentTimeout": "15"
    }
}
```

---
layout: default
title:  "Validate Assertions"
excerpt: "Learn how to use BELLATRIX Validate assertion methods."
date:   2018-11-22 06:50:17 +0200
parent: ios-automation
permalink: /ios-automation/Validate-assertions/
anchors:
  example: Example
  explanations: Explanations
---
Example
-------
```java
@Test
public void commonAssertionsIOSControls() {
    var button = app().create().byName(Button.class, "ComputeSumButton");

    button.click();

    button.validateNotDisabled();

    var password = app().create().byId(PasswordField.class, "IntegerB");

    password.setPassword("9");

    var textField = app().create().byId(TextField.class, "IntegerA");

    textField.setText("1");

    textField.validateTextIs("1");

    var checkBox = app().create().byIOSNsPredicate(CheckBox.class,
            "type == \"XCUIElementTypeSwitch\" AND name == \"All-day\"");

    checkBox.check();

    checkBox.validateIsChecked();

    var radioButton = app().create().byIOSNsPredicate(RadioButton.class,
            "type == \"XCUIElementTypeSwitch\" AND name == \"All-day\"");

    radioButton.click();

    radioButton.validateIsChecked();
}
```

Explanations
------------
```java
button.validateNotDisabled();
// Assert.assertFalse(button.isDisabled());
```
We can assert whether the control is disabled. The different BELLATRIX iOS component classes contain lots of these methods which are a representation of the most important app element attributes. The biggest drawback of using vanilla assertions is that the messages displayed on failure are not meaningful at all. If the commented assertion fails the following message is displayed:
```text
expected [false] but found [true]
```
You can guess what happened, but you do not have information which element failed and on which screen. If we use the **validate** methods and the check does not pass, BELLATRIX fails the test with a meaningful message that names the component and its locator:
```text
The Button (name = ComputeSumButton) should be 'disabled' but was. The test failed
```
```java
var checkBox = app().create().byIOSNsPredicate(CheckBox.class,
        "type == \"XCUIElementTypeSwitch\" AND name == \"All-day\"");
checkBox.validateIsChecked();
```
Here we assert that the checkbox is checked. With **Assert.assertTrue(checkBox.isChecked())** on fail the following message is displayed: "*expected [true] but found [false]*". Cannot learn much about what happened. Now if we use the **validateIsChecked** method and the assertion does not succeed the following error message is displayed:
```text
The CheckBox (IOSNsPredicate = type == "XCUIElementTypeSwitch" AND name == "All-day") should be 'checked' but wasn't. The test failed
```
```java
var textField = app().create().byId(TextField.class, "IntegerA");
textField.validateTextIs("1");
```
Assert that the proper text is set.
```json
"iOSSettings": {
    "timeoutSettings": {
        "sleepInterval": "1",
        "validationsTimeout": "30"
    }
}
```
All **validate** methods use the **validationsTimeout** (in seconds) and the **sleepInterval** (period for checking again) from the **timeoutSettings** in the **iOSSettings** section of **testFrameworkSettings.\<env\>.json**.

**Note**: BELLATRIX provides you with a full BDD logging support for **validate** assertions and gives you a way to hook your logic in multiple places.

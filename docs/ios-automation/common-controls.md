---
layout: default
title:  "Common Controls"
excerpt: "Learn how to use BELLATRIX common iOS controls."
date:   2018-06-22 06:50:17 +0200
parent: ios-automation
permalink: /ios-automation/common-controls/
anchors:
  example: Example
  explanations: Explanations
  full-list-of-all-supported-ios-controls: List of All iOS Controls
---
Example
-------
```java
@Test
public void commonActionsWithIOSControls() {
    var button = app().create().byName(Button.class, "ComputeSumButton");

    button.click();

    var seekBar = app().create().byName(SeekBar.class, "AppElem");

    seekBar.set(9.0);

    seekBar.toExist().waitToBe();

    var password = app().create().byId(PasswordField.class, "IntegerB");

    password.setPassword("9");

    var textField = app().create().byId(TextField.class, "IntegerA");

    textField.setText("1");

    Assert.assertEquals(textField.getText(), "1");

    var checkBox = app().create().byIOSNsPredicate(CheckBox.class, "type == \"XCUIElementTypeSwitch\" AND name == \"All-day\"");

    checkBox.check();

    Assert.assertTrue(checkBox.isChecked());

    checkBox.uncheck();

    Assert.assertFalse(checkBox.isChecked());

    var radioButton = app().create().byIOSNsPredicate(RadioButton.class, "type == \"XCUIElementTypeSwitch\" AND name == \"All-day\"");

    Assert.assertFalse(radioButton.isChecked());

    radioButton.click();

    Assert.assertTrue(radioButton.isChecked());
}
```

Explanations
------------
As mentioned before BELLATRIX exposes 15+ iOS controls. All of them implement Proxy design pattern which means that they are not located immediately when they are created. Another benefit is that each of them includes only the actions that you should be able to do with the specific control and nothing more. For example, you cannot type into a button. Moreover, this way all of the actions has meaningful names- **setText** not **sendKeys** as in vanilla WebDriver.
```java
var button = app().create().byName(Button.class, "ComputeSumButton");
```
The create methods accept the class of the iOS control as their first argument. Then only the methods for this specific control are accessible. Here we tell BELLATRIX to find your element by name equals the value 'ComputeSumButton'.
```java
button.click();
```
Clicking the button. At this moment BELLATRIX locates the element.
```java
var seekBar = app().create().byName(SeekBar.class, "AppElem");
seekBar.set(9.0);
```
Moves the seekbar to the given percentage of its width.
```java
seekBar.toExist().waitToBe();
```
Wait for the element to exist.
```java
var password = app().create().byId(PasswordField.class, "IntegerB");
password.setPassword("9");
```
Instead of using the non-meaningful method **sendKeys**, BELLATRIX gives you more readable tests through proper methods names. In this case, we set the text in the password field using the **setPassword** method and **setText** for regular text fields.
```java
var checkBox = app().create().byIOSNsPredicate(CheckBox.class, "type == \"XCUIElementTypeSwitch\" AND name == \"All-day\"");
checkBox.check();
checkBox.uncheck();
```
Checking and unchecking the checkbox with **IOSNsPredicate** = **'type == "XCUIElementTypeSwitch" AND name == "All-day"'**.
```java
Assert.assertTrue(checkBox.isChecked());
```
Asserting whether the check was successful.
```java
var radioButton = app().create().byIOSNsPredicate(RadioButton.class, "type == \"XCUIElementTypeSwitch\" AND name == \"All-day\"");
radioButton.click();
```
Select the radio button.
```java
Assert.assertTrue(radioButton.isChecked());
```
Most iOS controls have methods such as **isChecked()** and **isDisabled()** that let you check their state.

Full List of All Supported iOS Controls
---------------------------------------
### IOSComponent ###
- getFindStrategy
- getAttribute
- create, createByName, createById, createByIOSNsPredicate and the other create methods
- createAll, createAllByName, createAllById, createAllByIOSNsPredicate and the other createAll methods
- toExist, toNotExist, toBeVisible, toNotBeVisible, toBeClickable, toBeDisabled, toHaveContent
- waitToBe
- hover
- getComponentName
- getLocation
- getSize

**Note**: *All other controls have access to the above methods*

Component | Available methods
------------ | -------------
Button | click, getText, isDisabled
CheckBox | check, uncheck, getText, isDisabled, isChecked
ComboBox | selectByText, getText, isDisabled
Grid | getAll
Image | same as IOSComponent
ImageButton | click, getText, isDisabled
Label | getText
NumberInput | setNumber, getNumber, isDisabled
PasswordField | getPassword, setPassword, isDisabled
Progress | isDisabled
RadioButton | click, isDisabled, isChecked, getText
RadioGroup | clickByText, clickByIndex, getChecked, getAll
SeekBar | set, isDisabled
Tabs | getAll
TextField | setText, getText, isDisabled
ToggleButton | turnOn, turnOff, getText, isDisabled, isOn

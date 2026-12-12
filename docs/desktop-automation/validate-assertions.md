---
layout: default
title:  "Validate Assertions"
excerpt: "Learn how to use BELLATRIX Validate assertion methods."
date:   2018-06-22 06:50:17 +0200
parent: desktop-automation
permalink: /desktop-automation/Validate-assertions/
anchors:
  example: Example
  explanations: Explanations
---
Example
-------
```java
@Test
public void commonActionsWithDesktopControls_Wpf() {
    var button = app().create().byName(Button.class, "E Button");

    button.validateNotDisabled();

    var checkBox = app().create().byName(CheckBox.class, "BellaCheckBox");

    checkBox.check();

    checkBox.validateIsChecked();

    var comboBox = app().create().byAutomationId(ComboBox.class, "select");

    comboBox.selectByText("Item2");

    comboBox.validateTextIs("Item2");

    var radioButton = app().create().byName(RadioButton.class, "RadioButton");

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
We can assert whether the control is disabled. The different BELLATRIX desktop component classes contain lots of these methods which are a representation of the most important app element attributes. The biggest drawback of using vanilla assertions is that the messages displayed on failure are not meaningful at all. This is so because most unit testing frameworks are created for much simpler and shorter unit tests. If the commented assertion fails the following message is displayed: "*expected [false] but found [true]*". You can guess what happened, but you do not have information which element failed and on which page.
If we use the **validate** methods and the condition is not met, BELLATRIX fails the test with an **AssertionError** that names the component and its locator.
```java
var checkBox = app().create().byName(CheckBox.class, "BellaCheckBox");

checkBox.validateIsChecked();
```
Here we assert that the checkbox is checked. With a normal assertion, on fail the following message is displayed: "*expected [true] but found [false]*". Cannot learn much about what happened.
Now if we use the **validateIsChecked** method and the assertion does not succeed the following error message is displayed: "*The CheckBox (name = BellaCheckBox) should be 'checked' but wasn't. The test failed*"
```java
var comboBox = app().create().byAutomationId(ComboBox.class, "select");
comboBox.validateTextIs("Item2");
```
Assert that the proper item is selected from the combobox items.
```java
var radioButton = app().create().byName(RadioButton.class, "RadioButton");
radioButton.validateIsChecked();
```
The validate methods do not accept a timeout argument. How long BELLATRIX waits before it fails the validation is controlled by the **validationsTimeout** and **sleepInterval** values (in seconds) in the **desktopSettings.timeoutSettings** section of the **testFrameworkSettings.\<env\>.json** file.
BELLATRIX provides you with a full BDD logging support for **validate** assertions and gives you a way to hook your logic in multiple places.

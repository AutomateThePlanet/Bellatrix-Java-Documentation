---
layout: default
title:  "Normal Assertions"
excerpt: "Learn how to use normal assertion methods in BELLATRIX tests."
date:   2018-11-22 06:50:17 +0200
parent: ios-automation
permalink: /ios-automation/normal-assertions/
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

    Assert.assertFalse(button.isDisabled());

    var password = app().create().byId(PasswordField.class, "IntegerB");

    password.setPassword("9");

    var textField = app().create().byId(TextField.class, "IntegerA");

    textField.setText("1");

    Assert.assertEquals(textField.getText(), "1");

    var checkBox = app().create().byIOSNsPredicate(CheckBox.class,
            "type == \"XCUIElementTypeSwitch\" AND name == \"All-day\"");

    checkBox.check();

    Assert.assertTrue(checkBox.isChecked());

    checkBox.uncheck();

    Assert.assertFalse(checkBox.isChecked());

    var radioButton = app().create().byIOSNsPredicate(RadioButton.class,
            "type == \"XCUIElementTypeSwitch\" AND name == \"All-day\"");

    radioButton.click();

    Assert.assertTrue(radioButton.isChecked());

    SoftAssert multipleAssert = new SoftAssert();
    multipleAssert.assertTrue(radioButton.isChecked());
    multipleAssert.assertFalse(button.isDisabled());
    multipleAssert.assertAll();
}
```

Explanations
------------
```java
Assert.assertFalse(button.isDisabled());
```
We can assert whether the control is disabled. The different BELLATRIX iOS component classes contain lots of these methods which are a representation of the most important app element attributes. The biggest drawback of using vanilla assertions is that the messages displayed on failure are not meaningful at all. This is so because most unit testing frameworks are created for much simpler and shorter unit tests. In next chapter, there is information how BELLATRIX solves the problems with the introduction of **validate** methods. If the below assertion fails the following message is displayed:
```text
expected [false] but found [true]
```
You can guess what happened, but you do not have information which element failed and on which screen.
```java
Assert.assertTrue(checkBox.isChecked());
```
Asserts that the checkbox is checked. On fail the following message is displayed:
```text
expected [true] but found [false]
```
Cannot learn much about what happened.
```java
Assert.assertEquals(textField.getText(), "1");
```
Assert the correct text is set.
```java
Assert.assertTrue(radioButton.isChecked());
```
Assert that the radio button is clicked.
```java
SoftAssert multipleAssert = new SoftAssert();
multipleAssert.assertTrue(radioButton.isChecked());
multipleAssert.assertFalse(button.isDisabled());
multipleAssert.assertAll();
```
You can execute multiple assertions failing only once viewing all results. TestNG's **SoftAssert** collects the failures and reports them together when **assertAll** is called.

One more thing you need to keep in mind is that normal assertion methods do not include BDD logging and any available hooks. BELLATRIX provides you with a full BDD logging support for **validate** assertions and gives you a way to hook your logic in multiple places.

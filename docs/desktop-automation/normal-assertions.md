---
layout: default
title:  "Normal Assertions"
excerpt: "Learn how to use normal assertion methods in BELLATRIX tests."
date:   2018-06-22 06:50:17 +0200
parent: desktop-automation
permalink: /desktop-automation/normal-assertions/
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

    Assert.assertFalse(button.isDisabled());

    var checkBox = app().create().byName(CheckBox.class, "BellaCheckBox");

    checkBox.check();

    Assert.assertTrue(checkBox.isChecked());

    var comboBox = app().create().byAutomationId(ComboBox.class, "select");

    comboBox.selectByText("Item2");

    Assert.assertEquals(comboBox.getText(), "Item2");

    var label = app().create().byAutomationId(Label.class, "ResultLabelId");

    Assert.assertTrue(label.isVisible());

    var radioButton = app().create().byName(RadioButton.class, "RadioButton");

    radioButton.click();

    Assert.assertTrue(radioButton.isChecked());

    SoftAssert softAssert = new SoftAssert();
    softAssert.assertTrue(radioButton.isChecked());
    softAssert.assertEquals(comboBox.getText(), "Item2");
    softAssert.assertAll();
}
```

Explanations
------------
```java
Assert.assertFalse(button.isDisabled());
```
We can assert whether the control is disabled. The different BELLATRIX desktop component classes contain lots of these methods which are a representation of the most important app element attributes. The biggest drawback of using vanilla assertions is that the messages displayed on failure are not meaningful at all. This is so because most unit testing frameworks are created for much simpler and shorter unit tests. In next chapter, there is information how BELLATRIX solves the problems with the introduction of **validate** methods.
If the below assertion fails the following message is displayed:
```text
expected [false] but found [true]
```
You can guess what happened, but you do not have information which element failed and on which page.
```java
Assert.assertTrue(checkBox.isChecked());
```
Here we assert that the checkbox is checked. On fail the following message is displayed:
```text
expected [true] but found [false]
```
Cannot learn much about what happened.
```java
Assert.assertEquals(comboBox.getText(), "Item2");
```
Assert that the proper item is selected from the combobox items.
```java
Assert.assertTrue(label.isVisible());
```
See if the element is visible or not using the **isVisible** method.
```java
Assert.assertTrue(radioButton.isChecked());
```
Assert that the radio button is clicked.
```java
SoftAssert softAssert = new SoftAssert();
softAssert.assertTrue(radioButton.isChecked());
softAssert.assertEquals(comboBox.getText(), "Item2");
softAssert.assertAll();
```
You can execute multiple assertions with TestNG's **SoftAssert**, failing only once (on **assertAll()**) and viewing all results.

One more thing you need to keep in mind is that normal assertion methods do not include BDD logging and any available hooks. BELLATRIX provides you with a full BDD logging support for **validate** assertions and gives you a way to hook your logic in multiple places.

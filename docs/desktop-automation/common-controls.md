---
layout: default
title:  "Common Controls"
excerpt: "Learn how to use the BELLATRIX desktop components."
date:   2018-10-22 06:50:17 +0200
parent: desktop-automation
permalink: /desktop-automation/common-controls/
anchors:
  example: Example
  explanations: Explanations
  list-of-all-desktop-components: List of All Desktop Components
---
Example
-------
```java
public class CommonControlsTests extends DesktopTest {
    @Test
    public void commonActionsWithDesktopControls_Wpf() {
        var checkBox = app().create().byName(CheckBox.class, "BellaCheckBox");
        checkBox.check();
        Assert.assertTrue(checkBox.isChecked());

        var comboBox = app().create().byAutomationId(ComboBox.class, "select");
        comboBox.selectByText("Item2");
        Assert.assertEquals(comboBox.getText(), "Item2");

        var textField = app().create().byAutomationId(TextField.class, "textBox");
        textField.setText("BELLATRIX");
        Assert.assertEquals(textField.getText(), "BELLATRIX");

        var radioButton = app().create().byName(RadioButton.class, "RadioButton");
        radioButton.click();
        Assert.assertTrue(radioButton.isChecked());

        var button = app().create().byName(Button.class, "E Button");
        Assert.assertFalse(button.isDisabled());
        button.click();

        var label = app().create().byAutomationId(Label.class, "ResultLabelId");
        Assert.assertTrue(label.isVisible());
    }
}
```

Explanations
------------
The test class has no **@ExecutionApp** annotation, so BELLATRIX starts the app set in **defaultAppPath** in **testFrameworkSettings.\<env\>.json**, the WPF sample app at `${user.home}/WPFSampleApp.exe` (see [Control App](../control-app/)).
BELLATRIX gives you a dedicated class for each common desktop control. All of them extend **DesktopComponent** and implement the Proxy design pattern, which means that they are not located immediately when they are created, only when you perform the first action on them. Each class exposes only the actions that make sense for the control: you can **check** a **CheckBox**, but you cannot type into a **Button**.
```java
var checkBox = app().create().byName(CheckBox.class, "BellaCheckBox");
checkBox.check();
```
The create methods take the component class as their first argument, so only the methods of this control are available. Here we tell BELLATRIX to find the check box by name. The other create methods are described in [Locate Components](../locate-elements/).
```java
comboBox.selectByText("Item2");
Assert.assertEquals(comboBox.getText(), "Item2");
```
Selects an item of the combo box by its text and reads the current text back.
```java
Assert.assertFalse(button.isDisabled());
```
Most controls tell you whether they are disabled through **isDisabled**, and every component has **isVisible**. More on asserting these values is in [Normal Assertions](../normal-assertions/).

List of All Desktop Components
------------------------------
All classes are in the **solutions.bellatrix.desktop.components** package.

| Component | Main methods |
|---|---|
| `Anchor` | `click()`, `getText()` |
| `Button` | `click()`, `getText()`, `isDisabled()` |
| `CheckBox` | `check()`, `uncheck()`, `isChecked()`, `isDisabled()` |
| `ComboBox` | `selectByText(String)`, `getText()`, `isDisabled()` |
| `DateInput` | `setDate(int year, int month, int day)`, `getDate()`, `isDisabled()` |
| `Expander` | `click()`, `isDisabled()` |
| `Image` | methods of `DesktopComponent` only |
| `Label` | `getText()` |
| `ListBox` | `isDisabled()` |
| `Menu` | methods of `DesktopComponent` only |
| `PasswordField` | `setPassword(String)`, `getPassword()`, `isDisabled()` |
| `Progress` | methods of `DesktopComponent` only |
| `RadioButton` | `click()`, `isChecked()`, `isDisabled()` |
| `Tabs` | methods of `DesktopComponent` only |
| `TextArea` | `setText(String)`, `getText()`, `isDisabled()` |
| `TextField` | `setText(String)`, `getText()`, `isDisabled()` |
| `TimeInput` | `setTime(int hours, int minutes)`, `getTime()`, `isDisabled()` |

Every component also inherits the **DesktopComponent** methods, for example **hover()**, **isVisible()**, **getAttribute(String)**, **getLocation()**, **getSize()**, the wait methods such as **toBeVisible()** and **toExist()**, and the **createBy...** methods for finding child components. The actions of each component fire hooks that you can subscribe to, see [Extensibility – Component Action Hooks](../extensibility-element-action-hooks/).

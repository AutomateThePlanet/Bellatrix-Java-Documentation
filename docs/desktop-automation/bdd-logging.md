---
layout: default
title:  "Behaviour Driven Development BDD Logging"
excerpt: "Learn the BELLATRIX Behaviour Driven Development BDD Logging works and how to use it."
date:   2018-06-2s 06:50:17 +0200
parent: desktop-automation
permalink: /desktop-automation/bdd-logging/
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
There are cases when you need to show your colleagues or managers what tests do you have. Sometimes you may have manual test cases, but their maintenance and up-to-date state are questionable. Also, many times you need additional work to associate the tests with the test cases. Some frameworks give you a way to write human readable tests through the Gherkin language. The main idea is non-technical people to write these tests. However, we believe this approach is doomed. Or it is doable only for simple tests. This is why in BELLATRIX we built a feature that logs what the test does during its execution. In the desktop module, a new entry is logged after each **validate** assertion and after each click on an **Anchor**.

The logging is turned on by the **BddLogging** listener, which the **DesktopTest** base class registers for you. The entries are printed to the standard output, so you see them in the console of your IDE, in the Maven output and in the logs of your CI runner.

After the test is executed the following log is created:

```text
validating Button (name = E Button) is not disabled
validating CheckBox (name = BellaCheckBox) is checked
validating ComboBox (automationId select)'s inner text is 'Item2'
validating RadioButton (name = RadioButton) is checked
```

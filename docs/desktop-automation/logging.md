---
layout: default
title:  "Logging"
excerpt: "Learn how to use the BELLATRIX logging library."
date:   2018-06-23 06:50:17 +0200
parent: desktop-automation
permalink: /desktop-automation/logging/
anchors:
  example: Example
  explanations: Explanations
---
Example
-------
```java
public class LoggingTests extends DesktopTest {
    @Test
    public void commonActionsWithDesktopControls_Wpf() {
        var button = app().create().byName(Button.class, "E Button");

        button.validateNotDisabled();

        var checkBox = app().create().byName(CheckBox.class, "BellaCheckBox");

        Log.info("$$$ Before checking the transfer checkbox. $$$");

        checkBox.check();

        checkBox.validateIsChecked();

        var comboBox = app().create().byAutomationId(ComboBox.class, "select");

        comboBox.selectByText("Item2");

        comboBox.validateTextIs("Item2");

        var radioButton = app().create().byName(RadioButton.class, "RadioButton");

        radioButton.click();

        radioButton.validateIsChecked();
    }
}
```

Explanations
------------
The test class has no **@ExecutionApp** annotation, so BELLATRIX starts the app set in **defaultAppPath** in **testFrameworkSettings.\<env\>.json**, the WPF sample app at `${user.home}/WPFSampleApp.exe` (see [Control App](../control-app/)).
```java
Log.info("$$$ Before checking the transfer checkbox. $$$");
```
Sometimes is useful to add information to the generated test log. To do it you can use the BELLATRIX built-in logger through the static methods of the **Log** class (**solutions.bellatrix.core.utilities.Log**). **Log.info** writes to the standard output and **Log.error** to the standard error, so the messages appear next to the BDD log entries in the console of your IDE, in the Maven output and in the logs of your CI runner. Both methods accept a format string and arguments, the same way as **String.format**.

Generated Log, as you can see the above custom message is added to the log.

```text
validating Button (name = E Button) is not disabled
$$$ Before checking the transfer checkbox. $$$
validating CheckBox (name = BellaCheckBox) is checked
validating ComboBox (automationId select)'s inner text is 'Item2'
validating RadioButton (name = RadioButton) is checked
```

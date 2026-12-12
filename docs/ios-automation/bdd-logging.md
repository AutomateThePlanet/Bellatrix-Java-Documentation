---
layout: default
title:  "Behaviour Driven Development BDD Logging"
excerpt: "Learn the BELLATRIX Behaviour Driven Development BDD Logging works and how to use it."
date:   2018-11-22 06:50:17 +0200
parent: ios-automation
permalink: /ios-automation/bdd-logging/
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
}
```

Explanations
------------
There cases when you need to show your colleagues or managers what tests do you have. Sometimes you may have manual test cases, but their maintenance and up-to-date state are questionable. Also, many times you need additional work to associate the tests with the test cases. Some frameworks give you a way to write human readable tests through the Gherkin language. The main idea is non-technical people to write these tests. However, we believe this approach is doomed. Or it is doable only for simple tests. This is why in BELLATRIX we built a feature that generates the test cases after the tests execution. After each button click and each **validate** assertion, a new entry is logged. The BDD logger is registered by the **IOSTest** base class and prints the entries to the console output of the test run.

After the test is executed the following log is created:

```text
clicking Button (name = ComputeSumButton)
validating Button (name = ComputeSumButton) is not disabled
validating TextField (text = IntegerA)'s text is '1'
```

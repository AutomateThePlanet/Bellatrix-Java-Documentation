---
layout: default
title:  "Layout Testing"
excerpt: "Learn how to use the BELLATRIX layout testing library."
date:   2018-06-22 06:50:17 +0200
parent: desktop-automation
permalink: /desktop-automation/layout-testing/
anchors:
  example: Example
  explanations: Explanations
  bdd-logging: BDD Logging
  all-available-layout-validation-methods: All Available Methods
---
Example
-------
```java
public class LayoutTestingTests extends DesktopTest {
    @Test
    public void commonActionsWithDesktopControls_Wpf() {
        var button = app().create().byName(Button.class, "E Button");
        var calendar = app().create().byAutomationId(DesktopComponent.class, "calendar");
        var calendarDay = calendar.createByClass(Button.class, "CalendarDayButton");
        var radioButton = app().create().byName(RadioButton.class, "RadioButton");
        var selectedRadioButton = app().create().byName(RadioButton.class, "SelectedRadioButton");

        button.above(calendar).validate();

        button.above(calendar).equal(106).validate();
        button.above(calendar).greaterThan(100).validate();
        button.above(calendar).greaterThanOrEqual(106).validate();
        button.above(calendar).lessThan(110).validate();
        button.above(calendar).lessThanOrEqual(106).validate();

        calendar.below(button).validate();
        selectedRadioButton.below(radioButton).validate();

        radioButton.alignedHorizontallyTop(button).validate();

        radioButton.alignedVerticallyLeft(selectedRadioButton).validate();
        radioButton.alignedVerticallyCentered(selectedRadioButton).validate();
        radioButton.alignedVerticallyRight(selectedRadioButton).validate();

        calendarDay.inside(calendar).validate();

        button.height().lessThan(100).validate();
    }
}
```

Explanations
------------
The test class has no **@ExecutionApp** annotation, so BELLATRIX starts the app set in **defaultAppPath** in **testFrameworkSettings.\<env\>.json**, the WPF sample app at `${user.home}/WPFSampleApp.exe` (see [Control App](../control-app/)).
Layout testing is a module from BELLATRIX that allows you to test the position and the size of the controls of your app. The layout validation methods are available on every desktop component, because **DesktopComponent** extends **LayoutComponentValidationsBuilder** from the **bellatrix.layout** module, which comes with the desktop module. You do not need any additional imports in your tests.
```java
button.above(calendar).validate();
```
Depending on what you want to check, BELLATRIX gives lots of options. You can test px perfect or just that some element is below another. Check that the button is above the calendar. Each check starts with a builder method such as **above** and is executed by the **validate()** method at the end of the chain.
```java
button.above(calendar).equal(106).validate();
```
Assert with the exact distance between them.
All layout validation methods throw **AssertionError** if the check is not successful, with a troubleshooting message such as:
```text
Button (name = E Button) should be above of DesktopComponent (automationId calendar) = 106 px expected [true] but found [false]
```
```java
button.above(calendar).greaterThan(100).validate();
button.above(calendar).greaterThanOrEqual(106).validate();
button.above(calendar).lessThan(110).validate();
button.above(calendar).lessThanOrEqual(106).validate();
```
For each available method you have comparisons such as >, >=, <, <=.
```java
calendar.below(button).validate();
selectedRadioButton.below(radioButton).validate();
```
You can assert the position of elements against each other in the directions above, below, right and left.
```java
radioButton.alignedHorizontallyTop(button).validate();
```
You can test whether different elements are aligned correctly.
```java
radioButton.alignedVerticallyLeft(selectedRadioButton).validate();
radioButton.alignedVerticallyCentered(selectedRadioButton).validate();
radioButton.alignedVerticallyRight(selectedRadioButton).validate();
```
You can check vertical alignment as well. You can pass as many elements as you like.
```java
calendarDay.inside(calendar).validate();
```
You can check that some element is inside in another.
```java
button.height().lessThan(100).validate();
```
Verify the height of elements.

BDD Logging
-----------
All layout validation methods broadcast a readable message after a successful check. The **DesktopTest** base class does not print these messages by default. To add them to the test log, call **LayoutValidationsBddLogging.addPlugin()**, for example in the **beforeAll** method of your test class.

```java
@Override
protected void beforeAll() throws Exception {
    LayoutValidationsBddLogging.addPlugin();
}
```

Then the log contains entries such as:

```text
validate Button (name = E Button) is above of DesktopComponent (automationId calendar)
validate Button (name = E Button) is above of DesktopComponent (automationId calendar) = 106 px
validate Button (name = E Button) is above of DesktopComponent (automationId calendar) > 100 px
```

All Available Layout Validation Methods
--------------------------------------

### Validation Properties ###
- above
- below
- right
- left
- inside
- topInside
- bottomInside
- rightInside
- leftInside
- height

### Comparison Methods ###
- equal
- greaterThan
- greaterThanOrEqual
- lessThan
- lessThanOrEqual

### Alignment Validation ###
- alignedHorizontallyAll
- alignedHorizontallyTop
- alignedHorizontallyCentered
- alignedHorizontallyBottom
- alignedVerticallyAll
- alignedVerticallyLeft
- alignedVerticallyCentered
- alignedVerticallyRight

### Build Validation ###
- validate

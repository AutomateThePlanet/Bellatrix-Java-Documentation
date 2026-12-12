---
layout: default
title:  "Layout Testing"
excerpt: "Learn how to use the BELLATRIX layout testing library."
date:   2018-11-22 06:50:17 +0200
parent: ios-automation
permalink: /ios-automation/layout-testing/
anchors:
  example: Example
  explanations: Explanations
  bdd-logging: BDD Logging
  all-available-layout-validation-methods: All Available Methods
---
Example
-------
```java
@Test
public void testPageLayout() {
    var numberOneTextField = app().create().byId(TextField.class, "IntegerA");
    var numberTwoTextField = app().create().byId(TextField.class, "IntegerB");
    var computeButton = app().create().byName(Button.class, "ComputeSumButton");
    var answerLabel = app().create().byName(Label.class, "Answer");
    var mainElement = app().create().byIOSNsPredicate(IOSComponent.class, "type == \"XCUIElementTypeApplication\" AND name == \"TestApp\"");

    numberOneTextField.above(computeButton).validate();

    numberOneTextField.above(computeButton).equal(61).validate();

    numberOneTextField.above(computeButton).greaterThan(60).validate();
    numberOneTextField.above(computeButton).greaterThanOrEqual(61).validate();
    numberOneTextField.above(computeButton).lessThan(70).validate();
    numberOneTextField.above(computeButton).lessThanOrEqual(61).validate();

    computeButton.below(numberOneTextField).validate();

    numberOneTextField.alignedHorizontallyAll(numberTwoTextField).validate();

    numberOneTextField.alignedHorizontallyTop(numberTwoTextField).validate();
    numberOneTextField.alignedHorizontallyCentered(numberTwoTextField).validate();
    numberOneTextField.alignedHorizontallyBottom(numberTwoTextField).validate();

    answerLabel.alignedVerticallyAll(computeButton).validate();

    answerLabel.alignedVerticallyLeft(computeButton).validate();
    answerLabel.alignedVerticallyCentered(computeButton).validate();
    answerLabel.alignedVerticallyRight(computeButton).validate();

    numberOneTextField.inside(mainElement).validate();

    numberOneTextField.height().lessThan(100).validate();
    numberOneTextField.width().greaterThan(50).validate();
    numberOneTextField.width().lessThan(80).validate();
}
```

Explanations
------------
Layout testing is a module from BELLATRIX that allows you to test the responsiveness of your app. Every iOS component extends the layout validations builder of the **bellatrix.layout** module, so the layout validation methods are available on all of your iOS components without any additional setup.
```java
numberOneTextField.above(computeButton).validate();
```
Depending on what you want to check, BELLATRIX gives lots of options. You can test px perfect or just that some element is below another. Check that the text field is above the button.
```java
numberOneTextField.above(computeButton).equal(61).validate();
```
Assert with the exact distance between them.
All layout validation methods throw **AssertionError** if the check is not successful with beautified troubleshooting message:
```text
TextField (text = IntegerA) should be above of Button (name = ComputeSumButton) = 61 px
```
```java
numberOneTextField.above(computeButton).greaterThan(60).validate();
numberOneTextField.above(computeButton).greaterThanOrEqual(61).validate();
numberOneTextField.above(computeButton).lessThan(70).validate();
numberOneTextField.above(computeButton).lessThanOrEqual(61).validate();
```
For each available method you have variations of it such as =, >, >=, <, <=.
```java
computeButton.below(numberOneTextField).validate();
```
You can assert the position of elements against each other in all directions- above, below, right, left. Assert that the button is positioned below the text field.
```java
numberOneTextField.alignedHorizontallyAll(numberTwoTextField).validate();
numberOneTextField.alignedHorizontallyTop(numberTwoTextField).validate();
numberOneTextField.alignedHorizontallyCentered(numberTwoTextField).validate();
numberOneTextField.alignedHorizontallyBottom(numberTwoTextField).validate();
```
You can test whether different iOS elements are aligned correctly. You can pass as many elements as you like.
```java
answerLabel.alignedVerticallyAll(computeButton).validate();
answerLabel.alignedVerticallyLeft(computeButton).validate();
answerLabel.alignedVerticallyCentered(computeButton).validate();
answerLabel.alignedVerticallyRight(computeButton).validate();
```
Assert that the elements are aligned vertically, for example only from the left side.
```java
numberOneTextField.inside(mainElement).validate();
```
You can check that some element is inside in another. Assert that the text field is present in the main view element. Use **topInside**, **bottomInside**, **leftInside** and **rightInside** to check the distance to a specific side of the outer element.
```java
numberOneTextField.height().lessThan(100).validate();
numberOneTextField.width().greaterThan(50).validate();
numberOneTextField.width().lessThan(80).validate();
```
Verify the height and width of elements.

BDD Logging
-----------
After each successful layout validation BELLATRIX broadcasts a BDD log entry. The **IOSTest** base class does not register the layout logger, so turn it on in the **configure** method of your test class.
```java
@Override
protected void configure() {
    super.configure();
    LayoutValidationsBddLogging.addPlugin();
}
```

Below you can find part of the generated BDD log. Of course if you use BELLATRIX page objects the log looks even better as mentioned in previous chapters.

```text
validate TextField (text = IntegerA) is above of Button (name = ComputeSumButton) 
validate TextField (text = IntegerA) is above of Button (name = ComputeSumButton) = 61 px
validate TextField (text = IntegerA) is above of Button (name = ComputeSumButton) > 60 px
validate TextField (text = IntegerA) is above of Button (name = ComputeSumButton) >= 61 px
validate TextField (text = IntegerA) is above of Button (name = ComputeSumButton) < 70 px
validate TextField (text = IntegerA) is above of Button (name = ComputeSumButton) <= 61 px
validate Button (name = ComputeSumButton) is below of TextField (text = IntegerA) 
```

All Available Layout Validation Methods
--------------------------------------

### Position Validations ###
- above
- below
- right
- left
- inside
- topInside
- bottomInside
- leftInside
- rightInside

### Size Validations ###
- height
- width

### Comparison Methods ###
- equal
- greaterThan
- greaterThanOrEqual
- lessThan
- lessThanOrEqual

### Alignment Validations ###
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

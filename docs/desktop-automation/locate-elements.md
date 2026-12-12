---
layout: default
title:  "Locate Elements"
excerpt: "Learn how to locate desktop elements with BELLATRIX desktop module."
date:   2018-06-22 06:50:17 +0200
parent: desktop-automation
permalink: /desktop-automation/locate-elements/
anchors:
  example: Example
  explanations: Explanations
  available-create-methods: Available Create Methods
  find-multiple-elements: Find Multiple Elements
  available-allby-methods: Available allBy Methods
  find-nested-elements: Find Nested Elements
  available-create-methods-for-finding-nested-elements: Available Nested Create Methods
  available-createall-methods-for-finding-nested-elements: Available Nested CreateAll Methods
---
Example
-------
```java
@Test
public void messageChanged_When_ButtonHovered_Wpf() {
    var button = app().create().byName(Button.class, "E Button");

    button.hover();

    Log.info(button.getFindStrategy().toString());

    Log.info(button.getWrappedElement().getLocation().toString());
}
```

Explanations
-------
```java
var button = app().create().byName(Button.class, "E Button");
```
There are different ways to locate elements in the app. To do it you use the component create service returned by **app().create()**. You need to know that BELLATRIX has a built-in complex mechanism for waiting for elements, so you do not need to worry about this anymore. Keep in mind that when you use the **by** methods, the element is not searched. All elements use lazy loading. Which means that they are searched once you perform an action or assertion on them. By default on each new action, the element is searched again and be refreshed.
```java
Log.info(button.getFindStrategy().toString());
```
Because of the proxy element mechanism (we have a separate type of element instead of single WebDriver WebElement interface) we have several benefits. Each control (element type- ComboBox, TextField and so on) contains only the actions you can do with it, and the methods are named properly. In vanilla WebDriver to type the text you call **sendKeys** method. Also, we have some additional methods in the proxy control such as **getFindStrategy()**. Now you can get the locator with which your element was found. Its **getValue()** method returns only the locator value.
```java
Log.info(button.getWrappedElement().getLocation().toString());
```
You can access the WebDriver wrapped element through **getWrappedElement()** and the current WebDriver instance through **getWrappedDriver()**.

Available Create Methods
------------------------
BELLATRIX extends the vanilla WebDriver selectors and give you additional ones.
### byTag ###
```java
app().create().byTag(Button.class, "button");
```
Searches the element by its tag (control type).
### byIdContaining ###
```java
app().create().byIdContaining(Button.class, "myId");
```
Searches the element by an ID attribute containing the specified value.
### byXPath ###
```java
app().create().byXPath(Button.class, "//Button[@Name='E Button']");
```
Searches the element by XPath locator.
### byClass ###
```java
app().create().byClass(Button.class, "Button");
```
Searches the element by its class name.
### byName ###
```java
app().create().byName(Button.class, "E Button");
```
Searches the element by its name.
### byAccessibilityId ###
```java
app().create().byAccessibilityId(Button.class, "myCustomButton");
```
Searches the element by its accessibility ID.
### byAutomationId ###
```java
app().create().byAutomationId(TextField.class, "textBox");
```
Searches the element by its automation ID.

Find Multiple Elements
----------------------
Sometimes we need to find more than one element. For example, in this test we want to locate all radio buttons.
To do it you can use the **allBy** methods of the component create service. They return a **List** of components.

```java
@Test
public void checkAllRadioButtons() {
    List<RadioButton> radioButtons = app().create().allByClass(RadioButton.class, "RadioButton");

    for (var radioButton : radioButtons) {
        Log.info(radioButton.getAttribute("Name"));
    }
}
```

Available allBy Methods
------------------------
### allByTag ###
```java
app().create().allByTag(Button.class, "button");
```
Searches the elements by their tag (control type).
### allByIdContaining ###
```java
app().create().allByIdContaining(Button.class, "myId");
```
Searches the elements by an ID attribute containing the specified value.
### allByXPath ###
```java
app().create().allByXPath(Button.class, "//Button[@Name='E Button']");
```
Searches the elements by XPath locator.
### allByClass ###
```java
app().create().allByClass(Button.class, "Button");
```
Searches the elements by their class name.
### allByName ###
```java
app().create().allByName(Button.class, "E Button");
```
Searches the elements by their name.
### allByAccessibilityId ###
```java
app().create().allByAccessibilityId(Button.class, "myCustomButton");
```
Searches the elements by their accessibility ID.
### allByAutomationId ###
```java
app().create().allByAutomationId(TextField.class, "textBox");
```
Searches the elements by their automation ID.

Find Nested Elements
----------------------
Sometimes it is easier to locate one element and then find the next one that you need, inside it.
For example in this test the list box is located and then the button inside it.

```java
@Test
public void returnNestedElement_When_ElementContainsOneChildElement_Wpf() {
    var listBox = app().create().byAutomationId(ListBox.class, "listBoxEnabled");
    var listBoxItem = listBox.createByAutomationId(Button.class, "lb2");

    listBoxItem.hover();
}
```

**Note**: *It is entirely legal to create a **Button** instead of **TextField**. BELLATRIX library does not care about the real type of the elements. The proxy types are convenience wrappers so to say. Meaning they give you a better interface of predefined methods to make your tests more readable.*

Available Create Methods for Finding Nested Elements
----------------------------------------------------
### createByTag ###
```java
element.createByTag(Button.class, "button");
```
Searches the element by its tag (control type).
### createByIdContaining ###
```java
element.createByIdContaining(Button.class, "myId");
```
Searches the element by an ID attribute containing the specified value.
### createByXPath ###
```java
element.createByXPath(Button.class, "//Button[@Name='E Button']");
```
Searches the element by XPath locator.
### createByClass ###
```java
element.createByClass(Button.class, "Button");
```
Searches the element by its class name.
### createByName ###
```java
element.createByName(Button.class, "E Button");
```
Searches the element by its name.
### createByAccessibilityId ###
```java
element.createByAccessibilityId(Button.class, "myCustomButton");
```
Searches the element by its accessibility ID.
### createByAutomationId ###
```java
element.createByAutomationId(TextField.class, "textBox");
```
Searches the element by its automation ID.
### createAllByTag ###
```java
element.createAllByTag(Button.class, "button");
```
Searches the elements by their tag (control type).
### createAllByIdContaining ###
```java
element.createAllByIdContaining(Button.class, "myId");
```
Searches the elements by an ID attribute containing the specified value.
### createAllByXPath ###
```java
element.createAllByXPath(Button.class, "//Button[@Name='E Button']");
```
Searches the elements by XPath locator.
### createAllByClass ###
```java
element.createAllByClass(Button.class, "Button");
```
Searches the elements by their class name.
### createAllByName ###
```java
element.createAllByName(Button.class, "E Button");
```
Searches the elements by their name.
### createAllByAccessibilityId ###
```java
element.createAllByAccessibilityId(Button.class, "myCustomButton");
```
Searches the elements by their accessibility ID.
### createAllByAutomationId ###
```java
element.createAllByAutomationId(TextField.class, "textBox");
```
Searches the elements by their automation ID.

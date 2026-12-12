---
layout: default
title:  "Extensability- Extend Existing Elements- Child Elements"
excerpt: "Learn how to extend BELLATRIX web elements using child elements."
date:   2018-06-23 06:50:17 +0200
parent: desktop-automation
permalink: /desktop-automation/extensibility-extend-existing-elements-child-elements/
redirect_from:
  - /desktop-automation/extensibility-extend-existing-elements-extension-methods/
anchors:
  example: Example
  explanations: Explanations
---
Example
-------
```java
public class ExtendExistingElementWithChildElementsTests extends DesktopTest {
    @Test
    public void messageChanged_When_ButtonClicked_Wpf() {
        var button = app().create().byName(ExtendedButton.class, "E Button");

        button.submitButtonWithEnter();

        var label = app().create().byAutomationId(Label.class, "ResultLabelId");
        Assert.assertEquals(label.getText(), "ebuttonClicked");
    }
}
```

Explanations
------------
```java
public class ExtendedButton extends Button {
    public void submitButtonWithEnter() {
        var action = new Actions(getWrappedDriver());
        action.moveToElement(getWrappedElement()).sendKeys(Keys.ENTER).perform();
    }
}
```
The way of extending an existing element is to create a child element. Extend the element class you want to extend. In this case, a new method is added to the standard **Button** element. It uses the inherited **getWrappedDriver()** and **getWrappedElement()** methods to access the native driver and element. Next in your tests, use the **ExtendedButton** instead of regular **Button** to have access to this method. The same strategy can be used to create a completely new element that BELLATRIX does not provide. You need to extend **DesktopComponent** as a base class.
```java
var button = app().create().byName(ExtendedButton.class, "E Button");
```
Instead of the regular button, we create the **ExtendedButton**, this way we can use its new methods.
```java
button.submitButtonWithEnter();
```
Use the new custom method provided by the **ExtendedButton** class.

---
layout: default
title:  "Extensability- Extend Existing Elements- Child Elements"
excerpt: "Learn how to extend BELLATRIX iOS elements using child elements."
date:   2018-11-23 06:50:17 +0200
parent: ios-automation
permalink: /ios-automation/extensibility-extend-existing-elements-child-elements/
redirect_from:
  - /ios-automation/extensibility-extend-existing-elements-extension-methods/
anchors:
  example: Example
  explanations: Explanations
---
Example
-------
```java
@ExecutionApp(lifecycle = Lifecycle.RESTART_EVERY_TIME)
public class ExtendExistingElementWithChildElementsTests extends IOSTest {
    @Test
    public void buttonClicked_When_CallSubmitWhenVisibleMethod() {
        var button = app().create().byName(ExtendedButton.class, "ComputeSumButton");

        button.submitWhenVisible();
    }
}
```

Explanations
------------
```java
public class ExtendedButton extends Button {
    public void submitWhenVisible() {
        this.toBeVisible().toBeClickable().waitToBe();
        click();
    }
}
```
The second way of extending an existing element is to create a child element. Extend the element you want to extend. In this case, a new method is added to the standard **Button** element. It waits for the button to be visible and clickable and then clicks it. Next in your tests, use the **ExtendedButton** instead of regular **Button** to have access to this method. The same strategy can be used to create a completely new element that BELLATRIX does not provide. You need to extend the **IOSComponent** as a base class.
```java
var button = app().create().byName(ExtendedButton.class, "ComputeSumButton");
```
Instead of the regular button, we create the **ExtendedButton**, this way we can use its new methods.
```java
button.submitWhenVisible();
```
Use the new custom method provided by the **ExtendedButton** class.

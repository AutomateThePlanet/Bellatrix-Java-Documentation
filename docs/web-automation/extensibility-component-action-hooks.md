---
layout: default
title:  "Extensibility – Component Action Hooks"
excerpt: "Learn how to extend BELLATRIX web component controls using component action hooks."
date:   2018-06-23 06:50:17 +0200
parent: web-automation
permalink: /web-automation/extensibility-component-action-hooks/
anchors:
  introduction: Introduction
  example: Example
  explanations: Explanations
---
Introduction
------------
Another way to extend BELLATRIX is to use the components' hooks. This is how the BDD logging and highlighting are implemented. For each method of the component, there are two hooks – one that is called before the action and one after. For example, the available hooks for the button are:
- **CLICKING** - an event executed before button click
- **CLICKED** - an event executed after the button is clicked
- **HOVERING** - an event executed before button hover
- **HOVERED** - an event executed after the button is hovered
- **FOCUSING** - an event executed before button focus
- **FOCUSED** - an event executed after the button is focused
- **SCROLLING_TO_VISIBLE** - an event executed before the button is scrolled to be visible
- **SCROLLED_TO_VISIBLE** - an event executed after the button is scrolled to be visible
- **SETTING_ATTRIBUTE** - an event executed before the button's attribute is set to a value
- **ATTRIBUTE_SET** - an event executed after the button's attribute is set to a value
- **CREATING_ELEMENT** - an event executed before the button component is created
- **CREATED_ELEMENT** - an event executed after the button component is created
- **CREATING_ELEMENTS** - an event executed before the button components are created
- **CREATED_ELEMENTS** - an event executed after the button components are created

**CLICKING** and **CLICKED** are defined in the **Button** class. The other hooks are defined in the **WebComponent** base class, so they fire for every web component, not only for buttons.

The hooks are static **EventListener** fields. You need to implement the handlers for these events and add them as listeners. BELLATRIX gives you a shortcut: you can create a class that extends **Listener** and subscribe your handlers in its **addListener** method. In the example, **Log.info** is called for each event, printing to the console the coordinates of the button or the name of the component. You can call external logging provider, making screenshots before or after each action, the possibilities are limitless.

Example
-------
```java
public class DebugLoggingButtonEventHandlers extends Listener {
    public static final Consumer<ComponentActionEventArgs> CLICKING_HANDLER = arg -> Log.info(
            "before clicking button; coordinates: x=%d y=%d",
            arg.getComponent().getWrappedElement().getLocation().getX(),
            arg.getComponent().getWrappedElement().getLocation().getY());

    public static final Consumer<ComponentActionEventArgs> CLICKED_HANDLER = arg -> Log.info(
            "after button clicked; coordinates: x=%d y=%d",
            arg.getComponent().getWrappedElement().getLocation().getX(),
            arg.getComponent().getWrappedElement().getLocation().getY());

    public static final Consumer<ComponentActionEventArgs> HOVERING_HANDLER = arg -> Log.info(
            "before hovering %s", arg.getComponent().getComponentName());

    public static final Consumer<ComponentActionEventArgs> FOCUSING_HANDLER = arg -> Log.info(
            "before focusing %s", arg.getComponent().getComponentName());

    public static final Consumer<ComponentActionEventArgs> FOCUSED_HANDLER = arg -> Log.info(
            "after %s focused", arg.getComponent().getComponentName());

    @Override
    public void addListener() {
        Button.CLICKING.addListener(CLICKING_HANDLER);
        Button.CLICKED.addListener(CLICKED_HANDLER);
        WebComponent.HOVERING.addListener(HOVERING_HANDLER);
        WebComponent.FOCUSING.addListener(FOCUSING_HANDLER);
        WebComponent.FOCUSED.addListener(FOCUSED_HANDLER);
    }
}
```
```java
public class ComponentActionHooksTests extends WebTest {
    @Override
    protected void configure() {
        super.configure();
        addListener(DebugLoggingButtonEventHandlers.class);
    }

    @Test
    public void purchaseRocketWithComponentActionHooks() {
        app().navigate().to("http://demos.bellatrix.solutions/");

        Select sortDropDown = app().create().byNameEnding(Select.class, "orderby");
        Anchor protonMReadMoreButton =
                app().create().byInnerTextContaining(Anchor.class, "Read more");
        Anchor addToCartFalcon9 =
                app().create().byAttributeContaining(Anchor.class, "data-product_id", "28").toBeClickable();
        Anchor viewCartButton =
                app().create().byClassContaining(Anchor.class, "added_to_cart wc-forward").toBeClickable();
        TextInput couponCodeTextField = app().create().byId(TextInput.class, "coupon_code");
        Button applyCouponButton = app().create().byValueContaining(Button.class, "Apply coupon");
        Div messageAlert = app().create().byClassContaining(Div.class, "woocommerce-message");

        sortDropDown.selectByText("Sort by price: low to high");
        protonMReadMoreButton.hover();
        addToCartFalcon9.focus();
        addToCartFalcon9.click();
        viewCartButton.click();
        couponCodeTextField.setText("happybirthday");
        applyCouponButton.click();

        messageAlert.toBeVisible().waitToBe();
        messageAlert.validateTextIs("Coupon code applied successfully.");
    }
}
```

Explanations
------------
```java
@Override
protected void configure() {
    super.configure();
    addListener(DebugLoggingButtonEventHandlers.class);
}
```
Once you have created the **Listener** class, you need to tell BELLATRIX to use it. To do so call the **addListener** method in the **configure** method of your test class. Always call **super.configure()** first, it registers the default web plugins and the BDD logging listener.

**Note**: *Usually, we register listeners in the **configure** method of a base class for the whole project that extends **WebTest**, so you don't repeat it in every test class.*

```java
Button.CLICKING.removeListener(DebugLoggingButtonEventHandlers.CLICKING_HANDLER);
Button.CLICKED.removeListener(DebugLoggingButtonEventHandlers.CLICKED_HANDLER);
```
If you need to remove a handler during the run, pass the same handler instance to the **removeListener** method of the event. This is why the handlers in the example are kept in static fields.

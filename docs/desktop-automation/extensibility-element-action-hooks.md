---
layout: default
title:  "Extensibility- Element Action Hooks"
excerpt: "Learn how to extend BELLATRIX desktop element controls using element action hooks."
date:   2018-06-23 06:50:17 +0200
parent: desktop-automation
permalink: /desktop-automation/extensibility-element-action-hooks/
anchors:
  introduction: Introduction
  example: Example
  explanations: Explanations
---
Introduction
------------
Another way to extend BELLATRIX is to use the controls hooks. This is how the BDD logging is implemented. For each action of the control, there are two hooks- one that is called before the action and one after. For example, the available hooks for the button are:
- **Button.CLICKING** - an event executed before button click
- **Button.CLICKED** - an event executed after the button is clicked
- **DesktopComponent.HOVERING** - an event executed before a component is hovered
- **DesktopComponent.HOVERED** - an event executed after a component is hovered

The hover hooks are defined in the **DesktopComponent** base class, so they fire for every desktop component, not only for buttons.

The hooks are static **EventListener** fields. You need to implement the handlers for these events and add them as listeners. BELLATRIX gives you again a shortcut- you can create a class that extends **Listener** and subscribe your handlers in its **addListener** method. In the example, **Log.info** is called for each button event printing to the console the coordinates of the button. You can call external logging provider, making screenshots before or after each action, the possibilities are limitless.

Example
-------
```java
public class DebugLoggingButtonEventHandlers extends Listener {
    public static final Consumer<ComponentActionEventArgs> CLICKING_HANDLER = arg -> Log.info(
            "before clicking button. Coordinates: X=%d Y=%d",
            arg.getComponent().getWrappedElement().getLocation().getX(),
            arg.getComponent().getWrappedElement().getLocation().getY());

    public static final Consumer<ComponentActionEventArgs> CLICKED_HANDLER = arg -> Log.info(
            "after button clicked. Coordinates: X=%d Y=%d",
            arg.getComponent().getWrappedElement().getLocation().getX(),
            arg.getComponent().getWrappedElement().getLocation().getY());

    public static final Consumer<ComponentActionEventArgs> HOVERING_HANDLER = arg -> Log.info(
            "before hovering %s. Coordinates: X=%d Y=%d",
            arg.getComponent().getComponentName(),
            arg.getComponent().getWrappedElement().getLocation().getX(),
            arg.getComponent().getWrappedElement().getLocation().getY());

    public static final Consumer<ComponentActionEventArgs> HOVERED_HANDLER = arg -> Log.info(
            "after %s hovered. Coordinates: X=%d Y=%d",
            arg.getComponent().getComponentName(),
            arg.getComponent().getWrappedElement().getLocation().getX(),
            arg.getComponent().getWrappedElement().getLocation().getY());

    @Override
    public void addListener() {
        Button.CLICKING.addListener(CLICKING_HANDLER);
        Button.CLICKED.addListener(CLICKED_HANDLER);
        DesktopComponent.HOVERING.addListener(HOVERING_HANDLER);
        DesktopComponent.HOVERED.addListener(HOVERED_HANDLER);
    }
}
```
```java
public class ElementActionHooksTests extends DesktopTest {
    @Override
    protected void configure() {
        super.configure();
        addListener(DebugLoggingButtonEventHandlers.class);
    }

    @Test
    public void commonActionsWithDesktopControls_Wpf() {
        var checkBox = app().create().byName(CheckBox.class, "BellaCheckBox");

        checkBox.check();

        Assert.assertTrue(checkBox.isChecked());

        var comboBox = app().create().byAutomationId(ComboBox.class, "select");

        comboBox.selectByText("Item2");

        Assert.assertEquals(comboBox.getText(), "Item2");

        var label = app().create().byAutomationId(Label.class, "ResultLabelId");

        Assert.assertTrue(label.isVisible());

        var radioButton = app().create().byName(RadioButton.class, "RadioButton");

        radioButton.click();

        Assert.assertTrue(radioButton.isChecked());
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
Once you have created the **Listener** class, you need to tell BELLATRIX to use it. To do so call the **addListener** method in the **configure** method of your test class. Always call **super.configure()** first, it registers the default desktop plugins and the BDD logging listener.

**Note**: *Usually, we register listeners in the **configure** method of a base class for the whole project that extends **DesktopTest**, so you don't repeat it in every test class.*

```java
Button.CLICKING.removeListener(DebugLoggingButtonEventHandlers.CLICKING_HANDLER);
Button.CLICKED.removeListener(DebugLoggingButtonEventHandlers.CLICKED_HANDLER);
```
If you need to remove a handler during the run, pass the same handler instance to the **removeListener** method of the event. This is why the handlers in the example are kept in static fields.

Each BELLATRIX validate method gives you a hook too. After a validation such as **validateIsChecked** or **validateTextIs** passes, the **DesktopComponent.VALIDATED_ATTRIBUTE** event is broadcast. Its arguments contain a message describing the validation, available through **getMessage()**.
```java
DesktopComponent.VALIDATED_ATTRIBUTE.addListener(arg -> System.out.println(arg.getMessage()));
```

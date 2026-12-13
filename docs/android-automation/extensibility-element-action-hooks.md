---
layout: default
title:  "Extensibility – Component Action Hooks"
excerpt: "Learn how to extend BELLATRIX Android component controls using component action hooks."
date:   2018-06-23 06:50:17 +0200
parent: android-automation
permalink: /android-automation/extensibility-component-action-hooks/
anchors:
  introduction: Introduction
  example: Example
  explanations: Explanations
---
Introduction
------------
Another way to extend BELLATRIX is to use the components' hooks. This is how the BDD logging is implemented. For each method of the component, there are two hooks – one that is called before the action and one after. For example, the available hooks for the button are:
- **Button.CLICKING** - an event executed before button click
- **Button.CLICKED** - an event executed after the button is clicked
- **AndroidComponent.HOVERING** - an event executed before a component is hovered
- **AndroidComponent.HOVERED** - an event executed after a component is hovered

The hover hooks are defined in the **AndroidComponent** base class, so they fire for every Android component, not only for buttons.

The hooks are static **EventListener** fields. You need to implement the handlers for these events and add them as listeners. BELLATRIX gives you a shortcut: you can create a class that extends **Listener** and subscribe your handlers in its **addListener** method. In the example, **Log.info** is called for each button event printing to the console the coordinates of the button. You can call external logging provider, making screenshots before or after each action, the possibilities are limitless.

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

    public static final Consumer<ComponentActionEventArgs> HOVERED_HANDLER = arg -> Log.info(
            "after %s hovered", arg.getComponent().getComponentName());

    @Override
    public void addListener() {
        Button.CLICKING.addListener(CLICKING_HANDLER);
        Button.CLICKED.addListener(CLICKED_HANDLER);
        AndroidComponent.HOVERING.addListener(HOVERING_HANDLER);
        AndroidComponent.HOVERED.addListener(HOVERED_HANDLER);
    }
}
```
```java
public class ComponentActionHooksTests extends AndroidTest {
    @Override
    protected void configure() {
        super.configure();
        addListener(DebugLoggingButtonEventHandlers.class);
    }

    @Test
    public void buttonClicked_When_CallClickMethod() {
        var button = app().create().byIdContaining(Button.class, "button");

        button.click();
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
Once you have created the **Listener** class, you need to tell BELLATRIX to use it. To do so call the **addListener** method in the **configure** method of your test class. Always call **super.configure()** first, it registers the default Android plugins and the BDD logging listener.

**Note**: *Usually, we register listeners in the **configure** method of a base class for the whole project that extends **AndroidTest**, so you don't repeat it in every test class.*

```java
Button.CLICKING.removeListener(DebugLoggingButtonEventHandlers.CLICKING_HANDLER);
Button.CLICKED.removeListener(DebugLoggingButtonEventHandlers.CLICKED_HANDLER);
```
If you need to remove a handler during the run, pass the same handler instance to the **removeListener** method of the event. This is why the handlers in the example are kept in static fields.

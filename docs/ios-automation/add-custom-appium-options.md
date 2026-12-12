---
layout: default
title:  "Add Custom Appium Options"
excerpt: "Learn how to add custom Appium options."
date:   2018-11-20 06:50:17 +0200
parent: ios-automation
permalink: /ios-automation/add-custom-appium-options/
anchors:
  example: Example
  explanations: Explanations
---
<!-- Hidden until DriverService options bug is fixed (DriverService.java:53 vs :129) -->
Example
-------
```java
@ExecutionApp(lifecycle = Lifecycle.RESTART_EVERY_TIME)
public class CustomAppiumDriverCapabilitiesTests extends IOSTest {
    @Override
    protected void configure() {
        super.configure();
        app().addDriverOptions("autoAcceptAlerts", "true");
        app().addDriverOptions("showIOSLog", "true");
        app().addDriverOptions("remoteDebugProxy", "12000");
    }

    @Test
    public void buttonClicked_When_CallClickMethod() {
        var button = app().create().byName(Button.class, "ComputeSumButton");

        button.click();
    }
}
```

Explanations
------------
```java
app().addDriverOptions("autoAcceptAlerts", "true");
app().addDriverOptions("showIOSLog", "true");
app().addDriverOptions("remoteDebugProxy", "12000");
```
BELLATRIX hides the complexity of initialisation of WebDriver/Appium and all related services. In some cases, you need to customise the set up of Appium with custom Appium options. Using the **addDriverOptions** method of **app()** you can add all of these with ease. Make sure to call them in the overridden **configure** method, which BELLATRIX calls once for the test class before the app is started. Call **super.configure()** first so that the default iOS plugins of the **IOSTest** base class stay registered.

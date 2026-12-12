---
layout: default
title:  "Add Custom WebDriver Capabilities"
excerpt: "Learn how to add custom WebDriver capabilities."
date:   2018-02-20 06:50:17 +0200
parent: desktop-automation
permalink: /desktop-automation/add-custom-webdriver-capabilities/
anchors:
  example: Example
  explanations: Explanations
---
<!-- Hidden until DriverService options bug is fixed (DriverService.java:53 vs :129) -->
Example
-------
```java
@ExecutionApp(appPath = "Microsoft.WindowsCalculator_8wekyb3d8bbwe!App", lifecycle = Lifecycle.RESTART_EVERY_TIME)
public class AddCustomWebDriverCapabilitiesTests extends DesktopTest {
    @Override
    protected void configure() {
        super.configure();
        app().addDriverOptions("appArguments", "MyTestFile.txt");
        app().addDriverOptions("appWorkingDir", "C:\\MyTestFolder\\");
    }

    @Test
    public void addition() {
        app().create().byName(Button.class, "Five").click();
        app().create().byName(Button.class, "Plus").click();
        app().create().byName(Button.class, "Seven").click();
        app().create().byName(Button.class, "Equals").click();

        var result = app().create().byAccessibilityId(TextField.class, "CalculatorResults").getText();
        Assert.assertEquals(result.replace("Display is", "").trim(), "12");
    }
}
```

Explanations
------------
```java
app().addDriverOptions("appArguments", "MyTestFile.txt");
app().addDriverOptions("appWorkingDir", "C:\\MyTestFolder\\");
```
BELLATRIX hides the complexity of initialisation of WebDriver and all related services. In some cases, you need to customise the set up of the app with additional driver capabilities. Using the **addDriverOptions** method of **app()** you can add them with ease. Make sure to call it in the overridden **configure** method, which BELLATRIX calls once for the test class before the app is started. Call **super.configure()** first so that the default desktop plugins of the **DesktopTest** base class stay registered.

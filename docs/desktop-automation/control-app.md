---
layout: default
title:  "Control App"
excerpt: "Learn how to desktop application with BELLATRIX desktop module."
date:   2018-06-22 06:50:17 +0200
parent: desktop-automation
permalink: /desktop-automation/control-app/
anchors:
  overview: Overview
  explanations: Explanations
---
Overview
--------

This is how one BELLATRIX test class looks like.
```java
public class ControlAppTests extends DesktopTest {
    @Test
    public void messageChanged_When_ButtonHovered_Wpf() {
        var button = app().create().byName(Button.class, "E Button");

        button.hover();

        var label = app().create().byAutomationId(Label.class, "ResultLabelId");
        Assert.assertEquals(label.getText(), "ebuttonHovered");
    }

    @Test
    public void messageChanged_When_ButtonClicked_Wpf() {
        var button = app().create().byName(Button.class, "E Button");

        button.click();

        var label = app().create().byAutomationId(Label.class, "ResultLabelId");
        Assert.assertEquals(label.getText(), "ebuttonClicked");
    }
}
```
The class has no **@ExecutionApp** annotation, so BELLATRIX starts the app set in the **desktopSettings** section of the **testFrameworkSettings.\<env\>.json** file.
```json
"desktopSettings": {
    "serviceUrl": "http://127.0.0.1:4722",
    "defaultAppPath": "${user.home}/WPFSampleApp.exe",
    "defaultLifeCycle": "restart every time"
}
```

Explanations
------------
```json
"serviceUrl": "http://127.0.0.1:4722"
```
**serviceUrl** - the address of the Appium server that BELLATRIX connects to. You need Appium 3 with the Windows driver (**appium driver install windows**), started on this address, for example with **appium --port 4722**. The standalone WinAppDriver 1.x does not work with BELLATRIX Java, because BELLATRIX sends the application in the **appium:app** capability. See [System Requirements](../../general-information/system-requirements/).
```json
"defaultAppPath": "${user.home}/WPFSampleApp.exe"
```
**defaultAppPath** - sets the path where your application is. BELLATRIX replaces **${user.home}** with your user home folder (any **${name}** is replaced with the Java system property of that name), so this path points to **WPFSampleApp.exe** in your user home folder. The desktop examples in these docs use this WPF sample app, which you can download from the [BELLATRIX releases on GitHub](https://github.com/AutomateThePlanet/BELLATRIX/releases/download/1.1/WPFSampleApp.exe).
```json
"defaultLifeCycle": "restart every time"
```
**defaultLifeCycle** - controls when the app is started and stopped. This can drastically increase or decrease the tests execution time, depending on your needs.
However you need to be careful because in case of tests failures the app may need to be restarted.
**Available options:**

- **restart every time** (**Lifecycle.RESTART_EVERY_TIME**)- for each test a separate WebDriver instance is created and the previous app instance is closed.
- **restart on fail** (**Lifecycle.RESTART_ON_FAIL**)- the app is only restarted if the previous test failed. Alternatively, if the previous test's app was different.
- **reuse if started** (**Lifecycle.REUSE_IF_STARTED**)- the app is only restarted if the previous test's app was different. In all other cases, the app is reused if possible.

**Note**: However, use this option with caution since in some rare cases if you have not properly setup your tests you may need to restart the app if the test fails otherwise all other tests may fail too.

```java
@ExecutionApp(appPath = "Microsoft.WindowsCalculator_8wekyb3d8bbwe!App", lifecycle = Lifecycle.RESTART_ON_FAIL)
public class CalculatorTests extends DesktopTest
```
Instead of the configuration, you can set the app and the lifecycle of a test class with the **@ExecutionApp** annotation: **appPath** and **lifecycle** (a value of the **Lifecycle** enum). BELLATRIX passes **appPath** to the driver as it is written: **${user.home}** is not replaced there, so give the full path to the executable, or for a UWP app its application user model ID, like the Windows Calculator above. If you place the annotation over the class, all tests inherit the behaviour. It is possible to place it over a test method, and this way it overrides the class behaviour only for this particular test.

```java
public class ControlAppTests extends DesktopTest
```
All desktop BELLATRIX test classes should inherit from the **DesktopTest** base class. This way you can use all built-in BELLATRIX tools and functionalities. The examples use the TestNG base class **solutions.bellatrix.desktop.infrastructure.testng.DesktopTest**.
```java
@Test
public void messageChanged_When_ButtonHovered_Wpf()
```
All TestNG tests should be marked with the **@Test** annotation from **org.testng.annotations**.
```java
var button = app().create().byName(Button.class, "E Button");
```
Use the component creation service, returned by **app().create()**, to create an instance of the button. There are much more details about this process in the next sections.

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
@ExecutionApp(appPath = "C:\\demo-apps\\WPFSampleApp.exe", lifecycle = Lifecycle.RESTART_EVERY_TIME)
public class ControlAppTests extends DesktopTest {
    @Test
    public void messageChanged_When_ButtonHovered_Wpf() {
        var button = app().create().byName(Button.class, "E Button");

        button.hover();

        var label = app().create().byAutomationId(Label.class, "ResultLabelId");
        Assert.assertEquals(label.getText(), "ebuttonHovered");
    }

    @Test
    @ExecutionApp(appPath = "C:\\demo-apps\\WPFSampleApp.exe", lifecycle = Lifecycle.RESTART_ON_FAIL)
    public void messageChanged_When_ButtonClicked_Wpf() {
        var button = app().create().byName(Button.class, "E Button");

        button.click();

        var label = app().create().byAutomationId(Label.class, "ResultLabelId");
        Assert.assertEquals(label.getText(), "ebuttonClicked");
    }
}
```

Explanations
------------
```java
@ExecutionApp(appPath = "C:\\demo-apps\\WPFSampleApp.exe", lifecycle = Lifecycle.RESTART_EVERY_TIME)
```
This is the annotation for automatic start/control of desktop applications by BELLATRIX. If you have to do it manually properly, you will need thousands of lines of code.
**appPath** - sets the path where your application is.
**lifecycle** - uses the **Lifecycle** enum to control when the app is started and stopped. This can drastically increase or decrease the tests execution time, depending on your needs.
However you need to be careful because in case of tests failures the app may need to be restarted.
**Available options:**

- **RESTART_EVERY_TIME**- for each test a separate WebDriver instance is created and the previous app instance is closed.
- **RESTART_ON_FAIL**- the app is only restarted if the previous test failed. Alternatively, if the previous test's app was different.
- **REUSE_IF_STARTED**- the app is only restarted if the previous test's app was different. In all other cases, the app is reused if possible.

**Note**: However, use this option with caution since in some rare cases if you have not properly setup your tests you may need to restart the app if the test fails otherwise all other tests may fail too.

If a test class has no **@ExecutionApp** annotation, BELLATRIX uses the **defaultAppPath** and **defaultLifeCycle** values from the **desktopSettings** section of the **testFrameworkSettings.\<env\>.json** file.

```java
public class ControlAppTests extends DesktopTest
```
All desktop BELLATRIX test classes should inherit from the **DesktopTest** base class. This way you can use all built-in BELLATRIX tools and functionalities. The examples use the TestNG base class **solutions.bellatrix.desktop.infrastructure.testng.DesktopTest**.
```java
@ExecutionApp(appPath = "C:\\demo-apps\\WPFSampleApp.exe", lifecycle = Lifecycle.RESTART_EVERY_TIME)
public class ControlAppTests extends DesktopTest
```
If you place the annotation over the class all tests inherit the behaviour. It is possible to place it over each test and this way it overrides the class behaviour only for this particular test.
```java
@Test
public void messageChanged_When_ButtonHovered_Wpf()
```
All TestNG tests should be marked with the **@Test** annotation from **org.testng.annotations**.
```java
var button = app().create().byName(Button.class, "E Button");
```
Use the component creation service, returned by **app().create()**, to create an instance of the button. There are much more details about this process in the next sections.
```java
@Test
@ExecutionApp(appPath = "C:\\demo-apps\\WPFSampleApp.exe", lifecycle = Lifecycle.RESTART_ON_FAIL)
public void messageChanged_When_ButtonClicked_Wpf() {
    var button = app().create().byName(Button.class, "E Button");

    button.click();

    var label = app().create().byAutomationId(Label.class, "ResultLabelId");
    Assert.assertEquals(label.getText(), "ebuttonClicked");
}
```
As mentioned above you can override the app behaviour for a particular test. The global behaviour for all tests in the class is to restart the app every time. Only for this particular test, BELLATRIX restarts the app only on fail.

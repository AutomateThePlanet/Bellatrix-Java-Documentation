---
layout: default
title:  "AppService"
excerpt: "Learn how to use BELLATRIX AppService."
date:   2018-06-22 06:50:17 +0200
parent: desktop-automation
permalink: /desktop-automation/app-service/
anchors:
  example: Example
  explanations: Explanations
---
Example
-------
```java
public class AppServiceTests extends DesktopTest {
    @Test
    public void messageChanged_When_ButtonClicked_Wpf() {
        var button = app().create().byName(Button.class, "E Button");

        button.click();

        Log.info(app().appService().getTitle());

        app().appService().maximize();
        app().appService().forward();
        app().appService().back();
    }
}
```

Explanations
------------
With the BELLATRIX desktop library, you can test various Windows applications written in different technologies such as WPF, WinForms or UWP (Universal Windows Platform).
```json
"desktopSettings": {
    "defaultAppPath": "${user.home}/WPFSampleApp.exe"
}
```
For the first two, you point BELLATRIX to the application's executable. The test class above has no **@ExecutionApp** annotation, so BELLATRIX starts the app set in **defaultAppPath** in **testFrameworkSettings.\<env\>.json**, here the WPF sample app in your user home folder (see [Control App](../control-app/)).
```json
"desktopSettings": {
    "defaultAppPath": "${user.home}/WindowsFormsSampleApp.exe"
}
```
Starts the WinForms sample app (from the same [BELLATRIX releases](https://github.com/AutomateThePlanet/BELLATRIX/releases/download/1.1/WindowsFormsSampleApp.exe)). BELLATRIX replaces **${user.home}** in this setting. The **appPath** of the **@ExecutionApp** annotation is used as it is written, so there you give the full path to the executable.
```java
@ExecutionApp(appPath = "Microsoft.WindowsCalculator_8wekyb3d8bbwe!App", lifecycle = Lifecycle.RESTART_EVERY_TIME)
```
For UWP applications you set the application's user model ID (the package family name followed by **!App**) in the **appPath** of the **@ExecutionApp** annotation instead of a path. The example above starts the Windows Calculator.
```java
Log.info(app().appService().getTitle());

app().appService().maximize();
app().appService().forward();
app().appService().back();
```
Through the **appService()** method you can control certain aspects of your application such as getting its title with **getTitle()**, maximising it or going backwards or forward.

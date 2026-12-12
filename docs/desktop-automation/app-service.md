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
@ExecutionApp(appPath = "C:\\demo-apps\\WPFSampleApp.exe", lifecycle = Lifecycle.RESTART_EVERY_TIME)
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
```java
@ExecutionApp(appPath = "C:\\demo-apps\\WPFSampleApp.exe", lifecycle = Lifecycle.RESTART_EVERY_TIME)
```
For the first two, you need to pass the path to your application's executable in the **appPath** attribute of the **@ExecutionApp** annotation.
```java
@ExecutionApp(appPath = "C:\\demo-apps\\WindowsFormsSampleApp.exe", lifecycle = Lifecycle.RESTART_EVERY_TIME)
```
Starts WinForms app.
```java
@ExecutionApp(appPath = "Microsoft.WindowsCalculator_8wekyb3d8bbwe!App", lifecycle = Lifecycle.RESTART_EVERY_TIME)
```
For UWP applications you set the application's user model ID (the package family name followed by **!App**) instead of a path. The example above starts the Windows Calculator.
```java
Log.info(app().appService().getTitle());

app().appService().maximize();
app().appService().forward();
app().appService().back();
```
Through the **appService()** method you can control certain aspects of your application such as getting its title with **getTitle()**, maximising it or going backwards or forward.

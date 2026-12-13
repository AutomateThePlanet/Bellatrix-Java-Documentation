---
layout: default
title:  "Troubleshooting- Screenshots on Fail"
excerpt: "Learn how to generate screenshots on test's fail."
date:   2018-06-22 06:50:17 +0200
parent: desktop-automation
permalink: /desktop-automation/troubleshooting-screenshots-on-fail/
anchors:
  example: Example
  explanations: Explanations
  configuration: Configuration
---
Example
-------
```java
public class AppScreenshotsOnFailTests extends DesktopTest {
    @Test
    public void messageChanged_When_ButtonHovered_Wpf() {
        var button = app().create().byName(Button.class, "E Button");

        button.hover();

        var label = app().create().byAutomationId(Label.class, "ResultLabelId");
        Assert.assertEquals(label.getText(), "ebuttonHovered");
    }
}
```

Explanations
------------
The test class has no **@ExecutionApp** annotation, so BELLATRIX starts the app set in **defaultAppPath** in **testFrameworkSettings.\<env\>.json**, the WPF sample app at `${user.home}/WPFSampleApp.exe` (see [Control App](../control-app/)).
If it is turned on the engine will capture a screenshot in case the test failed. The screenshots are taken by the **DesktopScreenshotPlugin**, which the **DesktopTest** base class registers for you.

Configuration
-------------
If you open the **testFrameworkSettings.\<env\>.json** file, you find the screenshot properties under the **desktopSettings** section that control this behaviour.
```json
"desktopSettings": {
    "screenshotsOnFailEnabled": "true",
    "screenshotsSaveLocation": "${user.home}/BELLATRIX/screenshots"
}
```
You can turn off the making of screenshots for all tests and specify where the screenshots to be saved.
In the extensibility chapters read more about how you can create different screenshots engine or change the saving strategy.

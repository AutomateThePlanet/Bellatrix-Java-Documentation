---
layout: default
title:  "Troubleshooting- Video Recording"
excerpt: "Learn how to use BELLATRIX cross-platform video recording."
date:   2018-06-22 06:50:17 +0200
parent: desktop-automation
permalink: /desktop-automation/troubleshooting-video-recording/
anchors:
  example: Example
  explanations: Explanations
  configuration: Configuration
---
Example
-------
```java
public class VideoRecordingTests extends DesktopTest {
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
If it is turned on the engine will capture video for every test and keep them in case the test failed. The videos are recorded by the **DesktopVideoPlugin**, which the **DesktopTest** base class registers for you.

Configuration
-------------
If you open the **testFrameworkSettings.\<env\>.json** file, you find the video properties under the **desktopSettings** section that control this behaviour.
```json
"desktopSettings": {
    "videosOnFailEnabled": "true",
    "videosSaveLocation": "${user.home}/BELLATRIX/videos"
}
```
You can turn off the making of videos for all tests and specify where the videos to be saved. In the extensibility chapters read more about how you can create custom video recorder or change the saving strategy.

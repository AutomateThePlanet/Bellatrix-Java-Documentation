---
layout: default
title:  "Troubleshooting- Video Recording"
excerpt: "Learn how to use BELLATRIX cross-platform video recording."
date:   2018-11-22 06:50:17 +0200
parent: ios-automation
permalink: /ios-automation/troubleshooting-video-recording/
anchors:
  example: Example
  explanations: Explanations
  configuration: Configuration
---
Example
-------
```java
@ExecutionApp(lifecycle = Lifecycle.RESTART_EVERY_TIME)
public class VideoRecordingTests extends IOSTest {
    @Test
    public void buttonClicked_When_CallClickMethod() {
        var button = app().create().byName(Button.class, "ComputeSumButton");

        button.click();
    }
}
```

Explanations
------------
If it is turned on the engine will capture video for every test and keep them in case the test failed.

Configuration
-------------
If you open the **testFrameworkSettings.\<env\>.json** file, you find the video properties in the **iOSSettings** section that control this behaviour.
```json
"iOSSettings": {
    "videosOnFailEnabled": "true",
    "videosSaveLocation": "${user.home}/BELLATRIX/Videos"
}
```
You can turn off the making of videos for all tests and specify where the videos to be saved. In the extensibility chapters read more about how you can create custom video recorder or change the saving strategy.

---
layout: default
title:  "Extensibility- Plugins"
excerpt: "Learn how to plugin your logic in BELLATRIX test workflow using plugins."
date:   2018-11-23 06:50:17 +0200
parent: ios-automation
permalink: /ios-automation/extensibility-custom-test-workflow-plugins/
anchors:
  example: Example
  explanations: Explanations
  screenshot-and-video-generation-plug-ins: Screenshot and Video Generation Plugins
---
Introduction
------------
The test workflow plugins are way to execute your logic before each test. For example- taking screenshots or videos on test failures, creating custom logs and so on. In the example you can find a plugin that integrates a **ManualTestCase** annotation for the automated tests, containing the ID to the corresponding manual test case. The main purpose of the test workflow plugin is to fail the test if the **ManualTestCase** annotation is not set.
 
Example
-------
```java
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.METHOD)
public @interface ManualTestCase {
    int id() default 0;
}
```
```java
public class AssociatedPlugin extends Plugin {
    @Override
    public void preBeforeTest(TestResult testResult, Method memberInfo) {
        validateManualTestCaseAnnotation(memberInfo);
    }

    @Override
    public void beforeTestFailed(Exception e) throws Exception {
        throw e;
    }

    private void validateManualTestCaseAnnotation(Method memberInfo) {
        if (memberInfo == null) {
            throw new IllegalArgumentException("The test method cannot be null.");
        }

        var manualTestCase = memberInfo.getDeclaredAnnotation(ManualTestCase.class);
        if (manualTestCase == null) {
            throw new IllegalArgumentException("No manual test case is associated with the BELLATRIX test.");
        }

        if (manualTestCase.id() <= 0) {
            throw new IllegalArgumentException("The associated manual test case ID cannot be <= 0.");
        }
    }
}
```

Explanations
------------
```java
public class AssociatedPlugin extends Plugin
```
To create a custom test workflow plugin:

- Create a new class that extends the **Plugin** base class.
- Then override some of the workflow's methods adding there your logic.
- Register the workflow plugin using the **addPlugin** method in the **configure** method of your test class.

```java
@Override
public void preBeforeTest(TestResult testResult, Method memberInfo) {
    validateManualTestCaseAnnotation(memberInfo);
}
```
You can override all mentioned test workflow method hooks in your custom plugins. The method uses reflection to find out if the **ManualTestCase** annotation is set to the run test. If the annotation is not set or its ID is not positive, an exception is thrown. The logic executes before the actual test run, during the **preBeforeTest** phase. BELLATRIX passes the exception to the **beforeTestFailed** method of all plugins; **AssociatedPlugin** rethrows it there, so the test fails.
```java
@ExecutionApp(lifecycle = Lifecycle.RESTART_EVERY_TIME)
public class CustomTestCaseExtensionTests extends IOSTest {
    @Override
    protected void configure() {
        super.configure();
        addPlugin(AssociatedPlugin.class);
    }

    @Test
    @ManualTestCase(id = 1532)
    public void buttonClicked_When_CallClickMethod() {
        var button = app().create().byName(Button.class, "ComputeSumButton");

        button.click();
    }
}
```
Once we created the test workflow plugin, we need to add it to the existing test workflow. It is done using the **addPlugin** method in the overridden **configure** method. Call **super.configure()** first, so the default plugins of **IOSTest** stay registered.
```java
public class ProjectIOSTest extends IOSTest {
    @Override
    protected void configure() {
        super.configure();
        addPlugin(AssociatedPlugin.class);
    }
}
```
BELLATRIX calls **configure** before the **beforeAll** method of the test class. To have the plugin in all your tests without repeating the registration in each class, register it in a common base class that extends **IOSTest** and make your test classes extend it.

Screenshot and Video Generation Plug-ins
---------------------------------------
Your plug-ins can plug in the screenshots and video generation on fail.
To do a post-screenshot generation action, add a listener to the **SCREENSHOT_GENERATED** event of the **ScreenshotPlugin** class.
To do a post-video generation action, add a listener to the **VIDEO_GENERATED** event of the **VideoPlugin** class.
Bellow you can find a sample plugin that logs the paths of the generated files.
```java
public class FailureArtifactsPlugin extends Plugin {
    public FailureArtifactsPlugin() {
        ScreenshotPlugin.SCREENSHOT_GENERATED.addListener(this::screenshotGenerated);
        VideoPlugin.VIDEO_GENERATED.addListener(this::videoGenerated);
    }

    private void screenshotGenerated(ScreenshotPluginEventArgs e) {
        var file = new File(e.getScreenshotPath());
        if (file.exists()) {
            Log.info("Screenshot on fail: %s", file.getAbsolutePath());
        }
    }

    private void videoGenerated(VideoPluginEventArgs e) {
        var file = new File(e.getVideoPath());
        if (file.exists()) {
            Log.info("Video on fail: %s", file.getAbsolutePath());
        }
    }
}
```

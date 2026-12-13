---
layout: default
title:  "Extensibility- Plugins"
excerpt: "Learn how to plugin your logic in BELLATRIX test workflow using plugins."
date:   2018-06-23 06:50:17 +0200
parent: desktop-automation
permalink: /desktop-automation/extensibility-custom-test-workflow-plugins/
anchors:
  example: Example
  explanations: Explanations
  screenshot-and-video-generation-plug-ins: Screenshot and Video Generation Plugins
---
Introduction
------------
The test workflow plugins are way to execute your logic before each test. For example- taking screenshots or videos on test failures, creating custom logs and so on. In the example you can find a plugin that integrates a **ManualTestCase** annotation for the automated tests, containing the ID to the corresponding manual test case. The main purpose of the test workflow is to fail the test if the **ManualTestCase** annotation is not set.
 
Example
-------
```java
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.METHOD)
public @interface ManualTestCase {
    int id();
}
```
```java
public class AssociatedPlugin extends Plugin {
    @Override
    public void preBeforeTest(TestResult testResult, Method memberInfo) throws Exception {
        super.preBeforeTest(testResult, memberInfo);
        validateManualTestCaseAnnotation(memberInfo);
    }

    @Override
    public void beforeTestFailed(Exception e) throws Exception {
        throw e;
    }

    private void validateManualTestCaseAnnotation(Method memberInfo) {
        if (memberInfo == null) {
            throw new IllegalArgumentException("The test method is not available.");
        }

        var manualTestCase = memberInfo.getAnnotation(ManualTestCase.class);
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
public void preBeforeTest(TestResult testResult, Method memberInfo) throws Exception {
    super.preBeforeTest(testResult, memberInfo);
    validateManualTestCaseAnnotation(memberInfo);
}
```
You can override all mentioned test workflow method hooks in your custom plugins. The method uses reflection to find out if the **ManualTestCase** annotation is set to the run test. If the annotation is missing or its ID is not positive, an exception is thrown. Java does not allow the same annotation twice on a method, so there is no need to check for duplicates. The logic executes before the actual test run, during the **preBeforeTest** phase. BELLATRIX catches exceptions thrown in this phase and passes them to the **beforeTestFailed** method of all plugins. **AssociatedPlugin** rethrows the exception there, so the test does not run.
```java
public class CustomTestCaseExtensionTests extends DesktopTest {
    @Override
    protected void configure() {
        super.configure();
        addPlugin(AssociatedPlugin.class);
    }

    @Test
    @ManualTestCase(id = 1532)
    public void messageChanged_When_ButtonHovered_Wpf() {
        var button = app().create().byName(Button.class, "E Button");

        button.hover();
    }
}
```
Once we created the test workflow plugin, we need to add it to the existing test workflow. It is done using the **addPlugin** method inside the **configure** method. Always call **super.configure()** first, it registers the default desktop plugins such as the app lifecycle, screenshots and videos.
```java
public class ProjectDesktopTest extends DesktopTest {
    @Override
    protected void configure() {
        super.configure();
        addPlugin(AssociatedPlugin.class);
        addListener(FailureArtifactsListener.class);
    }
}
```
You don't need to register the plugin in every test class. Create a base class for your project that extends **DesktopTest**, register your plugins and listeners in its **configure** method and inherit it in your test classes.

Screenshot and Video Generation Plug-ins
---------------------------------------
You can plug in your logic after the screenshots and videos on fail are generated.
To do a post-screenshot generation action, add a listener to the **SCREENSHOT_GENERATED** event of the **ScreenshotPlugin** class. The event arguments give you the file path through **getScreenshotPath()**.
To do a post-video generation action, add a listener to the **VIDEO_GENERATED** event of the **VideoPlugin** class. The event arguments give you the file path through **getVideoPath()**.
A convenient place for the subscription is a class that extends **Listener**, registered with **addListener** in the **configure** method as shown above. Screenshots and videos on fail are turned on with the **screenshotsOnFailEnabled** and **videosOnFailEnabled** keys of the **desktopSettings** section in **testFrameworkSettings.\<env\>.json**.
```java
public class FailureArtifactsListener extends Listener {
    private static final Consumer<ScreenshotPluginEventArgs> SCREENSHOT_GENERATED_HANDLER = e -> {
        if (new File(e.getScreenshotPath()).exists()) {
            Log.info("screenshot on fail saved to %s", e.getScreenshotPath());
        }
    };

    private static final Consumer<VideoPluginEventArgs> VIDEO_GENERATED_HANDLER = e -> {
        if (new File(e.getVideoPath()).exists()) {
            Log.info("video on fail saved to %s", e.getVideoPath());
        }
    };

    @Override
    public void addListener() {
        ScreenshotPlugin.SCREENSHOT_GENERATED.addListener(SCREENSHOT_GENERATED_HANDLER);
        VideoPlugin.VIDEO_GENERATED.addListener(VIDEO_GENERATED_HANDLER);
    }
}
```

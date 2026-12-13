---
layout: default
title:  "Extensibility- Plugins"
excerpt: "Learn how to plugin your logic in BELLATRIX test workflow using plugins."
date:   2018-06-23 06:50:17 +0200
parent: api-automation
permalink: /api-automation/extensibility-custom-test-workflow-plugins/
anchors:
  example: Example
  explanations: Explanations
---
<!-- Hidden until ApiTest requestSpecification bug is fixed -->

Introduction
------------
The test workflow plugins are way to execute your logic before each test. For example, log something in 3rd party system on test failures, creating custom logs and so on. In the example you can find a plugin that integrates a **ManualTestCase** annotation for the automated tests, containing the ID to the corresponding manual test case. The main purpose of the test workflow plugin is to stop the test if the **ManualTestCase** annotation is not set.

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
    public void preBeforeTest(TestResult result, Method memberInfo) {
        validateManualTestCaseAttribute(memberInfo);
    }

    @Override
    public void beforeTestFailed(Exception e) throws Exception {
        throw e;
    }

    private void validateManualTestCaseAttribute(Method memberInfo) {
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

- Create a new class that extends the **Plugin** base class (**solutions.bellatrix.core.plugins.Plugin**).
- Then override some of the workflow's methods adding there your logic.
- Register the workflow plugin using the **addPlugin** method of the BELLATRIX base test class.

```java
@Override
public void preBeforeTest(TestResult result, Method memberInfo) {
    validateManualTestCaseAttribute(memberInfo);
}
```
You can override all test workflow method hooks of the **Plugin** class in your custom plugins. The method uses reflection to find out if the **ManualTestCase** annotation is set to the run test. If the annotation is not set or its ID is not positive, an exception is thrown. The logic executes before the actual test run, during the **preBeforeTest** phase.
```java
@Override
public void beforeTestFailed(Exception e) throws Exception {
    throw e;
}
```
BELLATRIX catches the exceptions thrown in the before-test phase and passes them to the **beforeTestFailed** method of all plugins. By default the method does nothing. Throw the exception again so that it reaches TestNG, which reports the failure of the before-test configuration and skips the test.
```java
public class CustomTestCaseExtensionTests extends ApiTest {
    @Override
    protected void configure() {
        super.configure();
        addPlugin(AssociatedPlugin.class);
    }

    @Test
    @ManualTestCase(id = 1532)
    public void getAlbumById() {
        // ...
    }
}
```
Once we created the test workflow plugin, we need to add it to the existing test workflow. It is done using the **addPlugin** method in the **configure** method of the test class. BELLATRIX calls **configure** before the **beforeAll** method of the class.

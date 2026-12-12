---
layout: default
title:  "Extensibility- Plugin Hooks"
excerpt: "Learn how to extend the BELLATRIX plugins using hooks."
date:   2018-11-23 06:50:17 +0200
parent: ios-automation
permalink: /ios-automation/extensibility-test-workflow-hooks/
anchors:
  example: Example
  explanations: Explanations
---
Example
-------
```java
@ExecutionApp(lifecycle = Lifecycle.REUSE_IF_STARTED)
public class TestWorkflowHooksTests extends IOSTest {
    private TextField textField;
    private Button button;

    @Override
    protected void beforeAll() throws Exception {
        textField = app().create().byId(TextField.class, "IntegerA");
        button = app().create().byName(Button.class, "ComputeSumButton");

        textField.setText("1");
        button.click();
    }

    @Override
    protected void beforeEach() throws Exception {
        // Executes a logic before each test in the test class.
    }

    @Override
    protected void afterEach() {
        // Executes a logic after each test in the test class.
    }

    @Override
    protected void afterAll() throws Exception {
        // Executes a logic once after all tests in the test class.
    }

    @Test
    public void textFieldIsAboveOfButton() {
        textField.above(button).validate();
    }

    @Test
    public void textFieldIsAboveOfButton_105px() {
        textField.above(button).equal(105).validate();
    }
}
```

Explanations
------------
One of the greatest features of BELLATRIX is test workflow hooks. It gives you the possibility to execute your logic in every part of the test workflow. Also, as you can read in the next chapter write plug-ins that execute code in different places of the workflow every time. BELLATRIX provides an **IOSTest** base class for TestNG and one for JUnit 5. The examples use the TestNG one.

**BELLATRIX Default Test Workflow.**

The following methods are called once for test class:

1. Current class **configure** method executes, registering all plug-ins.
2. All plug-ins **preBeforeClass** logic executes. This is where BELLATRIX starts the app.
3. Current class **beforeAll** method executes. By default it is empty, but you can override it in each class and execute your logic. This is the place where you can set up data for your tests, call internal API services, SQL scripts and so on.
4. All plug-ins **postBeforeClass** logic executes.

In case there is an exception thrown in one of the above phases **beforeClassFailed** logic of all plug-ins is run.

The following methods are called once for each test in the class:

5. All plug-ins **preBeforeTest** logic executes.
6. Current class **beforeEach** method executes. By default it is empty, but you can override it in each class and execute your logic. You can add some logic that is executed for each test instead of copy pasting it for each test. For example- navigating to a specific screen of the app.
7. All plug-ins **postBeforeTest** logic executes.

In case there is an exception thrown in one of the above phases **beforeTestFailed** logic of all plug-ins is run.

8. All plug-ins **preAfterTest** logic executes.
9. Current class **afterEach** method executes. By default it is empty, but you can override it in each class and execute your logic.
You can add some logic that is executed after each test instead of copy pasting it. For example- deleting some entity from DB.
10. All plug-ins **postAfterTest** logic executes.

In case there is an exception thrown in one of the above phases **afterTestFailed** logic of all plug-ins is run.

The following methods are called once after all tests in the class:

11. All plug-ins **preAfterClass** logic executes.
12. Current class **afterAll** method executes. By default it is empty, but you can override it in each class and execute your logic.
13. All plug-ins **postAfterClass** logic executes.

In case there is an exception thrown in one of the above phases **afterClassFailed** logic of all plug-ins is run.

```java
@Override
protected void beforeAll() throws Exception {
    textField = app().create().byId(TextField.class, "IntegerA");
    button = app().create().byName(Button.class, "ComputeSumButton");

    textField.setText("1");
    button.click();
}
```
This is one of the ways you can use **beforeAll**. You can create all elements in the **beforeAll**, create all necessary data for the tests and execute the actual tests logic but without asserting anything. Then in each separate test execute single assert or validate method. Following the best testing practices- having a single assertion in a test. If you execute multiple assertions and if one of them fails, the next ones are not executed which may lead to missing some major clue about a bug in your product. The test class uses **Lifecycle.REUSE_IF_STARTED**, so the app is not restarted between the tests and keeps the state from **beforeAll**. Anyhow, BELLATRIX allows you to write your tests the standard way of executing the primary logic in the tests or reuse some of it through the usage of **beforeEach** and **afterEach** methods.
```java
@Override
protected void beforeEach() throws Exception {
    // ...
}
```
Executes a logic before each test in the test class.
```java
@Override
protected void afterEach() {
    // ...
}
```
Executes a logic after each test in the test class.

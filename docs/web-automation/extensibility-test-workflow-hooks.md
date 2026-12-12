---
layout: default
title:  "Extensibility – Plugin Hooks"
excerpt: "Learn how to extend the BELLATRIX plugins using hooks."
date:   2018-06-23 06:50:17 +0200
parent: web-automation
permalink: /web-automation/extensibility-test-workflow-hooks/
anchors:
  example: Example
  explanations: Explanations
---
Example
-------
```java
public class TestWorkflowHooksTests extends WebTest {
    private static Select sortDropDown;
    private static Anchor protonRocketAnchor;

    @Override
    protected void beforeAll() throws Exception {
        // Executes a logic once before all tests in the test class.
    }

    @Override
    protected void beforeEach() throws Exception {
        sortDropDown =
                app().create().byXPath(Select.class, "//*[@id='main']/div[1]/form/select");
        protonRocketAnchor =
                app().create().byXPath(Anchor.class, "//*[@id='main']/div[2]/ul/li[1]/a[1]");

        app().navigate().to("http://demos.bellatrix.solutions/");

        sortDropDown.selectByText("Sort by price: low to high");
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
    public void sortDropDownIsAboveOfProtonRocketAnchor() {
        sortDropDown.above(protonRocketAnchor).validate();
    }

    @Test
    public void sortDropDownIsAboveOfProtonRocketAnchor_41px() {
        sortDropDown.above(protonRocketAnchor).equal(41).validate();
    }

    @Test
    public void sortDropDownIsAboveOfProtonRocketAnchor_GreaterThan40px() {
        sortDropDown.above(protonRocketAnchor).greaterThan(40).validate();
    }

    @Test
    public void sortDropDownIsAboveOfProtonRocketAnchor_GreaterThanOrEqual41px() {
        sortDropDown.above(protonRocketAnchor).greaterThanOrEqual(41).validate();
    }

    @Test
    public void sortDropDownIsNearTopOfProtonRocketAnchor_GreaterThan40px() {
        sortDropDown.topInside(protonRocketAnchor).greaterThan(40).validate();
    }
}
```

Explanations
------------
One of the greatest features of BELLATRIX is test workflow hooks. It gives you the possibility to execute your logic in every part of the test workflow. Also, as you can read in the next chapter write plugins that execute code in different places of the workflow every time. This is happening no matter what test framework you use- TestNG or JUnit 5. The example uses the TestNG base class **solutions.bellatrix.web.infrastructure.testng.WebTest**.

**BELLATRIX Default Test Workflow.**

The following methods are called once for test class:

1. Current class **configure** method executes, registering all plugins and listeners.
2. All plugins **preBeforeClass** logic executes.
3. Current class **beforeAll** method executes. By default it is empty, but you can override it in each class and execute your logic. This is the place where you can set up data for your tests, call internal API services, SQL scripts and so on.
4. All plugins **postBeforeClass** logic executes.

In case there is an exception thrown in one of the above phases **beforeClassFailed** logic of all plugins is run.

The following methods are called once for each test in the class:

5. All plugins **preBeforeTest** logic executes.
6. Current class **beforeEach** method executes. By default it is empty, but you can override it in each class and execute your logic. You can add some logic that is executed for each test instead of copy pasting it for each test. For example- navigating to a specific web page.
7. All plugins **postBeforeTest** logic executes.

In case there is an exception thrown in one of the above phases **beforeTestFailed** logic of all plugins is run.

8. All plugins **preAfterTest** logic executes.
9. Current class **afterEach** method executes. By default it is empty, but you can override it in each class and execute your logic.
You can add some logic that is executed after each test instead of copy pasting it. For example- deleting some entity from DB.
10. All plugins **postAfterTest** logic executes.

In case there is an exception thrown in one of the above phases **afterTestFailed** logic of all plugins is run.

The following methods are called once after all tests in the class:

11. All plugins **preAfterClass** logic executes.
12. Current class **afterAll** method executes. By default it is empty, but you can override it in each class and execute your logic. This is the place where you can execute cleanup scripts after all tests have finished executing.
13. All plugins **postAfterClass** logic executes.

In case there is an exception thrown in one of the above phases **afterClassFailed** logic of all plugins is run.

**Note**: *The base class calls **configure**, **beforeAll** and **afterAll** from its TestNG **@BeforeClass** and **@AfterClass** methods, and **beforeEach** and **afterEach** from its **@BeforeMethod** and **@AfterMethod** methods. Override the BELLATRIX hooks instead of adding your own TestNG configuration methods, so the plugins run around your logic. In the JUnit 5 base class **solutions.bellatrix.web.infrastructure.junit.WebTest** the hook executed after all tests is called **afterClass** instead of **afterAll**.*

```java
@Override
protected void beforeEach() throws Exception {
    sortDropDown =
            app().create().byXPath(Select.class, "//*[@id='main']/div[1]/form/select");
    protonRocketAnchor =
            app().create().byXPath(Anchor.class, "//*[@id='main']/div[2]/ul/li[1]/a[1]");

    app().navigate().to("http://demos.bellatrix.solutions/");

    sortDropDown.selectByText("Sort by price: low to high");
}
```
This is one of the ways you can use **beforeEach**. You can create all elements and the necessary data for the tests and execute the actual tests logic but without asserting anything. Then in each separate test execute single assert or validate method. Following the best testing practices- having a single assertion in a test. If you execute multiple assertions and if one of them fails, the next ones are not executed which may lead to missing some major clue about a bug in your product. Anyhow, BELLATRIX allows you to write your tests the standard way of executing the primary logic in the tests or reuse some of it through the usage of **beforeEach** and **afterEach** methods.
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

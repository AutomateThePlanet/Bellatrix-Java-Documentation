---
layout: default
title:  "Extensibility – Plugin Hooks"
excerpt: "Learn how to extend the BELLATRIX plugins using hooks."
date:   2018-06-23 06:50:17 +0200
parent: api-automation
permalink: /api-automation/extensibility-test-workflow-hooks/
anchors:
  example: Example
  explanations: Explanations
---
Requires BELLATRIX Java 4.7.0.0 or later.

Example
-------
```java
public class TestWorkflowHooksTests extends ApiTest {
    private Response putResponse;
    private Album updatedAlbum;

    @Override
    protected void beforeAll() throws Exception {
        var album = beforeAllRequest().get("api/Albums/11").as(Album.class);

        album.setTitle("Unique Title");

        putResponse = beforeAllRequest()
                .body(album)
                .put("api/Albums/11");

        updatedAlbum = beforeAllRequest().get("api/Albums/11").as(Album.class);
    }

    @Override
    protected void beforeEach() {
        super.beforeEach();
        // Executes a logic before each test in the test class.
    }

    @Override
    protected void afterEach() {
        super.afterEach();
        // Executes a logic after each test in the test class.
    }

    @Override
    protected void afterAll() throws Exception {
        // Executes a logic once after all tests in the test class.
    }

    @Test
    public void updatedContentContainsUpdatedTitle() {
        Assert.assertEquals(updatedAlbum.getTitle(), "Unique Title");
    }

    @Test
    public void putRequestUnder2Seconds() {
        Assert.assertTrue(putResponse.time() < 2000);
    }

    @Test
    public void putResponseNotNull() {
        Assert.assertNotNull(putResponse.asString());
    }

    @Test
    public void putResponseStatusCodeIsOk() {
        Assert.assertEquals(putResponse.statusCode(), 200);
    }

    @Test
    public void albumReturned_When_GetUpdatedAlbum() {
        var album = givenRequest().get("api/Albums/11").as(Album.class);

        Assert.assertEquals(album.getTitle(), "Unique Title");
    }

    // givenRequest() is not ready in beforeAll: ApiTest builds its specification in beforeEach.
    private RequestSpecification beforeAllRequest() {
        return RestAssured.given()
                .baseUri(getBaseUri())
                .basePath(getBasePath())
                .contentType(ContentType.JSON);
    }
}
```

Explanations
------------
One of the greatest features of BELLATRIX is test workflow hooks. It gives you the possibility to execute your logic in every part of the test workflow. Also, as you can read in the next chapter, you can write plugins that execute code in different places of the workflow every time. This is happening no matter what test framework you use, TestNG or JUnit.

BELLATRIX Default Test Workflow.

The following methods are called once for test class:

1. Current class **configure** method executes. This is the place where you register your plugins.
2. All plugins **preBeforeClass** logic executes.
3. Current class **beforeAll** method executes. By default it is empty, but you can override it in each class and execute your logic. This is the place where you can set up data for your tests, call internal API services, SQL scripts and so on.
4. All plugins **postBeforeClass** logic executes.

In case there is an exception thrown in one of the above phases **beforeClassFailed** logic of all plugins is run.

The following methods are called once for each test in the class:

5. All plugins **preBeforeTest** logic executes.
6. Current class **beforeEach** method executes. **ApiTest** uses it to build the request specification behind **givenRequest()**, so call **super.beforeEach()** when you override it. You can add some logic that is executed for each test instead of copy pasting it for each test.
7. All plugins **postBeforeTest** logic executes.

In case there is an exception thrown in one of the above phases **beforeTestFailed** logic of all plugins is run.

8. All plugins **preAfterTest** logic executes.
9. Current class **afterEach** method executes. **ApiTest** uses it to reset REST Assured, so call **super.afterEach()** when you override it. You can add some logic that is executed after each test instead of copy pasting it. For example, deleting some entity from DB.
10. All plugins **postAfterTest** logic executes.

In case there is an exception thrown in one of the above phases **afterTestFailed** logic of all plugins is run.

After all tests in the class:

11. All plugins **preAfterClass** logic executes.
12. Current class **afterAll** method executes. By default it is empty, but you can override it in each class and execute your logic.
13. All plugins **postAfterClass** logic executes.

In case there is an exception thrown in one of the above phases **afterClassFailed** logic of all plugins is run.

```java
@Override
protected void beforeAll() throws Exception {
    var album = beforeAllRequest().get("api/Albums/11").as(Album.class);

    album.setTitle("Unique Title");

    putResponse = beforeAllRequest()
            .body(album)
            .put("api/Albums/11");

    updatedAlbum = beforeAllRequest().get("api/Albums/11").as(Album.class);
}
```
This is one of the ways you can use **beforeAll**. You can create all necessary data for the tests and execute the actual test logic once, without asserting anything. Then in each separate test execute a single assertion. Following the best testing practices, having a single assertion in a test. If you execute multiple assertions and if one of them fails, the next ones are not executed which may lead to missing some major clue about a bug in your product. Anyhow, BELLATRIX allows you to write your tests the standard way of executing the primary logic in the tests or reuse some of it through the usage of **beforeEach** and **afterEach** methods.
```java
private RequestSpecification beforeAllRequest() {
    return RestAssured.given()
            .baseUri(getBaseUri())
            .basePath(getBasePath())
            .contentType(ContentType.JSON);
}
```
In the tests use **givenRequest()**, as in **albumReturned_When_GetUpdatedAlbum**. It is not available in **beforeAll** yet, because **ApiTest** builds the request specification behind it in **beforeEach**, which runs after **beforeAll**. For the requests in **beforeAll**, build the request yourself from **getBaseUri()** and **getBasePath()**, which return the values of the **apiSettings** section.
```java
@Override
protected void beforeEach() {
    super.beforeEach();
    // ...
}
```
Executes a logic before each test in the test class.
```java
@Override
protected void afterEach() {
    super.afterEach();
    // ...
}
```
Executes a logic after each test in the test class.

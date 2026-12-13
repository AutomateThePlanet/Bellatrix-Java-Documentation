---
layout: default
title:  "Logging"
excerpt: "Learn how to use the BELLATRIX logging library."
date:   2018-06-23 06:50:17 +0200
parent: api-automation
permalink: /api-automation/logging/
anchors:
  example: Example
  explanations: Explanations
---
<!-- Hidden until ApiTest requestSpecification bug is fixed -->

Example
-------
```java
public class LoggingTests extends ApiTest {
    @Test
    public void getAlbumById() {
        Log.info("Before GET request. CUSTOM MESSAGE ###");
        var album = RestAssured.given()
                .baseUri(getBaseUri())
                .basePath(getBasePath())
                .get("api/Albums/10")
                .as(Album.class);

        Assert.assertEquals(album.getAlbumId(), 10);
    }
}
```

Explanations
------------
```java
Log.info("Before GET request. CUSTOM MESSAGE ###");
```
Sometimes is useful to add information to the generated test log. To do it you can use the BELLATRIX built-in logger through the static methods of the **Log** class (**solutions.bellatrix.core.utilities.Log**). **Log.info** writes the message to the standard output, so you see it in the output of your test run, in the IDE or in the CI console. **Log.error** writes to the standard error output. Both methods accept a format string with arguments, the same way as **String.format**.
```java
Log.info("Album with ID %d requested.", 10);
```
Each logged message is also broadcast to the **LOGGED_INFO** (or **LOGGED_ERROR**) and **LOGGED_ENTRY** event listeners of the **Log** class, so a plugin can forward the messages to another system.

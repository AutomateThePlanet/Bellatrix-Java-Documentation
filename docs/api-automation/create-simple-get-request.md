---
layout: default
title:  "Create Simple GET Request"
excerpt: "Learn how create a simple GET request using BELLATRIX API library."
date:   2018-06-23 06:50:17 +0200
parent: api-automation
permalink: /api-automation/create-simple-get-request/
anchors:
  example: Example
  explanations: Explanations
---
<!-- Hidden until ApiTest requestSpecification bug is fixed -->

Example
-------
```java
public class CreateSimpleRequestTests extends ApiTest {
    @Test
    public void getAlbumById() {
        var response = RestAssured.given()
                .baseUri(getBaseUri())
                .basePath(getBasePath())
                .get("api/Albums/10");

        var album = response.as(Album.class);

        Assert.assertEquals(album.getAlbumId(), 10);
    }
}
```
```java
public class Album {
    private int albumId;
    private String title;
    private int artistId;

    public int getAlbumId() {
        return albumId;
    }

    public String getTitle() {
        return title;
    }

    public void setTitle(String title) {
        this.title = title;
    }

    public int getArtistId() {
        return artistId;
    }
}
```

Explanations
------------
```java
public class CreateSimpleRequestTests extends ApiTest
```
All BELLATRIX API test classes should extend the **ApiTest** base class. For TestNG import it from **solutions.bellatrix.api.infrastructure.testng**, for JUnit from **solutions.bellatrix.api.infrastructure.junit**. This way your tests run in the BELLATRIX test workflow and can use its plugins and hooks.
```java
@Test
```
All TestNG tests should be marked with the **@Test** annotation.
```java
var response = RestAssured.given()
        .baseUri(getBaseUri())
        .basePath(getBasePath())
        .get("api/Albums/10");
```
BELLATRIX Java API tests send their requests with [REST Assured](https://rest-assured.io/), which comes with the **bellatrix.api** dependency. The **getBaseUri** and **getBasePath** methods of **ApiTest** read the base URI and the base path of your API from the **apiSettings** section of the **testFrameworkSettings.<environment>.json** file. In the **get** method you pass only the rest of the URL.
```json
"apiSettings": {
    "baseUri": "http://localhost:60715/",
    "basePath": "",
    "headers": []
}
```
**ApiTest** reads the **headers** list before each test, so keep the key in the section, even as an empty list.
```java
var album = response.as(Album.class);
```
The **as** method converts the JSON response to the specified Java class. **Album** is a plain Java class with the same fields as the JSON response. REST Assured uses the JSON library on your classpath for the conversion; **bellatrix.core** depends on Gson.
```java
Assert.assertEquals(album.getAlbumId(), 10);
```
After you have the response object, you can make all kinds of assertions. The TestNG **Assert** methods take the actual value first and the expected value second.

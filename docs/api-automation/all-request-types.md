---
layout: default
title:  "All Request Types"
excerpt: "Learn what are all BELLATRIX API request types and how to use them.."
date:   2018-06-23 06:50:17 +0200
parent: api-automation
permalink: /api-automation/all-request-types/
anchors:
  example: Example
  explanations: Explanations
---
Requires BELLATRIX Java 4.7.0.0 or later.

Example
-------
```java
public class AllRequestTypesTests extends ApiTest {
    @Test
    public void contentPopulated_When_GetAlbums() {
        var response = givenRequest().get("api/Albums");

        Assert.assertNotNull(response.asString());
    }

    @Test
    public void dataPopulatedAsList_When_GetAlbums() {
        var albums = givenRequest().get("api/Albums").as(Album[].class);

        Assert.assertEquals(albums.length, 347);
    }

    @Test
    public void dataPopulated_When_GetAlbumById() {
        var album = givenRequest().get("api/Albums/10").as(Album.class);

        Assert.assertEquals(album.getAlbumId(), 10);
    }

    @Test
    public void contentPopulated_When_GetAlbumById() {
        var response = givenRequest().get("api/Albums/10");

        Assert.assertNotNull(response.asString());
    }

    @Test
    public void dataUpdated_When_PutModifiedContent() {
        var album = givenRequest().get("api/Albums/11").as(Album.class);

        String updatedTitle = UUID.randomUUID().toString();
        album.setTitle(updatedTitle);

        givenRequest()
                .body(album)
                .put("api/Albums/11");

        var updatedAlbum = givenRequest().get("api/Albums/11").as(Album.class);

        Assert.assertEquals(updatedAlbum.getTitle(), updatedTitle);
    }

    @Test
    public void contentPopulated_When_NewGenreInsertedViaPost() {
        var newGenre = createUniqueGenre();

        var response = givenRequest()
                .body(newGenre)
                .post("api/Genres");

        Assert.assertNotNull(response.asString());
    }

    @Test
    public void dataPopulated_When_NewGenreInsertedViaPost() {
        var newGenre = createUniqueGenre();

        var createdGenre = givenRequest()
                .body(newGenre)
                .post("api/Genres")
                .as(Genre.class);

        Assert.assertEquals(createdGenre.getName(), newGenre.getName());
    }

    @Test
    public void artistDeleted_When_PerformDeleteRequest() {
        var newArtist = createUniqueArtist();
        givenRequest()
                .body(newArtist)
                .post("api/Artists");

        var response = givenRequest().delete("api/Artists/" + newArtist.getArtistId());

        Assert.assertEquals(response.statusCode() / 100, 2);
    }

    private Artist createUniqueArtist() {
        var artists = givenRequest().get("api/Artists").as(Artist[].class);
        var newArtist = new Artist();
        newArtist.setName(app().getFaker().name().fullName());
        newArtist.setArtistId(Arrays.stream(artists).mapToInt(Artist::getArtistId).max().orElse(0) + 1);
        return newArtist;
    }

    private Genre createUniqueGenre() {
        var genres = givenRequest().get("api/Genres").as(Genre[].class);
        var newGenre = new Genre();
        newGenre.setName(app().getFaker().music().genre());
        newGenre.setGenreId(Arrays.stream(genres).mapToInt(Genre::getGenreId).max().orElse(0) + 1);
        return newGenre;
    }
}
```

Explanations
------------
```java
var response = givenRequest().get("api/Albums");
```
All requests in the test class start with **givenRequest()** from the **ApiTest** base class. It returns a REST Assured request built from the **apiSettings** section of **testFrameworkSettings.\<environment\>.json** (base URI, base path, headers) with the JSON content type, see [Create Simple GET Request](../create-simple-get-request/). The **get**, **post**, **put** and **delete** methods make the request against the rest of the URL that you pass. **Album**, **Genre** and **Artist** are plain Java classes with the fields of the JSON responses and getters and setters for them.
```java
@Test
public void contentPopulated_When_GetAlbums() {
    var response = givenRequest().get("api/Albums");

    Assert.assertNotNull(response.asString());
}
```
Make a GET request without converting the response to a Java object. **asString** returns the body in its native format, JSON or XML.
```java
@Test
public void dataPopulatedAsList_When_GetAlbums() {
    var albums = givenRequest().get("api/Albums").as(Album[].class);

    Assert.assertEquals(albums.length, 347);
}
```
To convert a JSON array, pass an array type to the **as** method. You get a Java array of the converted objects.
```java
var album = givenRequest().get("api/Albums/10").as(Album.class);
```
Make a GET request and convert the response to a Java object. Even then you can keep the response object and read the original text body through **asString**, as in the **contentPopulated_When_GetAlbumById** test.
```java
@Test
public void dataUpdated_When_PutModifiedContent() {
    var album = givenRequest().get("api/Albums/11").as(Album.class);

    String updatedTitle = UUID.randomUUID().toString();
    album.setTitle(updatedTitle);

    givenRequest()
            .body(album)
            .put("api/Albums/11");

    var updatedAlbum = givenRequest().get("api/Albums/11").as(Album.class);

    Assert.assertEquals(updatedAlbum.getTitle(), updatedTitle);
}
```
First we get an existing album. After that we change the title and create a PUT request. Pass the changed object to the **body** method; the request already has the JSON content type, so REST Assured serializes the object to JSON. Use the **put** method to make the PUT request.
```java
@Test
public void contentPopulated_When_NewGenreInsertedViaPost() {
    var newGenre = createUniqueGenre();

    var response = givenRequest()
            .body(newGenre)
            .post("api/Genres");

    Assert.assertNotNull(response.asString());
}
```
Create a new genre. Create a POST request and add the new object as JSON body. Use the **post** method to make the POST request. Read the native text response through **asString**.
```java
var createdGenre = givenRequest()
        .body(newGenre)
        .post("api/Genres")
        .as(Genre.class);
```
Call **as** on the POST response to convert it to a Java object.
```java
@Test
public void artistDeleted_When_PerformDeleteRequest() {
    var newArtist = createUniqueArtist();
    givenRequest()
            .body(newArtist)
            .post("api/Artists");

    var response = givenRequest().delete("api/Artists/" + newArtist.getArtistId());

    Assert.assertEquals(response.statusCode() / 100, 2);
}
```
First create a new artist and post it. Then make a DELETE request to remove it and check that the status code is in the 2xx range.
```java
newGenre.setName(app().getFaker().music().genre());
```
The **app()** method of **ApiTest** gives you the BELLATRIX **App** service. Its **getFaker** method returns a [Java Faker](https://github.com/DiUS/java-faker) instance that you can use to generate unique test data.

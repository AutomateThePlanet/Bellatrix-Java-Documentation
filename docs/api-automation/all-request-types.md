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
<!-- Hidden until ApiTest requestSpecification bug is fixed -->

Example
-------
```java
public class AllRequestTypesTests extends ApiTest {
    @Test
    public void contentPopulated_When_GetAlbums() {
        var response = request().get("api/Albums");

        Assert.assertNotNull(response.asString());
    }

    @Test
    public void dataPopulatedAsList_When_GetAlbums() {
        var albums = request().get("api/Albums").as(Album[].class);

        Assert.assertEquals(albums.length, 347);
    }

    @Test
    public void dataPopulated_When_GetAlbumById() {
        var album = request().get("api/Albums/10").as(Album.class);

        Assert.assertEquals(album.getAlbumId(), 10);
    }

    @Test
    public void contentPopulated_When_GetAlbumById() {
        var response = request().get("api/Albums/10");

        Assert.assertNotNull(response.asString());
    }

    @Test
    public void dataUpdated_When_PutModifiedContent() {
        var album = request().get("api/Albums/11").as(Album.class);

        String updatedTitle = UUID.randomUUID().toString();
        album.setTitle(updatedTitle);

        request().contentType(ContentType.JSON)
                .body(album)
                .put("api/Albums/11");

        var updatedAlbum = request().get("api/Albums/11").as(Album.class);

        Assert.assertEquals(updatedAlbum.getTitle(), updatedTitle);
    }

    @Test
    public void contentPopulated_When_NewGenreInsertedViaPost() {
        var newGenre = createUniqueGenre();

        var response = request().contentType(ContentType.JSON)
                .body(newGenre)
                .post("api/Genres");

        Assert.assertNotNull(response.asString());
    }

    @Test
    public void dataPopulated_When_NewGenreInsertedViaPost() {
        var newGenre = createUniqueGenre();

        var createdGenre = request().contentType(ContentType.JSON)
                .body(newGenre)
                .post("api/Genres")
                .as(Genre.class);

        Assert.assertEquals(createdGenre.getName(), newGenre.getName());
    }

    @Test
    public void artistDeleted_When_PerformDeleteRequest() {
        var newArtist = createUniqueArtist();
        request().contentType(ContentType.JSON)
                .body(newArtist)
                .post("api/Artists");

        var response = request().delete("api/Artists/" + newArtist.getArtistId());

        Assert.assertEquals(response.statusCode() / 100, 2);
    }

    private RequestSpecification request() {
        return RestAssured.given()
                .baseUri(getBaseUri())
                .basePath(getBasePath());
    }

    private Artist createUniqueArtist() {
        var artists = request().get("api/Artists").as(Artist[].class);
        var newArtist = new Artist();
        newArtist.setName(app().getFaker().name().fullName());
        newArtist.setArtistId(Arrays.stream(artists).mapToInt(Artist::getArtistId).max().orElse(0) + 1);
        return newArtist;
    }

    private Genre createUniqueGenre() {
        var genres = request().get("api/Genres").as(Genre[].class);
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
private RequestSpecification request() {
    return RestAssured.given()
            .baseUri(getBaseUri())
            .basePath(getBasePath());
}
```
All requests in the test class start from the same REST Assured request specification. **getBaseUri** and **getBasePath** come from the **ApiTest** base class and return the values of the **apiSettings** section of **testFrameworkSettings.<environment>.json**. The **get**, **post**, **put** and **delete** methods of the specification make the request against the rest of the URL that you pass. **Album**, **Genre** and **Artist** are plain Java classes with the fields of the JSON responses and getters and setters for them.
```java
@Test
public void contentPopulated_When_GetAlbums() {
    var response = request().get("api/Albums");

    Assert.assertNotNull(response.asString());
}
```
Make a GET request without converting the response to a Java object. **asString** returns the body in its native format, JSON or XML.
```java
@Test
public void dataPopulatedAsList_When_GetAlbums() {
    var albums = request().get("api/Albums").as(Album[].class);

    Assert.assertEquals(albums.length, 347);
}
```
To convert a JSON array, pass an array type to the **as** method. You get a Java array of the converted objects.
```java
var album = request().get("api/Albums/10").as(Album.class);
```
Make a GET request and convert the response to a Java object. Even then you can keep the response object and read the original text body through **asString**, as in the **contentPopulated_When_GetAlbumById** test.
```java
@Test
public void dataUpdated_When_PutModifiedContent() {
    var album = request().get("api/Albums/11").as(Album.class);

    String updatedTitle = UUID.randomUUID().toString();
    album.setTitle(updatedTitle);

    request().contentType(ContentType.JSON)
            .body(album)
            .put("api/Albums/11");

    var updatedAlbum = request().get("api/Albums/11").as(Album.class);

    Assert.assertEquals(updatedAlbum.getTitle(), updatedTitle);
}
```
First we get an existing album. After that we change the title and create a PUT request. Set the content type to JSON and pass the changed object to the **body** method; REST Assured serializes it to JSON. Use the **put** method to make the PUT request.
```java
@Test
public void contentPopulated_When_NewGenreInsertedViaPost() {
    var newGenre = createUniqueGenre();

    var response = request().contentType(ContentType.JSON)
            .body(newGenre)
            .post("api/Genres");

    Assert.assertNotNull(response.asString());
}
```
Create a new genre. Create a POST request and add the new object as JSON body. Use the **post** method to make the POST request. Read the native text response through **asString**.
```java
var createdGenre = request().contentType(ContentType.JSON)
        .body(newGenre)
        .post("api/Genres")
        .as(Genre.class);
```
Call **as** on the POST response to convert it to a Java object.
```java
@Test
public void artistDeleted_When_PerformDeleteRequest() {
    var newArtist = createUniqueArtist();
    request().contentType(ContentType.JSON)
            .body(newArtist)
            .post("api/Artists");

    var response = request().delete("api/Artists/" + newArtist.getArtistId());

    Assert.assertEquals(response.statusCode() / 100, 2);
}
```
First create a new artist and post it. Then make a DELETE request to remove it and check that the status code is in the 2xx range.
```java
newGenre.setName(app().getFaker().music().genre());
```
The **app()** method of **ApiTest** gives you the BELLATRIX **App** service. Its **getFaker** method returns a [Java Faker](https://github.com/DiUS/java-faker) instance that you can use to generate unique test data.

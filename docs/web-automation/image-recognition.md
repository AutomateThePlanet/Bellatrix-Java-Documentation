---
layout: default
title:  "Image Recognition"
excerpt: "Learn how to use the BELLATRIX Image Recognition library."
date:   2018-06-22 06:50:17 +0200
parent: web-automation
permalink: /web-automation/image-recognition/
anchors:
  introduction: Introduction
  example: Example
  explanations: Explanations
  configuration: Configuration
---
Introduction
-------
BELLATRIX can locate components by an image instead of a locator. You give it a picture of the part of the page you want, encoded as Base64. BELLATRIX takes a screenshot of the browser, finds the picture in it with OpenCV template matching and works with the component at that position. This is useful for parts of a page that are hard to locate otherwise, such as canvas elements, charts or images without stable attributes.

The OpenCV support comes with the **bellatrix.web** module (through the **bellatrix.plugins.opencv** dependency), so you do not need to add anything to your project. To produce the Base64 text of an image and to check how well it matches a page, you can use the [OpenCV Image Match Finder](https://automatetheplanet.github.io/OpenCV-Image-Match-Finder/) tool.

Example
-------
```java
public enum EncodedImageDemo implements Base64Encodable {
    FALCON_9("falcon9", "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAA...", 50, 25),
    FALCON_9_BACK_BUTTON("falcon9BackButton", "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAA..."),
    COMMENT_TEXT_AREA("commentTextArea", "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAA...");

    private final String imageName;
    private final String encodedImage;
    private int xOffset = 0;
    private int yOffset = 0;

    EncodedImageDemo(String imageName, String encodedImage, int xOffset, int yOffset) {
        this.imageName = imageName;
        this.encodedImage = encodedImage;
        this.xOffset = xOffset;
        this.yOffset = yOffset;
    }

    EncodedImageDemo(String imageName, String encodedImage) {
        this.imageName = imageName;
        this.encodedImage = encodedImage;
    }

    @Override
    public String getBase64Image() {
        return encodedImage;
    }

    @Override
    public String getImageName() {
        return imageName;
    }

    @Override
    public int getXOffset() {
        return xOffset;
    }

    @Override
    public int getYOffset() {
        return yOffset;
    }
}
```
```java
@ExecutionBrowser(browser = Browser.CHROME, lifecycle = Lifecycle.RESTART_EVERY_TIME)
public class OpenCvDemoTests extends WebTest {
    @Override
    protected void beforeEach() throws Exception {
        app().browser().setSize(1920, 1080);
    }

    @Test
    public void productPageOpened_When_Falcon9ImageClicked() {
        var falcon9Image = app().create().byImage(ActionImage.class, EncodedImageDemo.FALCON_9);

        app().navigate().to("http://demos.bellatrix.solutions/");
        falcon9Image.click();

        app().browser().assertLandedOnPage("product/falcon-9");
    }

    @Test
    public void productPageOpened_When_Falcon9ButtonClicked() {
        var falcon9Button = app().create().byImage(Button.class, EncodedImageDemo.FALCON_9);

        app().navigate().to("http://demos.bellatrix.solutions/");
        falcon9Button.click();

        app().browser().assertLandedOnPage("product/falcon-9");
    }

    @Test
    public void linkDropped_When_BackButtonImageDraggedToCommentTextArea() {
        var emailNotes = app().create().byId(Span.class, "email-notes");
        var commentTextArea = app().create().byId(TextArea.class, "comment");
        var falcon9BackButtonImage = app().create().byImage(ActionImage.class, EncodedImageDemo.FALCON_9_BACK_BUTTON);
        var commentTextAreaImage = app().create().byImage(ActionImage.class, EncodedImageDemo.COMMENT_TEXT_AREA);

        app().navigate().to("https://demos.bellatrix.solutions/2018/04/06/proton-rocket-family/");
        emailNotes.scrollToVisible();
        falcon9BackButtonImage.dragAndDrop(commentTextAreaImage);

        commentTextArea.validateTextIs("https://demos.bellatrix.solutions/2018/04/06/hello-world/");
    }
}
```

Explanations
------------
```java
public enum EncodedImageDemo implements Base64Encodable {
    FALCON_9("falcon9", "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAA...", 50, 25),
```
An image locator is any object that implements the **Base64Encodable** interface (package **solutions.bellatrix.plugins.opencv**): the Base64 text of the image, a name used in the logs, and an optional X and Y offset. An enum is a convenient way to keep all images of a project in one place. The Base64 values above are shortened; in your project they hold the full text of the image. When both offsets are 0, BELLATRIX works with the center of the found image. Otherwise it uses the point at the given offset from the top-left corner of the image.
```java
var falcon9Image = app().create().byImage(ActionImage.class, EncodedImageDemo.FALCON_9);
```
**app().create().byImage** creates a component located by image. The image is searched when you use the component, not when you create it, so you can create it before the navigation. **ActionImage** is a component that performs mouse actions at the position of the image: **click**, **rightClick**, **hover** and **dragAndDrop**.
```java
var falcon9Button = app().create().byImage(Button.class, EncodedImageDemo.FALCON_9);
```
You can locate any other BELLATRIX component by image too. Then BELLATRIX takes the HTML element at the position of the image, and you use the component as usual. **allByImage** returns a list of components.
```java
falcon9BackButtonImage.dragAndDrop(commentTextAreaImage);
```
Drags the first image and drops it on the position of the second one.
```java
app().browser().setSize(1920, 1080);
```
The match is done on a screenshot of the visible part of the page, so scroll the area you need into view and keep the window size of the test the same as when the images were captured.

Configuration
-------------
```json
"openCvServiceSettings": {
    "defaultMatchThreshold": "0.9"
}
```
The **openCvServiceSettings** section of the **testFrameworkSettings.\<env\>.json** file sets the match threshold for all image locators. **defaultMatchThreshold** is the minimum similarity (from 0 to 1) for an image to count as found; when no match reaches it, the action fails. Without this section, the threshold is 0.8.

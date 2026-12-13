---
layout: default
title:  "Capture HTTP Traffic"
excerpt: "Learn to capture HTTP traffic and make assertions using BELLATRIX."
date:   2018-06-23 06:50:17 +0200
parent: web-automation
permalink: /web-automation/capture-http-traffic/
anchors:
  example: Example
  explanations: Explanations
  configuration: Configuration
---
Example
-------
```java
@ExecutionBrowser(browser = Browser.CHROME, lifecycle = Lifecycle.RESTART_EVERY_TIME)
public class CaptureHttpTrafficTests extends WebTest {
    @Test
    public void captureTrafficTests() {
        app().navigate().to("http://demos.bellatrix.solutions/");

        Select sortDropDown = app().create().byNameEnding(Select.class, "orderby");
        Anchor protonMReadMoreButton = app().create().byInnerTextContaining(Anchor.class, "Read more");
        Anchor addToCartFalcon9 = app().create().byAttributeContaining(Anchor.class, "data-product_id", "28").toBeClickable();
        Anchor viewCartButton = app().create().byClassContaining(Anchor.class, "added_to_cart wc-forward").toBeClickable();

        sortDropDown.selectByText("Sort by price: low to high");
        protonMReadMoreButton.hover();
        addToCartFalcon9.focus();
        addToCartFalcon9.click();
        viewCartButton.click();

        ProxyServer.assertNoErrorCodes();

        ProxyServer.assertNoLargeImagesRequested();

        ProxyServer.assertRequestMade("http://demos.bellatrix.solutions/favicon.ico");
    }

    @Test
    public void blockRequestsTest() {
        ProxyServer.blockRequestByUrl("http://demos.bellatrix.solutions/favicon.ico");

        app().navigate().to("http://demos.bellatrix.solutions/");

        Anchor addToCartFalcon9 = app().create().byAttributeContaining(Anchor.class, "data-product_id", "28").toBeClickable();
        Anchor viewCartButton = app().create().byClassContaining(Anchor.class, "added_to_cart wc-forward").toBeClickable();

        addToCartFalcon9.click();
        viewCartButton.click();

        ProxyServer.assertRequestNotMade("http://demos.bellatrix.solutions/welcome", HttpMethod.GET);
    }
}
```

Explanations
------------
Capturing HTTP traffic is one of the most requested features for WebDriver. However, by design WebDriver does not include such a feature. BELLATRIX adds it through a BrowserMob proxy, exposed by the **ProxyServer** class (package **solutions.bellatrix.web.infrastructure**).

When capturing is turned on in the configuration (see below), BELLATRIX starts the proxy together with the browser, routes the browser through it and records every request and response. The proxy is stopped when the browser is closed. The assertion and blocking methods are static methods of **ProxyServer**.
```java
ProxyServer.assertNoErrorCodes();
```
Asserts that none of the captured responses has an error status code (above 400). This way you can catch problems with images or CSS files that were not loaded.
```java
ProxyServer.assertNoLargeImagesRequested();
```
Asserts that no image larger than 40,000 bytes was downloaded. Use it to make sure that your images are optimised.
```java
ProxyServer.assertRequestMade("http://demos.bellatrix.solutions/favicon.ico");
```
Asserts that a request was made to a URL that contains the given text.
```java
ProxyServer.blockRequestByUrl("http://demos.bellatrix.solutions/favicon.ico");
```
Blocks the requests that match the given URL pattern (a regular expression); the proxy answers them with status code 407. To make pages load faster, you can block services that you do not need in test environments, for example analytics scripts. An overload takes an **HttpMethod** to block only one method, and **ProxyServer.clearblockRequestList()** removes all blocks.
```java
ProxyServer.assertRequestNotMade("http://demos.bellatrix.solutions/welcome", HttpMethod.GET);
```
Asserts that no request with the given method (**org.openqa.selenium.remote.http.HttpMethod**) was made to a URL that contains the given text.

**ProxyServer** has more methods for working with the captured traffic: **getCapturedEntries()** returns all HAR entries, **clearHistory()** starts a new capture, **getRequestByUrl** and **getResponseByUrl** deserialize the JSON body of a matching request or response to your model class, and **waitForRequest** and **waitForResponse** wait until a matching request or response is captured.

Configuration
-------------
```json
"webSettings": {
    "executionType": "regular",
    "shouldCaptureHttpTraffic": "true"
}
```
To turn the capturing on, open the **testFrameworkSettings.\<env\>.json** file and set **shouldCaptureHttpTraffic** to **true** in the **webSettings** section. The setting applies to all tests. The proxy is used only when the browser runs locally (**executionType** set to **regular**), not in a grid or a cloud provider.

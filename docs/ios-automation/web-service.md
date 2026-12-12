---
layout: default
title:  "WebService"
excerpt: "Learn how to use BELLATRIX iOS WebService."
date:   2018-11-22 06:50:17 +0200
parent: ios-automation
permalink: /ios-automation/web-service/
anchors:
  example: Example
  explanations: Explanations
---
Example
-------
```java
@ExecutionApp(isMobileWebTest = true)
public class WebServiceTests extends IOSTest {
    @Test
    public void htmlSourceContainsShop_When_OpenWebPage() {
        app().web().navigate().to("http://demos.bellatrix.solutions/");
        Assert.assertTrue(app().web().browser().getPageSource().contains("Shop"));
    }
}
```

Explanations
------------
BELLATRIX gives you an interface for easier work with web apps. Using it, you can access most of the features
of BELLATRIX web APIs.
```java
@ExecutionApp(isMobileWebTest = true)
public class WebServiceTests extends IOSTest
```
To test web apps, you can start the mobile browser by setting the **isMobileWebTest** property of the **ExecutionApp** annotation to *true*. BELLATRIX starts the browser set in **defaultBrowser** in the **iOSSettings** section of **testFrameworkSettings.\<env\>.json**.
```java
app().web().navigate().to("http://demos.bellatrix.solutions/");
```
Opens the browser and navigates to the mentioned page.
```java
Assert.assertTrue(app().web().browser().getPageSource().contains("Shop"));
```
Through the **web** method you can access almost all BELLATRIX Web APIs.

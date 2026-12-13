---
layout: default
title:  "Angular Support"
excerpt: "Learn more about the BELLATRIX Angular support."
date:   2018-06-22 06:50:17 +0200
parent: web-automation
permalink: /web-automation/angular/
anchors:
  example: Example
  explanations: Explanations
  configuration: Configuration
---
Example
-------
```java
public class AngularTests extends WebTest {
    @Test
    public void gettingStartedPageOpened_When_GettingStartedLinkClicked() {
        app().navigate().to("https://material.angular.io/");
        app().browser().waitForAngular();

        var gettingStartedLink = app().create().byXPath(Anchor.class, "//a[@routerlink='/guide/getting-started']");
        gettingStartedLink.click();

        Assert.assertEquals(app().browser().getUrl(), "https://material.angular.io/guide/getting-started");
    }
}
```

Explanations
------------
```java
app().browser().waitForAngular();
```
The **waitForAngular** method of the browser service waits until the Angular application on the page reports that it has no pending work (Angular testabilities are stable, or for AngularJS, no pending **$http** requests). The maximum wait time is the **waitForAngularTimeout** value from the **timeoutSettings** section. Call it explicitly after a navigation or an action that starts Angular work, when the automatic wait described below is turned off.

BELLATRIX Java has no Angular specific locators (ng-model, ng-binding, ng-repeat). Locate the components of an Angular application with the regular **app().create()** methods, for example by XPath, CSS, ID or attribute.

Configuration
-------------
If you open the **testFrameworkSettings.\<env\>.json** file, you will find the property **waitForAngular** in the **webSettings** section. If it is set to **true**, BELLATRIX automatically waits for Angular every time a component is found, before the action on it.
```json
"webSettings": {
    "waitForAngular": "true",
    "timeoutSettings": {
        "waitForAngularTimeout": "30"
    }
}
```

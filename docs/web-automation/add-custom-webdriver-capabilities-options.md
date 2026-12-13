---
layout: default
title:  "Add Custom WebDriver Capabilities and Options"
excerpt: "Learn how to add custom WebDriver capabilities and/or options."
date:   2018-02-20 06:50:17 +0200
parent: web-automation
permalink: /web-automation/add-custom-webdriver-capabilities-options/
anchors:
  example: Example
  explanations: Explanations
---
Requires BELLATRIX Java 4.7.0.0 or later.

Example
-------
```java
@ExecutionBrowser(browser = Browser.CHROME, lifecycle = Lifecycle.RESTART_EVERY_TIME)
public class CustomWebDriverOptionsTests extends WebTest {
    @Override
    protected void configure() {
        super.configure();
        app().addDriverOptions("pageLoadStrategy", "eager");
    }

    @Test
    public void promotionsPageOpened_When_PromotionsButtonClicked() {
        app().navigate().to("http://demos.bellatrix.solutions/");

        var promotionsLink = app().create().byLinkText(Anchor.class, "Promotions");

        promotionsLink.click();
    }
}
```

Explanations
------------
```java
@Override
protected void configure() {
    super.configure();
    app().addDriverOptions("pageLoadStrategy", "eager");
}
```
BELLATRIX hides the complexity of initialisation of WebDriver and all related services. In some cases, you need to customise the set up of a browser with additional WebDriver options or capabilities. **app().addDriverOptions** takes the name and the value of a capability, both as text. Call it in the **configure** method of your test class, after **super.configure()**: BELLATRIX runs **configure** before it starts the browser for the class, so the browser is started with your options. The example sets the W3C **pageLoadStrategy** capability to **eager**, so navigation returns as soon as the HTML document is loaded and parsed.

BELLATRIX adds your options after its own defaults, so they override them. They are applied in every execution type set in **executionType** of **webSettings**: **regular** (the local browser of the example), **grid**, **selenoid** and **healenium**, and the cloud grids such as BrowserStack.

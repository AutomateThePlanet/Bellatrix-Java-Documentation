---
layout: default
title:  "Execute Tests in BrowserStack"
excerpt: "Learn to use BELLATRIX to execute web tests in BrowserStack."
date:   2018-06-23 06:50:17 +0200
parent: web-automation
permalink: /web-automation/execute-tests-browserstack/
anchors:
  example: Example
  explanations: Explanations
  configuration: Configuration
---
Example
-------
```java
@ExecutionBrowser(browser = Browser.CHROME, lifecycle = Lifecycle.REUSE_IF_STARTED)
public class BrowserStackTests extends WebTest {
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
The test code is the same as for a local run. Whether the browser starts locally, in a Selenium Grid or in BrowserStack is decided only by the configuration described below. The **ExecutionBrowser** annotation sets the browser type, the lifecycle and, optionally, the window **width** and **height**, just like in every other test class. BELLATRIX sets the BrowserStack session name to the full name of the test (class and method).

Configuration
-------------
In the **testFrameworkSettings.\<env\>.json** file, set the **executionType** in the **webSettings** section to **browserstack**.
```json
"webSettings": {
    "executionType": "browserstack"
}
```
Then add an entry to the **gridSettings** array whose **providerName** matches the execution type.
```json
"gridSettings": [
    {
        "providerName": "browserstack",
        "url": "https://{env_browserstack_user}:{env_browserstack_key}@hub.browserstack.com/wd/hub",
        "optionsName": "bstack:options",
        "arguments": [
            {
                "os": "Windows",
                "osVersion": "11",
                "browserVersion": "latest",
                "resolution": "1280x800",
                "projectName": "bellatrix",
                "buildName": "bellatrix-web",
                "debug": "true"
            }
        ]
    }
]
```
- **url** is the BrowserStack hub. A **{env_\<name\>}** placeholder in the URL is replaced with the value of the environment variable **\<name\>** (written in lower case), so your user name and access key stay out of the file.
- **optionsName** is the name of the capability that holds the BrowserStack options, **bstack:options**.
- Every key in **arguments** is added to **bstack:options**. A value that starts with **{env_** is read from an environment variable as well.
- For every argument whose name contains **build**, as **buildName** above, BELLATRIX uses the build name from the **buildName** system property (for example **-DbuildName=nightly**) or, when it is not set, the **buildName** property in **src/main/resources/application.properties**. If that value is **{randomNumber}**, BELLATRIX generates a unique build name. When neither is set, BELLATRIX sends the value from the arguments as it is, here **bellatrix-web**.

The **buildName** argument is optional. Without it, BELLATRIX sends no build name to BrowserStack. To get a unique build name for every run, add it to the arguments and set the property in **application.properties**:
```properties
buildName={randomNumber}
```

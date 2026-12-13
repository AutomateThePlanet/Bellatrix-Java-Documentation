---
layout: default
title:  "Execute Tests in Docker Containers using Selenoid"
excerpt: "Learn to use BELLATRIX to execute tests in Docker Containers using Selenoid."
date:   2019-12-18 06:50:17 +0200
parent: web-automation
permalink: /web-automation/execute-tests-selenoid/
anchors:
  introduction: Introduction
  example: Example
  explanations: Explanations
  configuration: Configuration
---
Introduction
-------
 Selenoid is a robust implementation of the Selenium hub using Docker containers to launch browsers. No need to manually install browsers or dive into WebDriver documentation. Any browser session can be saved to the H.264 video. An API to list, download, and delete saved log files. Suitable for personal usage and in big clusters.
- Consumes 10 times less memory than Java-based Selenium server under the same load
- Small 6 Mb binary with no external dependencies (no need to install Java)
- Browser consumption API working out of the box
- Ability to send browser logs to centralized log storage
- Fully isolated and reproducible environment

[Detailed documentation](https://aerokube.com/selenoid/latest/)
[GitHub](https://github.com/aerokube/selenoid)


## Setup ##
1. **[Install Docker](https://docs.docker.com/docker-for-windows/install/)**
2. Download **[Selenoid Configuration Manager](https://aerokube.com/cm/latest/)**
3. Run one command to start Selenoid
```bash
./cm selenoid start --vnc
```
4. Optionally run one more command to start Selenoid UI
```bash
./cm selenoid-ui start
```

If you enable the video recording, you can search and watch the videos in Selenoid UI on http://127.0.0.1:8080/#/videos
To check the current local Selenoid hub status navigate to http://127.0.0.1:4444/status

![BELLATRIX UI Installer](../images/selenoid-ui-videos.png)

Example
-------
```java
@ExecutionBrowser(browser = Browser.CHROME, lifecycle = Lifecycle.RESTART_EVERY_TIME)
public class SelenoidTests extends WebTest {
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
The test code is the same as for a local run: whether the browser starts locally or in Selenoid is decided only by the configuration described below. The **ExecutionBrowser** annotation on the class sets the browser type and the lifecycle (and optionally the window **width** and **height**) for all tests in the class. As with local runs, you can also place **ExecutionBrowser** on a test method to override the class settings for that test.

Configuration
-------------
In the **testFrameworkSettings.\<env\>.json** file, set the **executionType** in the **webSettings** section to **selenoid**.
```json
"webSettings": {
    "executionType": "selenoid"
}
```
Then add an entry to the **gridSettings** array whose **providerName** is **selenoid**. Set **url** to your Selenoid hub. Every key in **arguments** is added as a capability of the new browser session, so you can turn on the Selenoid features you need, such as VNC, video recording and logs.
```json
"gridSettings": [
    {
        "providerName": "selenoid",
        "url": "http://127.0.0.1:4444/wd/hub",
        "arguments": [
            {
                "screenResolution": "1280x800",
                "enableVNC": "true",
                "enableVideo": "true",
                "enableLog": "true",
                "name": "bellatrix_run"
            }
        ]
    }
]
```

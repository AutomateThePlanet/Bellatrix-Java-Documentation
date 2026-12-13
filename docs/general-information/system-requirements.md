---
layout: default
title:  "System Requirements"
excerpt: "What do you need to install and run all BELLATRIX libraries and tools?"
date:   2022-08-12 06:50:17 +0200
parent: general-information
permalink: /general-information/system-requirements/
anchors:
  overview: Overview
  supported-code-editors: Supported Code Editors
  sdks-and-frameworks-prerequisites: SDKs and Frameworks Prerequisites
---
Overview
--------
Both TestNG and JUnit are supported.

Supported Code Editors
----------------------
The recommended code editor for writing BELLATRIX tests is IntelliJ

### Other Supported Editors: ###
- Visual Studio Code
- NetBeans
- Eclipse

SDKs and Frameworks Prerequisites
-------------------------------- 
We recommend to install the latest stable version of JDK.

For BELLATRIX desktop modules you need [**Appium**](http://appium.io/) 3 with the Windows driver (tested with Appium 3.2.2). Install the driver once:
```bash
appium driver install windows
```
Make sure Appium is started before running any BELLATRIX desktop tests. BELLATRIX connects to the address in **serviceUrl** in the **desktopSettings** section of **testFrameworkSettings.\<env\>.json**. The sample settings in the BELLATRIX-Java repository use **http://127.0.0.1:4722**, so start Appium on that port (**appium --port 4722**) or change **serviceUrl** to the address of your Appium server. The standalone WinAppDriver 1.x does not work with BELLATRIX Java, because BELLATRIX sends the application in the **appium:app** capability.

For BELLATRIX mobile modules you need to download and install [**Appium**](http://appium.io/). You need to make sure it is started before running any BELLATRIX mobile tests.
---
layout: default
title:  "General Information"
excerpt: "Learn how to install and activate BELLATRIX. Read the system requirements."
date:   2022-08-12 06:50:17 +0200
parent: general-information
permalink: /general-information/
anchors:
  overview: Overview
  simple-installation: Simple Installation
  running-tests-through-cli: Running Tests through CLI
  supported-code-editors: Supported Code Editors
  sdks-and-frameworks-prerequisites: SDKs and Frameworks Prerequisites
---
Overview
--------
Customize and extend our cross-platform Java framework to perfectly fit your needs. Start on top of hundreds of best practice features and integrations.

Contains the full source code of BELLATRIX Test Automation Framework and Templates for faster usage

BELLATRIX is not a single thing it contains multiple framework libraries, extensions and tools. The tool is built to be cross-platform, however the desktop module works only under Windows since it automates Windows applications through Appium and its Windows driver.

Simple Installation
------------------
1. Download the BELLATRIX projects as a zip file from the Code green button in the right corner.
2. Unzip it. Open BELLATRIX-Java in IntelliJ
3. Open one of the preconfigured modules. It works for both JUnit and TestNG without additional configuration.

4. Run the sample tests.
5. You can try to write a simple test yourself.
6. For an in-depth revision of all framework features you can check the [**official documentation**](http://docs.java.bellatrix.solutions/web-automation/)

Running Tests through CLI
--------------------------
 To execute your tests via command line in Continues Integration (CI), you can use the native Maven test runner.
1. Navigate to the folder of your test project.
2. Open the CMD there.
3. Execute the following command:

```bash
mvn clean test
```
For applying filters and other more advanced configuration check the official documentation [**official documentation**](https://junit.org/junit5/docs/current/user-guide/#running-tests-console-launcher)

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

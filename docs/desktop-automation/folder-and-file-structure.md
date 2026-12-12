---
layout: default
title:  "Folder and File Structure"
excerpt: "Learn what each BELLATRIX project templates includes."
date:   2018-02-20 06:50:17 +0200
parent: desktop-automation
permalink: /desktop-automation/folder-and-file-structure/
anchors:
  maven-dependencies: Maven Dependencies
  editorconfig: EditorConfig
  test-framework-settings: Test Framework Settings
  base-test-class: Base Test Class
---
Overview
--------
Find detailed information about what each empty project contains or should contain if you wish to create it manually.

Maven Dependencies
------------------
```xml
<dependency>
    <groupId>solutions.bellatrix</groupId>
    <artifactId>bellatrix.desktop</artifactId>
    <version>1.0</version>
    <scope>test</scope>
</dependency>
```
The only dependency that you need in your **pom.xml** is the **bellatrix.desktop** module. It depends on **bellatrix.core**, which brings JUnit 5 and TestNG, so you can write your tests with either of them without adding more dependencies. BELLATRIX-Java is not on Maven Central yet, so install the modules from source with Maven (**mvn install**) before you reference them.

EditorConfig
------------
**EditorConfig** helps developers define and maintain consistent coding styles between different editors and IDEs. The **EditorConfig** project consists of a file format for defining coding styles and a collection of text editor plugins that enable editors to read the file format and adhere to defined styles. **EditorConfig** files are easily readable, and they work nicely with version control systems. The BELLATRIX-Java repository has an **.editorconfig** file in its root folder with IntelliJ IDEA formatting rules for **.java** and **.xml** files. You can always change them to follow your company's global coding standards.

**.editorconfig** You can read more about it [here](https://www.automatetheplanet.com/coding-styles-editorconfig/).

Test Framework Settings
-----------------------
In the resources folder (**src/main/resources**), there is **application.properties** file where you set the environment variable, for example **environment=dev**. It is used to determine which **testFrameworkSettings** file to use. They are located in the same folder and are named like **testFrameworkSettings.\<env\>.json**, replacing **\<env\>** with the value of the environment variable. The sample project comes with **testFrameworkSettings.dev.json** and **testFrameworkSettings.qa.json**.

There is a separate more detailed section in the guide describing how to use the configuration files.

Base Test Class
---------------
Your test classes extend the **DesktopTest** base class: **solutions.bellatrix.desktop.infrastructure.junit.DesktopTest** for JUnit 5 or **solutions.bellatrix.desktop.infrastructure.testng.DesktopTest** for TestNG. In its **configure()** method it registers the BELLATRIX plugins, such as **AppLifecyclePlugin**, **DesktopScreenshotPlugin**, **DesktopVideoPlugin**, and the BDD logging. You can override **beforeAll()** to run code once per test class and **beforeEach()** to run code before each test.

**Note**: *There are separate sections describing in more details the **DesktopTest** base class and the **App** class.*

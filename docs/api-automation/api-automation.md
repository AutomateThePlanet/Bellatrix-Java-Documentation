---
layout: default
title:  "API Automation"
excerpt: "Learn how to use BELLATRIX API test framework."
date:   2018-06-22 06:50:17 +0200
parent: api-automation
permalink: /api-automation/

---
Overview
--------
BELLATRIX Java API test classes extend the **ApiTest** base class and send their requests with REST Assured. The base URI and base path are read from the **apiSettings** section of **testFrameworkSettings.\<env\>.json**. [**Learn more**](create-simple-get-request/).

### Request Types ###
GET, PUT, POST and DELETE requests, with test data from **app().getFaker()**. [**Learn more**](all-request-types/).

### Logging ###
Write your own messages to the BELLATRIX log. [**Learn more**](logging/).

### API Extensibility ###
- [**Test workflow hooks**](extensibility-test-workflow-hooks/)
- [**Custom test workflow plugins**](extensibility-custom-test-workflow-plugins/)

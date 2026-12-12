---
layout: default
title:  "Logging"
excerpt: "Learn how to use the BELLATRIX logging library."
date:   2018-11-23 06:50:17 +0200
parent: ios-automation
permalink: /ios-automation/logging/
anchors:
  example: Example
  explanations: Explanations
---
Example
-------
```java
@ExecutionApp(lifecycle = Lifecycle.RESTART_EVERY_TIME)
public class LoggingTests extends IOSTest {
    @Test
    public void buttonClicked_When_CallClickMethod() {
        Log.info("$$$ Before clicking the button $$$");
        var button = app().create().byName(Button.class, "ComputeSumButton");

        button.click();
    }
}
```

Explanations
------------
```java
Log.info("$$$ Before clicking the button $$$");
```
Sometimes is useful to add information to the generated test log. To do it you can use the BELLATRIX built-in logger through the static methods of the **Log** class (**Log.info** and **Log.error**). The messages are printed to the console output of the test run, so if you execute your tests in CI the logs are printed there as well.

Generated Log, as you can see the above custom message is added to the log.

```text
$$$ Before clicking the button $$$
clicking Button (name = ComputeSumButton)
```

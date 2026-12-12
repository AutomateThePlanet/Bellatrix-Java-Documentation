---
layout: default
title:  "Extensability- Extend Common Services"
excerpt: "Learn how to extend BELLATRIX common services."
date:   2018-11-23 06:50:17 +0200
parent: ios-automation
permalink: /ios-automation/extensibility-extend-common-services/
anchors:
  example: Example
  explanations: Explanations
---
Example
-------
```java
@ExecutionApp(lifecycle = Lifecycle.RESTART_EVERY_TIME)
public class ExtendExistingCommonServicesTests extends IOSTest {
    @Override
    public ExtendedApp app() {
        return new ExtendedApp();
    }

    @Test
    public void buttonClicked_When_CallClickMethod() {
        app().appService().loginToApp("bellatrix", "topSecret");

        var button = app().create().byName(Button.class, "ComputeSumButton");

        button.click();
    }
}
```

Explanations
------------
```java
public class ExtendedAppService extends AppService {
    public void loginToApp(String userName, String password) {
        var componentCreateService = new ComponentCreateService();
        var userNameField = componentCreateService.byId(TextField.class, "IntegerA");
        var passwordField = componentCreateService.byId(PasswordField.class, "IntegerB");
        var loginButton = componentCreateService.byId(Button.class, "ComputeSumButton");

        userNameField.setText(userName);
        passwordField.setPassword(password);
        loginButton.click();
    }
}
```
```java
public class ExtendedApp extends App {
    @Override
    public ExtendedAppService appService() {
        return new ExtendedAppService();
    }
}
```
One way to extend the BELLATRIX common services is to create a class that extends the service and adds the additional action.
1. Create a class that extends the service, in this case **AppService**.
2. Add a public method for the action.
3. Create a class that extends **App** and override the method that returns the service, so it returns the extended service.
4. Access the native driver via **getWrappedIOSDriver()** if the action needs it.

Later to use the method in your tests, override the **app** method of your test class so it returns the extended **App**.
```java
@Override
public ExtendedApp app() {
    return new ExtendedApp();
}
```
Then **appService()** returns an **ExtendedAppService** instance and you can call the additional method you created.
```java
app().appService().loginToApp("bellatrix", "topSecret");
```
Use newly added login method which is not part of the original implementation of the common service.

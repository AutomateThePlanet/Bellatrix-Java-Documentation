---
layout: default
title:  "Extensability- Extend Common Services"
excerpt: "Learn how to extend BELLATRIX common services."
date:   2018-06-23 06:50:17 +0200
parent: desktop-automation
permalink: /desktop-automation/extensibility-extend-common-services/
anchors:
  example: Example
  explanations: Explanations
---
Example
-------
```java
public class ExtendExistingCommonServicesTests extends DesktopTest {
    @Override
    public ExtendedApp app() {
        return new ExtendedApp();
    }

    @Test
    public void commonActionsWithDesktopControls_Wpf() {
        app().appService().loginToApp("bellatrix", "topSecret");

        var checkBox = app().create().byName(CheckBox.class, "BellaCheckBox");

        checkBox.check();

        Assert.assertTrue(checkBox.isChecked());

        var comboBox = app().create().byAutomationId(ComboBox.class, "select");

        comboBox.selectByText("Item2");

        Assert.assertEquals(comboBox.getText(), "Item2");

        var label = app().create().byAutomationId(Label.class, "ResultLabelId");

        Assert.assertTrue(label.isVisible());

        var radioButton = app().create().byName(RadioButton.class, "RadioButton");

        radioButton.click();

        Assert.assertTrue(radioButton.isChecked());
    }
}
```

Explanations
------------
```java
public class ExtendedAppService extends AppService {
    public void loginToApp(String userName, String password) {
        var componentCreateService = new ComponentCreateService();
        var userNameField = componentCreateService.byAutomationId(TextField.class, "textBox");
        var passwordField = componentCreateService.byAutomationId(PasswordField.class, "passwordBox");
        var loginButton = componentCreateService.byName(Button.class, "E Button");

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
One way to extend the BELLATRIX common services is to create a child class of the service with the additional action.
1. Create a class that extends the service, in this case **AppService**.
2. Add a public method for the action.
3. Use **ComponentCreateService** to create the components the action needs.
4. If you need the native driver, access it via the inherited **getWrappedDriver()** method.

Then create a class that extends **App** and overrides the **appService** method, so it returns the extended service.

Later to use the method in your tests, override the **app** method of your test class to return the extended **App**.
```java
@Override
public ExtendedApp app() {
    return new ExtendedApp();
}
```
Now **app().appService()** returns an **ExtendedAppService** instance, so the additional method is available.
```java
app().appService().loginToApp("bellatrix", "topSecret");
```
Use newly added login method which is not part of the original implementation of the common service.

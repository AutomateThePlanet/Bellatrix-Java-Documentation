---
layout: default
title:  "Page Objects"
excerpt: "Learn how to use the BELLATRIX page objects."
date:   2018-06-22 06:50:17 +0200
parent: desktop-automation
permalink: /desktop-automation/page-objects/
anchors:
  introduction: Introduction
  non-page-object-test-example: Non-page-object Test Example
  how-to-create-bellatrix-page-object: How to Create BELLATRIX Page Object
  page-object-example: Page Object Example
  page-object-example-explanations: Page Object Example Explanations
  page-object-test-example: Page Object Test Example
  page-object-test-example-explanations: Page Object Test Example Explanations
---

Introduction
------------
As you most probably noticed this is like the 4th time we use almost the same elements and logic inside our tests. Similar test writing approach leads to unreadable and hard to maintain tests. Because of that people use the so-called Page Object design pattern to reuse their elements and pages' logic. BELLATRIX comes with powerful built-in page objects which are much more readable and maintainable than regular vanilla WebDriver ones.

Non-page-object Test Example
----------------------------
```java
@Test
public void actionsWithoutPageObjects_Wpf() {
    var permanentTransfer = app().create().byName(CheckBox.class, "BellaCheckBox");

    permanentTransfer.check();

    Assert.assertTrue(permanentTransfer.isChecked());

    var items = app().create().byAutomationId(ComboBox.class, "select");

    items.selectByText("Item2");

    Assert.assertEquals(items.getText(), "Item2");

    var returnItemAfter = app().create().byName(Button.class, "DisappearAfterButton");

    returnItemAfter.toNotExist().waitToBe();

    var password = app().create().byAutomationId(PasswordField.class, "passwordBox");

    password.setPassword("topsecret");

    var userName = app().create().byAutomationId(TextField.class, "textBox");

    userName.setText("bellatrix");

    Assert.assertEquals(userName.getText(), "bellatrix");

    var keepMeLogged = app().create().byName(RadioButton.class, "RadioButton");

    keepMeLogged.click();

    Assert.assertTrue(keepMeLogged.isChecked());

    var byName = app().create().byName(Button.class, "E Button");

    byName.click();

    var label = app().create().byAutomationId(Label.class, "ResultLabelId");

    Assert.assertTrue(label.isVisible());
}
```

How to Create BELLATRIX Page Object
-----------------------------------
On most pages, you need to define elements. Placing them in a single place makes the changing of the locators easy. It is a matter of choice whether to have action methods or not. If you use the same combination of same actions against a group of elements then it may be a good idea to wrap them in a page object action method. In our example, we can wrap the transfer of an item in such a method. In the assertions file, we may place some predefined **validate** methods. For example, if you always check the same email or title of a page, there is no need to hardcode the string in each test. Later if the title is changed, you can do it in a single place. The same is true about most of the things you can assert in your tests.

Page Object Example
-------------------
### Page Methods File ###
```java
public class MainDesktopPage extends DesktopPage<Map, Asserts> {
    public void transferItem(String itemToBeTransferred, String userName, String password) {
        map().permanentTransfer().check();
        map().items().selectByText(itemToBeTransferred);
        map().returnItemAfter().toNotExist().waitToBe();
        map().userName().setText(userName);
        map().password().setPassword(password);
        map().keepMeLogged().click();
        map().transfer().click();
    }
}
```
### Page Element Map File ###
```java
public class Map extends PageMap {
    public Button transfer() {
        return create().byName(Button.class, "E Button");
    }

    public CheckBox permanentTransfer() {
        return create().byName(CheckBox.class, "BellaCheckBox");
    }

    public ComboBox items() {
        return create().byAutomationId(ComboBox.class, "select");
    }

    public Button returnItemAfter() {
        return create().byName(Button.class, "DisappearAfterButton");
    }

    public Label results() {
        return create().byAutomationId(Label.class, "ResultLabelId");
    }

    public PasswordField password() {
        return create().byAutomationId(PasswordField.class, "passwordBox");
    }

    public TextField userName() {
        return create().byAutomationId(TextField.class, "textBox");
    }

    public RadioButton keepMeLogged() {
        return create().byName(RadioButton.class, "RadioButton");
    }
}
```
### Page Asserts File ###
```java
public class Asserts extends PageAsserts<Map> {
    public void permanentTransferIsChecked() {
        map().permanentTransfer().validateIsChecked();
    }

    public void rightItemSelected(String itemName) {
        map().items().validateTextIs(itemName);
    }

    public void rightUserNameSet(String userName) {
        map().userName().validateTextIs(userName);
    }

    public void keepMeLoggedChecked() {
        map().keepMeLogged().validateIsChecked();
    }
}
```

Page Object Example Explanations
--------------------------------
```java
public class MainDesktopPage extends DesktopPage<Map, Asserts>
```
All BELLATRIX page objects are implemented as a package with three different classes which means that you have separate files for different parts of it- actions, elements and assertions. This makes the maintainability and readability of these classes much better. Also, you can easier locate what you need. You can always create BELLATRIX desktop page objects yourself by extending the **DesktopPage** class and passing your map class (which extends **PageMap**) and your asserts class (which extends **PageAsserts**) as type parameters.
```java
public void transferItem(String itemToBeTransferred, String userName, String password) {
    map().permanentTransfer().check();
    map().items().selectByText(itemToBeTransferred);
    map().returnItemAfter().toNotExist().waitToBe();
    map().userName().setText(userName);
    map().password().setPassword(password);
    map().keepMeLogged().click();
    map().transfer().click();
}
```
Elements are accessed through the **map()** method. These elements are always used together when an item is transferred. There are many test cases where you need to transfer different items and so on. This way you reuse the code instead of copy-paste it. If there is a change in the way how the item is transferred, change the workflow only here. Even single line of code is changed in your tests.
```java
public CheckBox permanentTransfer() {
    return create().byName(CheckBox.class, "BellaCheckBox");
}
```
All elements are placed inside the **Map** class so that the declarations of your elements to be in a single place. It is convenient since if there is a change in some of the locators or elements types you can apply the fix only here. All elements are implemented as methods. The **create()** method of **PageMap** returns the same component create service as **app().create()** in your tests.
```java
public void permanentTransferIsChecked() {
    map().permanentTransfer().validateIsChecked();
}
```
In the **Asserts** class, we place the reusable validations. Inside it you access the elements through the **map()** method as well. Since the method is called from the page it makes your tests a little bit more readable. If there is a change what needs to be checked --> for example, not this checkbox but different element you can change it in a single place.

Page Object Test Example
------------------------
```java
@Test
public void actionsWithPageObjects_Wpf() {
    var mainPage = new MainDesktopPage();

    mainPage.transferItem("Item2", "bellatrix", "topsecret");

    mainPage.asserts().keepMeLoggedChecked();
    mainPage.asserts().permanentTransferIsChecked();
    mainPage.asserts().rightItemSelected("Item2");
    mainPage.asserts().rightUserNameSet("bellatrix");
}
```

Page Object Test Example Explanations
-------------------------------------
```java
var mainPage = new MainDesktopPage();
```
Desktop page objects do not need navigation, so you create an instance of the page directly.
```java
mainPage.transferItem("Item2", "bellatrix", "topsecret");
```
After you have the instance, you can directly start using the action methods of the page. As you can see the test became much shorter and more readable. The additional code pays off in future when changes are made to the page, or you need to reuse some of the methods. The validations are accessed through the **asserts()** method of the page, for example **mainPage.asserts().keepMeLoggedChecked()**.

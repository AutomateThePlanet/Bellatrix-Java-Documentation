---
layout: default
title:  "Page Objects"
excerpt: "Learn how to use the BELLATRIX page objects."
date:   2018-11-22 06:50:17 +0200
parent: ios-automation
permalink: /ios-automation/page-objects/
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
public void actionsWithoutPageObjects() {
    var numberOne = app().create().byId(TextField.class, "IntegerA");
    var numberTwo = app().create().byId(TextField.class, "IntegerB");
    var compute = app().create().byName(Button.class, "ComputeSumButton");
    var answer = app().create().byName(Label.class, "Answer");

    numberOne.setText("5");
    numberTwo.setText("6");
    compute.click();

    Assert.assertEquals(answer.getText(), "11");
}
```

How to Create BELLATRIX Page Object
-----------------------------------
On most pages, you need to define elements. Placing them in a single place makes the changing of the locators easy. It is a matter of choice whether to have action methods or not. If you use the same combination of same actions against a group of elements then it may be a good idea to wrap them in a page object action method. In our example, we can wrap the calculation of a sum in such a method.
In the assertions file, we may place some predefined **validate** methods. For example, if you always check the same email or title of a screen, there is no need to hard-code the string in each test. Later if the title is changed, you can do it in a single place. The same is true about most of the things you can assert in your tests.

Page Object Example
-------------------
### Methods File ###
```java
public class CalculatorPage extends IOSPage<Map, Asserts> {
    public void sum(int firstNumber, int secondNumber) {
        map().numberOne().setText(String.valueOf(firstNumber));
        map().numberTwo().setText(String.valueOf(secondNumber));
        map().compute().click();
    }
}
```
### Elements File ###
```java
public class Map extends PageMap {
    public Button compute() {
        return create().byName(Button.class, "ComputeSumButton");
    }

    public TextField numberOne() {
        return create().byId(TextField.class, "IntegerA");
    }

    public TextField numberTwo() {
        return create().byId(TextField.class, "IntegerB");
    }

    public Label answer() {
        return create().byName(Label.class, "Answer");
    }
}
```
### Assertions File ###
```java
public class Asserts extends PageAsserts<Map> {
    public void answerIs(int answer) {
        map().answer().validateTextIs(String.valueOf(answer));
    }
}
```

Page Object Example Explanations
--------------------------------
```java
public class CalculatorPage extends IOSPage<Map, Asserts>
```
All BELLATRIX page objects are implemented as a package with three different classes which means that you have separate files for different parts of it- actions (**CalculatorPage**), elements (**Map**) and assertions (**Asserts**). This makes the maintainability and readability of these classes much better. Also, you can easier locate what you need. You can always create BELLATRIX page objects yourself by extending the **IOSPage** class, the **PageMap** class for the elements and the **PageAsserts** class for the assertions.
```java
public void sum(int firstNumber, int secondNumber) {
    map().numberOne().setText(String.valueOf(firstNumber));
    map().numberTwo().setText(String.valueOf(secondNumber));
    map().compute().click();
}
```
These elements are always used together when a sum is calculated. There are many test cases where you need to calculate different sums and so on. This way you reuse the code instead of copy-paste it. If there is a change in the way how the sum is calculated, change the workflow only here. Even single line of code is changed in your tests. The **map()** method gives you access to the elements of the page.
```java
public Button compute() {
    return create().byName(Button.class, "ComputeSumButton");
}
```
All elements are placed inside the **Map** class so that the declarations of your elements to be in a single place. It is convenient since if there is a change in some of the locators or elements types you can apply the fix only here. All elements are implemented as methods. The **create()** method of **PageMap** returns the same component create service that you use in tests through **app().create()**.
```java
public void answerIs(int answer) {
    map().answer().validateTextIs(String.valueOf(answer));
}
```
With this assertion method you reuse the conversion of the expected value and the **validate** method. Also, since the method is called from the page it makes your tests a little bit more readable. If there is a change what needs to be checked --> for example, not label but different element you can change it in a single place.

Page Object Test Example
------------------------
```java
@Test
public void actionsWithPageObjects() {
    var calculatorPage = new CalculatorPage();

    calculatorPage.sum(20, 30);

    calculatorPage.asserts().answerIs(50);
}
```

Page Object Test Example Explanations
-------------------------------------
```java
var calculatorPage = new CalculatorPage();
```
Create an instance of the page object.
```java
calculatorPage.sum(20, 30);
```
After you have the instance, you can directly start using the action methods of the page. As you can see the test became much shorter and more readable. The additional code pays off in future when changes are made to the page, or you need to reuse some of the methods.
```java
calculatorPage.asserts().answerIs(50);
```
Through the **asserts()** method you access the assertion methods of the page.

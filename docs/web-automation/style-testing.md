---
layout: default
title:  "Style Testing"
excerpt: "Learn how to use the BELLATRIX style testing library."
date:   2019-12-19 06:50:17 +0200
parent: web-automation
permalink: /web-automation/style-testing/
anchors:
  example: Example
  explanations: Explanations
  advanced-usages: Advanced Usages
---
Example
-------
```java
@ExecutionBrowser(browser = Browser.CHROME, lifecycle = Lifecycle.RESTART_EVERY_TIME, width = 1280, height = 1024)
public class StyleTestingTests extends WebTest {
    @Test
    public void testStyles() {
        app().navigate().to("http://demos.bellatrix.solutions/");

        Select sortDropDown = app().create().byNameEnding(Select.class, "orderby");
        Anchor protonRocketAnchor = app().create().byAttributeContaining(Anchor.class, "href", "/proton-rocket/");

        sortDropDown.validateStyle(CssStyle.FONT_SIZE, "14px");
        sortDropDown.validateStyle(CssStyle.FONT_WEIGHT, "400");

        protonRocketAnchor.validateStyle(CssStyle.COLOR, "rgba(150, 88, 138, 1)");
        protonRocketAnchor.validateStyle(CssStyle.BACKGROUND_COLOR, "rgba(0, 0, 0, 0)");
        protonRocketAnchor.validateStyle(CssStyle.BORDER_COLOR, "rgb(150, 88, 138)");

        protonRocketAnchor.validateStyle(CssStyle.TEXT_ALIGN, "center");
        protonRocketAnchor.validateStyle(CssStyle.VERTICAL_ALIGN, "baseline");

        Assert.assertEquals(protonRocketAnchor.getStyle(CssStyle.TEXT_ALIGN), "center");
    }
}
```

Explanations
-------
Style testing allows you to test the CSS styles of your website, such as background, border and text colors, font size, family and weight, alignment, margins, paddings and many others. The style methods are available on every BELLATRIX web component.
```java
sortDropDown.validateStyle(CssStyle.FONT_SIZE, "14px");
```
**validateStyle** checks the computed value of a CSS property of the component. The **CssStyle** enum (package **solutions.bellatrix.web.components.enums**) lists the supported properties, for example **FONT_SIZE**, **FONT_FAMILY**, **COLOR**, **BACKGROUND_COLOR**, **BORDER_COLOR**, **TEXT_ALIGN**, **MARGIN_TOP** or **PADDING_LEFT**. Like the other **validate** methods, it waits up to the **validationsTimeout** for the expected value, and on failure the message contains the property, the component and the URL of the page.
```java
protonRocketAnchor.validateStyle(CssStyle.BACKGROUND_COLOR, "rgba(0, 0, 0, 0)");
```
The value is compared as the browser returns it. Colors come back in the **rgb** or **rgba** format, not as hex codes or color names.
```java
Assert.assertEquals(protonRocketAnchor.getStyle(CssStyle.TEXT_ALIGN), "center");
```
**getStyle** returns the computed value of a property, if you want to use it in your own assertions. For a CSS property that is not in **CssStyle**, use **getCssValue** with the name of the property, for example **getCssValue("text-decoration-line")**.

Advanced Usages
------------
If you have a style guide that says how the elements of your app should look, you can create a base class with the style tests, for example for buttons, anchors or tables. Instead of copy-pasting these tests, you derive from the base class and point it to the page to be checked.
```java
@ExecutionBrowser(browser = Browser.CHROME, lifecycle = Lifecycle.RESTART_EVERY_TIME, width = 1280, height = 1024)
public abstract class AnchorsStyleTests extends WebTest {
    protected List<Anchor> getAnchors() {
        return app().create().allByTag(Anchor.class, "a");
    }

    @Test
    public void anchors_Displayed_WithFontSize14() {
        getAnchors().forEach(a -> a.validateStyle(CssStyle.FONT_SIZE, "14px"));
    }

    @Test
    public void anchors_Displayed_WithColor0971A1() {
        getAnchors().forEach(a -> a.validateStyle(CssStyle.COLOR, "rgba(9, 113, 161, 1)"));
    }

    @Test
    public void anchors_Displayed_WithNoBackgroundColor() {
        getAnchors().forEach(a -> a.validateStyle(CssStyle.BACKGROUND_COLOR, "rgba(0, 0, 0, 0)"));
    }

    @Test
    public void anchors_Displayed_WithFontWeight400() {
        getAnchors().forEach(a -> a.validateStyle(CssStyle.FONT_WEIGHT, "400"));
    }
}
```
The class is **abstract**, so TestNG does not run it on its own; its tests run in every class that extends it. The **getAnchors** method locates all anchors on the page, and a child class can override it when only some anchors should be checked.
```java
public class CartPageAnchorsStyleTests extends AnchorsStyleTests {
    @Override
    protected void beforeEach() throws Exception {
        app().navigate().to("http://demos.bellatrix.solutions/cart/");
    }

    @Override
    protected List<Anchor> getAnchors() {
        return List.of(
                app().create().byLinkText(Anchor.class, "Return to shop"),
                app().create().byLinkText(Anchor.class, "Blog"));
    }
}
```
The child class navigates to the page under test in **beforeEach**, the BELLATRIX hook that runs before each test, and overrides **getAnchors** with the anchors it wants to check. The inherited style tests run separately for each child class, so you reuse them instead of copy-pasting them.

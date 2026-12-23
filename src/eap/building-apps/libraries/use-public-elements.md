---
summary: Extend app capabilities by adding shared elements from other assets and libraries in OutSystems Developer Cloud (ODC).
tags:
  - Libraries
  - Logic
  - Modular Programming
locale: en-us
guid: abe6d7fc-04ae-45ed-8630-cf3e7e9b86ef
app_type: mobile apps, reactive web apps
platform-version: odc
figma:
audience:
  - Developer
outsystems-tools:
  - odc studio
coverage-type:
  - understand
  - apply
topic:
  - add-public-elements
  - odc-library-overview-odc
isautopublish: true
---

# Use shared elements

You can use shareable elements to extend the capabilities of your app. Shareable elements are elements that [other assets in your organization mark as shareable](../../app-architecture/reuse-elements.md#public-elements) or elements packaged into libraries that come bundled with OutSystems Developer Cloud (ODC).

For example, you can use elements in the HTTP library to extend your app to handle HTTP requests and responses. The HTTP library comes bundled with ODC.

A sharing rule decides which assets can use the shareable elements of another asset. For more information, refer to [Control element reuse with sharing rules](../../manage-platform-app-lifecycle/sharing-rules/sharing-rules.md).

## Add shared elements

To use shareable elements, you must first add them to your app. Open the **Add shared elements** window from the top toolbar of ODC Studio or use the **Ctrl+Q** shortcut (**Cmd+D** on Mac). In **Add shared elements**, ODC Studio offers only the elements the asset is allowed to use. You can filter by name, description, and type of element. Select the element or elements you want to add and click **Add**.

If an element you expect isn't offered, refer to [Why an element is missing from the Add shared elements window](../../manage-platform-app-lifecycle/sharing-rules/troubleshoot-sharing-rules.md#missing-element).

### Add or open shared elements from the search bar

You can also use the search bar at the top of ODC Studio, or the **Ctrl+F** shortcut (**Cmd+F** on Mac). Type at least three characters and the results include the shared elements you can add, in their own section. Use **Add** to add the element to your app, or **Open** to open it in the app or library that provides it.

The first word matches part of the element name or description. Each word after that also matches the name of the app or library that provides the element. For example, `customer sales` finds an element named Customer in an app named Sales.

The name of the app or library can't be the first word. Searching for `sales customer` doesn't find that element.

The search bar shows up to seven elements. To view all the matches, use the **Add shared elements** window.

### Libraries

ODC elevates libraries to a top-level concept. Libraries exist at the same level as apps and have their own lifecycle.

You can build your own libraries, but there are many provided by OutSystems available out-of-the-box. For a list of the libraries that OutSystems provides, refer to the [OutSystems language and elements documentation](../../reference/intro.md#libraries).

You can build your own libraries in the OutSystem visual language or [using external logic](../external-logic/intro.md). To learn more about how libraries and their versioning work, refer to [Libraries](libraries.md#libraries-versioning).

When you add a shareable element from a provided library, it becomes available to use as an action in the **Server Actions** folder of the **Logic** tab. You can use an action in the logic flow of any server action or service action.

The shareable element can also be available as a function in the **User Functions** folder of the expression editor. You can use a function in the logic flow in any expression of any server action or service action. You can check if an action is available as a function in the [reference documentation](../../reference/intro.md#libraries). Elements consumed from external logic are never available as functions. To learn more about external logic, refer to [external logic](../external-logic/intro.md).

The functions available in the provided libraries complement the built-in functions found in the **Built-in Functions** folder of the expression editor.

## Related resources

For more information about reuse and libraries, refer to:

* [Reuse elements across apps](../../app-architecture/reuse-elements.md)

* [Sharing rules when you publish, clone, and install](../../manage-platform-app-lifecycle/sharing-rules/sharing-rules-and-publishing.md)

* [Libraries](libraries.md)


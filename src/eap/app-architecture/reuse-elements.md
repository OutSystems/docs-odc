---
summary: OutSystems Developer Cloud (ODC) shareable elements enable code reuse across apps through producer-consumer strong and weak dependencies.
tags:
  - Blocks
  - Entities
  - Events
  - Libraries
  - Modular Programming
  - Roles
  - Screens
locale: en-us
guid: 7e20ed99-3098-4d7c-b7fd-1a5794f8377d
app_type: mobile apps,reactive web apps
figma: https://www.figma.com/design/6G4tyYswfWPn5uJPDlBpvp/Building-apps?node-id=8796-388
platform-version: odc
audience:
  - Developer
  - Tech lead
outsystems-tools:
  - odc studio
coverage-type:
  - understand
  - apply
  - remember
topic:
  - dependency-strength
  - module-exposure-and-reuse
  - producer-consumer-apps
helpids: 30644
isautopublish: true
---

# Reuse elements across apps

You can reuse the shareable elements of an asset in other assets to accelerate development and enable consistency. Using a shareable element creates a **dependency** between the two assets involved: one as the **producer** and the other as the **consumer**.

A sharing rule decides which assets can use the shareable elements of another asset. For more information, refer to [Control element reuse with sharing rules](../manage-platform-app-lifecycle/sharing-rules/sharing-rules.md).

Dependencies are categorized into two types: **strong** and **weak**, based on the nature of the assets involved.

* **Strong dependencies**: Strong dependencies are created when elements are shared between assets that aren't deployed independently. These non-deployable assets include all types of libraries and connections. Examples of strong dependencies include:

    * Two libraries sharing elements

    * A library sharing elements with an app (web, mobile or agentic apps)

* **Weak dependencies:** Weak dependencies are created between assets that are deployed independently. For example, a weak dependency occurs when:

    * One app reuses an element from another app. This includes web and mobile apps interacting with agentic apps (in either direction).

    * A workflow reuses an element from an app

    * An app reuses elements from a connection

For more information about dependencies, refer to [Understand strong and weak dependencies.](../building-apps/reuse/intro.md)

## Shareable elements { #public-elements }

To make an element available for reuse, you set its **Shareable** property to **Yes**. The property declares that other assets can use the element. A sharing rule on the producer decides which assets can.

![Screenshot showing how to set the Public property to Yes for an element in OutSystems Developer Cloud.](images/set-public-odcs.png "Setting Public Property")

Some elements can't be shared. In those cases, the element's **Shareable** property is either not visible, or set to **No** and can't be changed.

The following table lists elements that can be shareable in at least one asset type.

| Element type | Can be shareable in web and mobile apps? | Can be shareable in libraries? | Can be shareable in agentic apps? |
| --------------- | ------------------------------- | ------------------------------------ | ------------------------------------ |
| Blocks | No | Yes | Not applicable |
| Client actions | No | Yes | Not applicable |
| Entities | Yes | Not applicable | Yes |
| Images | No | Yes | Not applicable |
| Events | Yes | Not applicable | Yes |
| Roles | Yes | Not applicable | Yes |
| Screens | Yes, only in web apps | Not applicable | Not applicable |
| Server actions | No | Yes | No |
| Service actions | Yes | Not applicable | Yes |
| Static entities | Yes | Yes | Yes |
| Structures | Yes, only if you use them as parameters in service actions. | Yes, only if you use them as parameters in shareable actions or shareable blocks. | Yes, only if you use them as parameters in service actions. |
| Themes | No | Yes | Not applicable |

In addition to the element types detailed in the table, other components can also become shareable for reuse:

* **Data Fabric connections**: When you define or select entities and actions within a Data Fabric connection, they automatically become shareable elements. This allows you to reuse them in other assets such as web and mobile apps.

* **AI models**: You can consume actions exposed by AI models as shareable elements, enabling their integration into various apps.

Workflows use shareable elements of other assets but don't offer any.

A service action is always shareable, and a server action inside an app is never shareable. To reuse a server action, right-click it and select **Expose as Service Action**. This action creates a service action that invokes the original server action and inherits its properties, effectively making its logic available for reuse.

## Consume shareable elements

To use a shareable element from a different asset, first add it to your current asset. This establishes the relationship of producer and consumer. Learn more about this relationship in [Understand strong and weak dependencies](../building-apps/reuse/intro.md).

Follow these steps to add shareable elements to your asset.

1. Open the **Add shared elements** window.

    ![Screenshot of the Add public elements window in OutSystems Developer Cloud.](images/add-public-elements-odcs.png "Add Public Elements Window")

1. Use the filter and search options to find the elements you want to consume, and select them.

1. Click **Add**.

    <div class="info" markdown="1">

    If you want to consume a shareable element from a library, make sure [the library has been released](../building-apps/libraries/libraries.md#release-library).

    </div>

    ![Screenshot showing the selection of public elements to add in OutSystems Developer Cloud.](images/choose-add-public-elements-odcs.png "Choosing Public Elements to Add")

The elements are now available to use in your asset.

![Screenshot showing a consumed public element ready to be used in OutSystems Developer Cloud.](images/element-consumed-ready-to-use-odcs.png "Element Ready to Use")

In **Add shared elements**, ODC Studio offers only the elements the asset is allowed to use. If an element you expect isn't offered, refer to [Why an element is missing from the Add shared elements window](../manage-platform-app-lifecycle/sharing-rules/troubleshoot-sharing-rules.md#missing-element).

## Validating consumers and producers in the ODC Portal

In the ODC Portal, the asset detail page lists producers and consumers. Knowing your asset's consumers helps you communicate changes, such as a bug fix in a service action, to the development team. Similarly, knowing the producers helps you understand which elements your asset depends on.

If apps in more than one portfolio consume a library, use the producers and consumers list to assess the impact of library changes.

The **Producers** tab displays the complete hierarchy of direct and indirect producers contributing to delivering your assets' functionality. When you select a producer,  the elements that the direct consumer of this producer is reusing are displayed. For each producer, the version (or revision) that is being used is also displayed. The **Sharing** tab of an asset warns about invalid sharing rules, which have no effect, and lets you delete them. For the steps, refer to [Delete an invalid rule](../manage-platform-app-lifecycle/sharing-rules/manage-sharing-rules.md#not-enforced-rules).

The platform determines the versions (or revisions) being used in an asset based on the type of dependency:

* **For weak dependencies**: The revision used is the one currently deployed in the same stage where the consumer app is running.

* **For strong dependencies**: The platform uses the revision that is directly referenced by the asset itself (direct dependencies). If not directly referenced, it uses the revision in use by the closest producer in the dependency tree.

## Related resources

For more information about dependency types, how to consume elements, and how sharing rules and portfolios affect sharing, refer to:

* [Control element reuse with sharing rules](../manage-platform-app-lifecycle/sharing-rules/sharing-rules.md)

* [Understand strong and weak dependencies](../building-apps/reuse/intro.md)

* [Use shared elements](../building-apps/libraries/use-public-elements.md)

* [Libraries](../building-apps/libraries/libraries.md)

* [Asset portfolios](../manage-platform-app-lifecycle/portfolios/portfolios-overview.md)

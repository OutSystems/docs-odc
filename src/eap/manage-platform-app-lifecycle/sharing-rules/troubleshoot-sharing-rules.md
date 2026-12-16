---
summary: Find why a publish, clone, or Forge install is blocked or an element is missing in ODC, and fix the sharing rule that causes it.
tags:
  - Authorization
  - Forge
  - Libraries
  - Modular Programming
  - Troubleshooting
locale: en-us
guid: 4f88ad10-e642-460d-9951-4c06c6aa7b58
app_type: mobile apps,reactive web apps
platform-version: odc
figma:
audience:
  - Developer
  - Platform administrator
  - Tech lead
outsystems-tools:
  - odc studio
  - odc portal
coverage-type:
  - apply
  - unblock
content-type:
  - troubleshooting
topic:
  - producer-consumer-apps
  - module-exposure-and-reuse
isautopublish: true
---

# Troubleshoot sharing rules

Use this article when you suspect that a sharing rule causes a failed publish, clone, app creation, or Forge install, or a missing element. The article starts from what you see and leads you to the fix.

A producer is an asset whose shareable elements another asset uses, and the asset that uses them is the consumer. Someone who holds the **Share elements** permission creates sharing rules in ODC Portal. In a few flows, ODC creates the rule for you, and only when you hold the permission.

For more information about how sharing rules work, refer to [Control element reuse with sharing rules](sharing-rules.md). For more information about where ODC Studio and publishing enforce them, refer to [Sharing rules when you publish, clone, and install](sharing-rules-and-publishing.md).

## Symptoms, causes, and fixes

The following table lists what you see, why it happens, and what to do about it. The examples use the Home Banking app and the Accounts library.

| What you see | Why it happens | What to do |
| --- | --- | --- |
| A publish is blocked and names one or more assets that aren't shared with yours, for example the Accounts library when you publish Home Banking. | A sharing rule on the producer doesn't allow your asset. This isn't a role problem. For more information, refer to [Enforcement in ODC Studio and at publish](sharing-rules-and-publishing.md#enforcement). | Follow [Find the producer](#find-the-producer). Someone who holds the **Share elements** permission over the producer must change the rule. If the named asset is in another portfolio and isn't a library, no rule helps. |
| ODC Studio shows errors about references that lack sharing in a clone that you haven't published yet, shows a message that the organization's governance doesn't allow it when you use **Try Library**, or can warn or fail when you create an app from a template. | The producers that the asset references, or that the template uses, aren't shared with the asset. A clone has no rules until its first publish. For more information, refer to [Clones and templates when producers aren't shared](sharing-rules-and-publishing.md#clones-templates). | For a clone, publish it: the first publish creates the rules that let it use the producers it references, when you hold the **Share elements** permission over them. Otherwise, ask someone who holds the **Share elements** permission over those producers to share them with the asset. For a template, refer to [A warning or failure when you create an app from a template](#template-creation-warning). |
| An element that you expect isn't listed in the **Add shared elements** window. | Possible causes: the element isn't shareable, the library isn't released, or no rule allows your asset. | Go through the checks in [Why an element is missing](#missing-element). |
| An app that used to publish is blocked after someone changed a rule, changed the organization base rule, or moved an asset into or out of a team. | The change took away your app's access to a producer it uses. A common cause is restricting the organization base rule before creating rules for built-in, template, and Forge assets. | Find the producer as in the first row, and then follow [Find the deciding rule](#deciding-rule). Changing the organization base rule back restores sharing only for assets that inherit it. An asset with a rule of its own keeps it. |
| A Forge install is blocked, names a library, and asks you to contact someone who can share. A Forge install or update is blocked after the organization base rule was restricted. | The install needs a rule for a library that isn't shared with the installed asset, and you don't hold the **Share elements** permission, so the rule can't be created. For more information, refer to [Forge installs](sharing-rules-and-publishing.md#forge-installs). | Ask someone who holds the **Share elements** permission to run the install. For a blocked update, find the producer as in the first row for the library that the asset uses. |
| A warning in the **Consumer** or **Producer** view of an asset says that some rules are invalid. | The asset types don't allow the sharing that the rule describes, for example a rule that makes a workflow the producer. The API doesn't check this, so a rule that someone created through the API can be invalid. An invalid rule has no effect. | Delete the rule. For the steps, refer to [Delete an invalid rule](manage-sharing-rules.md#not-enforced-rules). |

## Why an element is missing from the Add shared elements window {#missing-element}

ODC Studio lists only the elements that your asset can use. Check the following causes in order:

* **The element isn't shareable.** The **Shareable** property of the element is **No**, or the element type can't be shareable in that kind of asset. For the element types, refer to [Reuse elements across apps](../../app-architecture/reuse-elements.md). Ask the team that owns the producer.
* **The library isn't released.** Elements of a library are available only after the library is released. Ask the team that owns the library to release it.
* **The producer is in another portfolio.** Only libraries can be used across portfolios, and no rule changes this. For more information, refer to [Sharing across portfolios](sharing-rules.md#across-portfolios).
* **The element type doesn't fit your asset.** A rule never adds an element type that your asset can't use. For example, a mobile library offers its elements to mobile apps and not to web apps.
* **No rule allows your asset.** The rule that decides for the producer doesn't allow your asset. Ask someone who holds the **Share elements** permission over the producer to follow [Find the deciding rule](#deciding-rule).

To find who manages the sharing of the producer, follow [Find the producer](#find-the-producer).

## Find the producer {#find-the-producer}

Follow this procedure as a developer to find which producer blocks your asset and whom to contact.

1. Read the error that stops the publish. It names the producers and the root cause. The error can be one of the following:

    * `OS-APPS-40301`, Referenced asset not shared: "The new version cannot be created because these referenced assets are not shared with it: `{unsharedReferences}`."
    * `OS-APPS-40061`, Cross portfolio dependency not allowed: "The following assets cannot be referenced because they belong to a different portfolio: `{invalidReferences}`."

    The text in braces stands for the asset names that the message lists. The messages are the text of the service, and the wording that ODC Studio or ODC Portal shows can differ.

1. If the error is `OS-APPS-40061`, the producer is in another portfolio and isn't a library. Only libraries are used across portfolios, so no sharing rule fixes it. For more information, refer to [Sharing across portfolios](sharing-rules.md#across-portfolios). Resolving it means changing the dependency on that producer, which is a decision for the people who own your asset.

1. Open your asset in ODC Portal and select its **Producers** tab, which lists the direct and indirect producers of the revision. When ODC Studio warns that references lack sharing, the warning has a button that opens the producers of your asset.

1. Select each producer that the error names, and then select **Go to details**. The header of the producer shows the **Team** that owns it, or a dash when it has no team.

1. Contact someone who holds the **Share elements** permission over the producer. The owning team can tell you who manages the sharing of the producer. Give them the name of your asset, the name of the producer, and the error.

The person you contact follows [Find the deciding rule](#deciding-rule) and gives your asset access. After the change, publish again.

## A warning or failure when you create an app from a template {#template-creation-warning}

When you create an app from a template, ODC Studio can warn or fail because some references lack sharing. The app doesn't exist yet, so the message refers to the producers that the template uses, such as the built-in library that the default templates use. To fix it, ask someone who holds the **Share elements** permission over those producers to create the rule in ODC Portal, and then create the app again. For the steps, refer to [Manage sharing rules](manage-sharing-rules.md).

## Find the deciding rule {#deciding-rule}

Follow this procedure as an administrator to find the rule that decides whether a consumer can use a producer, and to give the consumer access without removing it from other consumers. For how ODC decides, refer to [How rules combine and resolve](sharing-rules.md#how-rules-combine).

You need the **Share elements** permission over the producer. For more information, refer to [Share elements permission](../../user-management/roles.md#share-elements).

1. Open the **Consumer** view of the producer in ODC Portal. For the ways to get there, refer to [Find the rule that applies to an asset](manage-sharing-rules.md#find-rule).

1. Find the level that decides. It's the first level with a rule of its own, starting with the producer and then its team, or its portfolio if the producer belongs to no team. If no level has a rule of its own, the organization base rule decides. The page shows where the rule of the producer comes from. For the order, refer to [Where an asset's rule comes from](sharing-rules.md#rule-order).

1. Check whether the consumer is selected on that level, or on a level before it that adds specific consumers. Consumers selected on one level add up, so one match is enough. For the result of each option, refer to [How rules combine and resolve](sharing-rules.md#how-rules-combine).

1. Select **Edit**, and give the consumer access without removing it from the others. Choose the case that matches the deciding rule:

    * If the producer uses the inherited rule and adds specific consumers, add the consumer as a specific consumer. The inherited consumers keep their access.
    * If the producer has **Choose consumers**, add the consumer to the list. The consumers on the list keep their access.
    * If the producer inherits its rule from a team, a portfolio, or the organization, keep **Use inherited rule** on the producer, select **Add specific consumers**, and add the consumer. This changes one producer. Changing the broader rule changes every asset that inherits it.
    * If the producer is set to **Don't share**, nobody has access. Choose the consumers that need it.
    * If the rule is **Share with organization** and the consumer is in another portfolio, no rule helps unless the producer is a library. For more information, refer to [Sharing across portfolios](sharing-rules.md#across-portfolios).

1. Review the impact, and then confirm.

1. Ask the developer to publish again. A rule change isn't immediate, so if the publish is still blocked, wait and publish again.

<div class="warning" markdown="1">

Selecting **Choose consumers** removes access from every consumer that had access only through the inherited rule. For an example, refer to [Example: The inherited rule plus specific consumers](sharing-rules.md#add-consumers).

</div>

For the steps to change a rule in ODC Portal, refer to [Set the rule of an asset, a team, or a portfolio](manage-sharing-rules.md#set-rule).

---
summary: OutSystems Developer Cloud (ODC) sharing rules at publish, clone, and Forge install, with Add shared elements and Try Library behavior.
tags:
  - Architecture
  - Authorization
  - Forge
  - Libraries
  - Modular Programming
locale: en-us
guid: e97de680-3777-4898-ab1d-a98fda7a5a2d
app_type: mobile apps,reactive web apps
platform-version: odc
figma:
audience:
  - Developer
  - Architect
  - Tech lead
  - Platform administrator
outsystems-tools:
  - odc studio
  - odc portal
coverage-type:
  - understand
topic:
  - module-exposure-and-reuse
  - producer-consumer-apps
content-type:
  - conceptual
isautopublish: true
---

# Sharing rules when you publish, clone, and install

As a developer, you encounter sharing rules in ODC Studio, when you publish an asset, and when you clone an asset or install one from Forge. This article describes what you see in each case and why. For the model behind it, including how rules combine, refer to [Control element reuse with sharing rules](sharing-rules.md).

A producer is an asset that offers shareable elements, and a consumer is an asset that uses them. Someone who holds the [Share elements permission](../../user-management/roles.md#share-elements) creates and changes rules in ODC Portal.

## Enforcement in ODC Studio and at publish {#enforcement}

Sharing rules apply at two points, and each behaves differently:

* **Add shared elements**: The window lists only elements from producers that are shared with the asset you edit. A producer that isn't shared with your asset doesn't appear, even when its elements are shareable. This filter limits what you add and doesn't block a publish. For how to add elements, refer to [Use shared elements](../../building-apps/libraries/use-public-elements.md). When an element you expect isn't listed, refer to [Why an element is missing](troubleshoot-sharing-rules.md#missing-element).
* **Publishing**: Publishing a version is blocked, and the message names the producer, when the asset uses an element from a producer that isn't shared with it.

Sharing rules aren't enforced at runtime, so a change to a rule never stops or changes an app that's already published.

A change to a rule takes effect at the next publish of each consumer, and existing consumers keep their current versions until then. A change can also take about a minute to apply to the checks. If a publish is still blocked after someone fixes a rule, publish again to check.

For example, if the Accounts library stops sharing with the Home Banking app, Home Banking keeps running, and its next version that still references Accounts is blocked.

If a producer stops sharing with an asset that already references it, ODC Studio stops offering the producer's elements. A window that was open before the change can still show them, but the publish fails.

To fix a blocked publish, someone who holds the **Share elements** permission over the producer creates or changes the rule. The producer's owning team can tell you who manages its sharing. For the steps, refer to [Manage sharing rules](manage-sharing-rules.md).

For more information about what you see when a publish is blocked, refer to [Troubleshoot sharing rules](troubleshoot-sharing-rules.md).

## New assets and existing rules {#new-assets}

A rule is set on a producer, so a new asset doesn't bring rules with it. As a producer, a new asset inherits the base rule of its team, or of its portfolio when it belongs to no team. As a consumer, it can use a producer only when the rule of that producer already allows it, for example because the rule inherits the organization base rule or names the team or portfolio of the new asset. A rule that names an individual asset doesn't apply to a new asset, including a clone of that asset. The following sections describe what you see in the flows that create a new asset. In Try Library, Test Agent, and clone, ODC creates only the rules that you could create yourself with the **Share elements** permission, the same logic as in Forge installs.

### Try Library and Test Agent {#try-library}

**Try Library** tests a library in an app, and **Test Agent** tests an agent. Both list only the apps that the asset you test is shared with.

When you select **Try Library**, ODC Studio checks whether the library can be used by the app that the flow creates. If it can, the flow runs as usual. If it can't and you hold the **Share elements** permission over the library, ODC creates the rule that gives the app access to the library, and the flow continues. If you don't hold the permission, ODC Studio shows a message that says the organization's governance doesn't allow it and to talk to an administrator. Someone who holds the **Share elements** permission over the library creates the rule in ODC Portal.

### Clones and templates when producers aren't shared {#clones-templates}

A clone of an asset is a new asset, so the producers that share with the original don't automatically share with the clone. A clone of the Home Banking app still references the Accounts library. If Accounts shares only with the original Home Banking app, the clone isn't a consumer of Accounts.

Cloning in ODC Studio is a local operation, so it creates no rule and has no sharing effect until you publish, and only the rules that already allow the clone apply. The first time you publish the clone, ODC Studio creates the sharing rules that the clone needs and that don't exist yet, when you hold the **Share elements** permission over those producers. If you don't hold the permission, ask someone who does to create the rules in ODC Portal.

If you refresh references before the first publish, ODC Studio can remove references to producers that aren't shared with the clone yet and show errors. You can undo the removals, and the errors should clear after the first publish creates the rules.

When you create an asset from a template and the producers the template references aren't shared with the asset, ODC Studio can warn or fail. Publishing the asset is blocked until the producers share with it. The asset doesn't exist yet, so someone who holds the **Share elements** permission can share the producers with the portfolio or team where you create the asset, or with the organization.

## Forge installs {#forge-installs}

Forge installs follow the organization's governance, and an install creates only the rules that you could create yourself. The install dialog lists the rules the install creates, one for each dependency that isn't shared with the installed asset. An install that needs a rule is blocked only when you don't hold the **Share elements** permission, and an install that needs no rule works for everyone. For how to restrict sharing without causing failed installs, refer to [Restrict sharing safely](restrict-sharing-safely.md).

What happens depends on your permissions and on the dependency:

* **You hold the Share elements permission.** The install creates the listed rules and no others. For example, an architect installs a Forge app that depends on the Accounts library, and Accounts isn't shared with anything. The dialog lists one rule that shares Accounts with the installed app only.
* **You don't hold the Share elements permission, and the install needs a rule for a dependency that isn't shared with the installed asset.** The install is blocked because the rule can't be created. The message names the library and tells you to ask someone who can share it. Nothing is installed, and the sharing of the library doesn't change.
* **The install needs no rule.** Every dependency is already shared with the installed asset, so the dialog lists no rule and nothing changes. The install works as usual, with or without the **Share elements** permission.
* **The dependency uses the inherited rule.** The dialog says that the inherited sharing is kept. The installed asset is added as a [specific consumer](sharing-rules.md#rule-options) of the dependency, so the assets that already have access to it keep their access.

For example, the base rule of the Home Banking Solutions team chooses the Home Banking app as its only consumer, and the Accounts library inherits that rule. After a Forge app that uses Accounts is installed, the Home Banking app keeps its access and the Forge app can use Accounts as a specific consumer.

When a dependency has a rule that chooses consumers, the install adds the installed asset to them, and the dependency doesn't return to the inherited rule.

Deleting an installed app removes the rules its install created. The dependency returns to **Don't share** if the install rule was its only rule, or to the inherited rule alone if it also inherited sharing.

Sharing rules don't travel with Forge assets between organizations. The rules in your organization come from your own installs and your administrators. For how to install an asset, refer to [Install or update a Forge asset](../../building-apps/forge/install.md).

## Next steps {#next-steps}

To act on what happens when you publish, clone, or install, refer to:

* [Manage sharing rules](manage-sharing-rules.md): Find, set, and change the rules that a publish needs.
* [Troubleshoot sharing rules](troubleshoot-sharing-rules.md): Find out why a publish is blocked.

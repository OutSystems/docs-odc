---
guid: 7614d9d6-585f-4d22-a3fb-a935518b3fd5
locale: en-us
summary: Restrict sharing in ODC in a safe order. Decide which consumers keep access, create rules, change the organization base rule, and roll back if needed.
figma:
coverage-type:
  - apply
app_type: mobile apps,reactive web apps
platform-version: odc
audience:
  - Platform administrator
  - Architect
  - Tech lead
tags:
  - Architecture
  - Authorization
  - Forge
  - Libraries
  - Templates
content-type:
  - process
outsystems-tools:
  - odc portal
  - odc studio
topic:
  - architecture-governance
  - module-exposure-and-reuse
isautopublish: true
---

# Restrict sharing safely

Restrict sharing when you want only chosen assets to use the shareable elements of your producers. With the default organization base rule, a library is available to every asset in the organization, and every other shareable element is available to the assets in its portfolio. To restrict sharing for the whole organization, create the rules that keep your assets working first, and then change the organization base rule. This article describes that process for platform administrators and architects. It's one approach, so adapt it to how your organization governs reuse.

You don't have to change the organization base rule to protect a producer. To restrict one producer and leave everything else as it is, refer to [Restrict a single asset](#single-asset).

Built-in and Forge assets are governed like any other asset, so changing the organization base rule without rules for them can make template creation warn or fail, block publishing, and block Forge installs. For more information about the model, refer to [Control element reuse with sharing rules](sharing-rules.md).

## Prerequisites {#prerequisites}

You need the **Share elements** permission at organization scope. A tech lead who has the permission over a single asset can restrict only that asset, as described in [Restrict a single asset](#single-asset). For more information, refer to [Share elements permission](../../user-management/roles.md#share-elements).

Finish changes to team ownership before you start, because moving an asset into or out of a team changes the rules that it inherits.

## Restrict sharing for the whole organization {#restrict-organization}

The following diagram shows the order of the process, from deciding which consumers keep access to checking that consumers still work. If consumers stop working after the change, you can give them access or roll back.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#F5F6FA","primaryTextColor": "#0A141E","primaryBorderColor": "#0A141E","lineColor": "#0A141E","secondaryColor": "#FFFFFF"}}}%%
graph TD
    classDef primary fill:#F5F6FA,stroke:#0A141E,stroke-width:2px,color:#0A141E;
    classDef action fill:#F5F6FA,stroke:#0A141E,stroke-width:1px,color:#0A141E;
    classDef decision fill:#1783EF,stroke:#0A141E,stroke-width:1px,color:#0A141E;
    classDef terminator fill:#F5F6FA,stroke:#0A141E,stroke-width:1px,color:#0A141E;

    DECIDE[Decide which consumers keep access]:::primary
    VERIFY[Verify the starting state]:::action
    CREATE[Set the rules first]:::action
    CHANGE[Change the organization base rule]:::action
    CHECK{Do consumers still work?}:::decision
    ROLLBACK[Give access or roll back]:::action
    DONE((Done)):::terminator

    DECIDE --> VERIFY
    VERIFY --> CREATE
    CREATE --> CHANGE
    CHANGE --> CHECK
    CHECK -- Yes --> DONE
    CHECK -- No --> ROLLBACK
    ROLLBACK --> DONE
```

The process has the following tasks:

1. [Decide which consumers keep access](#decide-consumers), so that no consumer loses access unexpectedly.
1. [Verify the starting state](#verify-state), because existing rules decide what a change affects.
1. [Set the rules first](#set-rules), so that a rule allows each consumer that keeps access before you change the organization base rule.
1. [Change the organization base rule](#change-base-rule), to make the restrictive default apply.
1. [Check that consumers still work](#check-consumers). If they don't, you can give them access or roll back the change.

### Decide which consumers keep access {#decide-consumers}

Restricting sharing is easier when you know which consumers rely on each producer. Producers are the assets whose shareable elements other assets use. For each producer, it helps to know:

* **Its existing consumers**: The **Consumers** tab of the detail page of the producer in ODC Portal lists the assets that consume it.
* **Its future consumers**: Assets that will consume the producer but don't yet, such as planned apps, apps that people create from templates, and Forge assets that people install.

You can also check from the consumer side. The **Producers** tab of an asset lists the producers that the asset depends on, and the **Consumer** view in the **Sharing** tab of each producer shows whether its rule allows the asset. For more information about the tabs, refer to [Validating consumers and producers in the ODC Portal](../../app-architecture/reuse-elements.md#validating-consumers-and-producers-in-the-odc-portal).

Some producers are never chosen directly, so they appear in no list of consumers: the built-in libraries that templates use, and the libraries that your custom app templates and Forge assets depend on. Their consumers don't exist yet, so you can allow assets that are created later with a rule whose consumer is a team or a portfolio, or you can add a rule when a new consumer needs one. The first lets new assets use the producer without a request. The second gives tighter control, but a new asset can't use the producer until someone adds the rule. For how installs behave, refer to [Forge installs](sharing-rules-and-publishing.md#forge-installs).

The result of this task is a list of producers, each with the consumers that keep access.

### Verify the starting state {#verify-state}

Existing rules decide what a change affects, so it helps to know what exists before you change anything. For each producer on your list, you can check the following:

* **The rule that applies**: Find the rule that applies to the producer and the level it comes from. For the steps, refer to [Find the rule that applies to an asset](manage-sharing-rules.md#find-rule).
* **Base rules**: Check the organization base rule and the base rules of the teams and portfolios that own your producers. A producer inherits the organization base rule only when it uses the inherited rule and so does the team that owns it, or its portfolio when it belongs to no team. In the sharing console, the **Organization**, **Teams**, and **Portfolios** tabs show these base rules. For more information, refer to [Where an asset's rule comes from](sharing-rules.md#rule-order).
* **Invalid rules**: A rule is invalid when the asset types don't allow the sharing that it describes, for example when it makes a workflow the producer. An invalid rule has no effect. The sharing page of both assets warns about it, and you can delete the ones you don't need. For the steps, refer to [Delete an invalid rule](manage-sharing-rules.md#not-enforced-rules).

### Set the rules first {#set-rules}

Before you change the organization base rule, a rule can allow the consumers that keep access. You can do it in the following ways:

* **A rule on the producer**: It chooses the consumers, or it keeps the inherited rule and adds specific consumers. A consumer can be a single asset, all the assets of a team, or, when your organization has more than one portfolio, all the assets of a portfolio. A rule for a team or a portfolio also applies to assets that are added to it later.
* **A base rule on a team or a portfolio**: It applies to many producers at once, including assets created later that inherit it. For more information, refer to [Team and portfolio base rules](sharing-rules.md#team-portfolio-rules).

An asset that has a rule of its own keeps it when you change the organization base rule, so these rules keep the access of your consumers through the change. A rule that chooses consumers restricts the producer as soon as you save it, because it replaces the inherited rule, so a consumer that you don't select loses access at its next publish, before you change the organization base rule. A rule that keeps the inherited rule and adds specific consumers doesn't remove the access that the inherited rule gives. For the steps, refer to [Set the rule of an asset, a team, or a portfolio](manage-sharing-rules.md#set-rule). For which rule decides, refer to [Where an asset's rule comes from](sharing-rules.md#rule-order).

After you set the rules, you can check the rule of each producer, as described in [Find the rule that applies to an asset](manage-sharing-rules.md#find-rule), and confirm that it allows every consumer on your list.

### Change the organization base rule {#change-base-rule}

When every producer on your list has a rule that allows its consumers, you can change the organization base rule to a more restrictive option:

* **Share within portfolio**: Producers are shared only with the assets in their own portfolio. ODC Portal shows this option only when your organization has more than one portfolio.
* **Don't share by default**: Producers are shared with no asset unless a more specific rule shares them.

Review the impact before you confirm. For the steps, refer to [Change the organization base rule](manage-sharing-rules.md#change-base-rule).

The change affects only the assets that inherit the organization base rule. An asset keeps its current sharing when it has a rule of its own, or when the team or portfolio it inherits from has one, including the rules you set in the previous task.

### Check that consumers still work {#check-consumers}

The change takes effect at the next publish of each consumer. After that, you can look at the following:

* **Add shared elements**: In ODC Studio, the window lists only the elements that the asset can use, so the elements of its producers are still listed for an asset that keeps its access.
* **Template creation**: Creating an app from a template can warn or fail when the producers of the template aren't shared with the app.
* **Publishing**: Publishing a version of a consumer is blocked when a producer isn't shared with it.

#### Give access or roll back {#roll-back}

If consumers can't publish after you change the organization base rule, you have two options:

* **Give the affected consumers access**: When only a few consumers are affected, you can add them to the rule of the producer. For more information, refer to [Troubleshoot sharing rules](troubleshoot-sharing-rules.md#deciding-rule).
* **Restore organization-wide sharing**: Change the organization base rule back to **Share with organization**. This restores sharing only for the assets that inherit the organization base rule, and an asset that has a rule of its own keeps it. To return an asset, team, or portfolio that has a rule of its own to the inherited rule, select **Use inherited rule** and remove the consumers that you selected for it.

For the steps, refer to [Change the organization base rule](manage-sharing-rules.md#change-base-rule) and [Set the rule of an asset, a team, or a portfolio](manage-sharing-rules.md#set-rule).

### What can break {#what-can-break}

Running apps are never affected by a rule change. The failures described here appear when a developer publishes a version, creates an app, or installs an asset. For more information about where sharing rules are enforced, refer to [Sharing rules when you publish, clone, and install](sharing-rules-and-publishing.md).

The following list shows what can break when a task is skipped or done in a different order:

* **A consumer is missing from the rules**: The consumer keeps running, and its next version that uses the producer is blocked once a rule or the new organization base rule leaves it out.
* **Built-in libraries and templates have no rule for new apps**: Creating an app from a template that uses a built-in library can warn or fail because the producers of the template aren't shared with the app. Publishing the app is blocked while a producer isn't shared with it.
* **Forge assets have no rule for their dependencies**: Installing or updating a Forge asset is blocked when a dependency isn't shared with it and the installer doesn't hold the **Share elements** permission, because the install needs a rule that the installer can't create.
* **The organization base rule changes first**: Every producer that inherits the organization base rule becomes unavailable to the consumers that no rule allows. With **Don't share by default**, that is every consumer. With **Share within portfolio**, it is the consumers in other portfolios. Their next publish is blocked until a rule allows them.

### Example {#example}

An organization has the Accounts library and two apps that use it, the Home Banking app and the Rewards app. A platform administrator wants only the Home Banking app to keep using Accounts, and then wants to stop sharing by default.

The following table shows the tasks for this organization.

| Task | What the administrator does |
| --- | --- |
| Decide which consumers keep access | The consumers of Accounts are the Home Banking app and the Rewards app. The administrator decides that the Rewards app doesn't need access, so the consumer that keeps access is the Home Banking app. |
| Verify the starting state | Accounts has no rule of its own, so it inherits the organization base rule, **Share with organization**. |
| Set the rules first | On Accounts, the administrator chooses consumers and selects the Home Banking app. The administrator also wants new apps to keep using the default templates, so the library that the templates depend on gets a rule that applies to the apps created later. |
| Change the organization base rule | The administrator sets the organization base rule to **Don't share by default** and confirms the impact review. Accounts and the template library keep their own rules. |

The Home Banking app keeps publishing. The Rewards app loses access when the administrator saves the rule on Accounts, and its next publish is blocked.

The restriction also affects consumers that the administrator never touched. Suppose the Home Banking app also uses a library that inherits the organization base rule. After the change that library is shared with no asset, and the next publish of the Home Banking app that uses it is blocked until the administrator creates a rule for the library. The consumer-side check in the first task finds these producers.

## Restrict a single asset {#single-asset}

A tech lead who has the **Share elements** permission over an asset can restrict that producer without changing the organization base rule, by selecting **Edit** in the **Consumer** view of the producer and then choosing consumers or **Don't share**. Other producers keep their current sharing. A consumer that you don't select loses access at its next publish, and the impact review lists the consumers that lose access before you save. For the steps, refer to [Set the rule of an asset, a team, or a portfolio](manage-sharing-rules.md#set-rule).

## Next steps {#next-steps}

After you restrict sharing, refer to:

* [Manage sharing rules](manage-sharing-rules.md): Find the rule that applies to an asset, change the rules later, and delete invalid rules.
* [Troubleshoot sharing rules](troubleshoot-sharing-rules.md): Find out why an asset can't use an element or can't publish.

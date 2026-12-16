---
guid: 65d58eae-e9f3-48f8-b8d1-5f30e06c742f
locale: en-us
summary: Find the rule that applies to an asset, change the organization base rule, set the rule of an asset, a team, or a portfolio, and delete invalid rules in ODC Portal.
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
  - Libraries
content-type:
  - procedure
outsystems-tools:
  - odc portal
topic:
  - producer-consumer-apps
isautopublish: true
---

# Manage sharing rules

Manage sharing rules in ODC Portal to control which assets can use the shareable elements of another asset. You can:

* [Find the rule that applies to an asset](#find-rule)
* [Set the rule of an asset, a team, or a portfolio](#set-rule)
* [Change the organization base rule](#change-base-rule)
* [Delete an invalid rule](#not-enforced-rules)

For more information about how ODC combines rules and decides which rule applies, refer to [Control element reuse with sharing rules](sharing-rules.md).

ODC records changes to sharing rules in the audit trail. For more information, refer to [Audit trail](../../monitor-and-troubleshoot/audit-trail/audit-trail.md).

## Prerequisites {#prerequisites}

To create, change, or delete sharing rules, you need the **Share elements** permission. The scope you need depends on the task, and each task describes it. For more information, refer to [Roles and permissions for members (IT-users)](../../user-management/roles.md#share-elements).

## Find the rule that applies to an asset {#find-rule}

Find the rule that applies to an asset to see which assets can use its shareable elements and where that rule comes from, for example before you change a rule or to explain why an asset has access. You can start in two places:

* **The sharing console**: Go to **Management** > **Govern** > **Sharing**, and select the **Assets** tab. Each asset shows a label such as **Inherited from team** or **Not shared**. Select an asset to open its sharing page.
* **The asset**: Open the detail page of the asset and go to the **Sharing** tab.

The sharing page has two views, and the question you have decides which one you need:

* **Which assets can use the shareable elements of this asset?** Open the **Consumer** view. It shows the rule that the asset inherits, with the team, portfolio, or organization it comes from, and the consumers added to it. The view also warns about invalid rules.
* **Whose shareable elements can this asset use?** Open the **Producer** view. It lists the producers whose rule selects the asset or its team as a consumer, with **Choose consumers** or **Add specific consumers**. You can't change a rule here, except to delete an invalid rule. To change one, open the producer and edit its **Consumer** view. The view also warns about invalid rules, which you can delete as described in [Delete an invalid rule](#not-enforced-rules).
* **Why can't this asset use a producer?** Check the **Consumer** view of the producer. A producer that doesn't appear in the **Producer** view of the asset can still be allowed, because that view doesn't list access that comes through **Share with organization**, **Share within portfolio**, or the inherited rule. If a publish is blocked, refer to [Troubleshoot sharing rules](troubleshoot-sharing-rules.md).

## Set the rule of an asset, a team, or a portfolio {#set-rule}

Set the rule of an asset to control which assets can use its shareable elements, for example to let only the Home Banking app use the Accounts library. Set the base rule of a team or a portfolio to control the assets that inherit it. Before you restrict an asset that other assets already use, refer to [Restrict sharing safely](restrict-sharing-safely.md).

To set the rule of an asset, you need the **Share elements** permission over that asset, at asset scope or at organization scope. To set the base rule of a team or a portfolio, you need it at organization scope. Follow these steps:

1. In ODC Portal, go to **Management** > **Govern** > **Sharing**.

1. Select the **Assets**, **Teams**, or **Portfolios** tab, and then select the asset, team, or portfolio. ODC Portal shows the **Portfolios** tab only when your organization has more than one portfolio.

1. In the **Consumer** view, select **Edit**.

1. Select one of the following options:

    * **Use inherited rule**: If you select it, you can also select **Add specific consumers**.
    * **Share with organization**
    * **Choose consumers**
    * **Don't share**

    For what each option does, refer to [Sharing rule options](sharing-rules.md#rule-options). If you select **Share with organization** and your organization has more than one portfolio, refer also to [Sharing across portfolios](sharing-rules.md#across-portfolios).

1. If you selected **Choose consumers** or **Add specific consumers**, select the consumers on the **Assets**, **Teams**, and **Portfolios** tabs. On a portfolio, you can select only portfolios.

1. Select **Save**, review the impact of the change, and then confirm.

The change takes effect on the next publish of each consumer, and the impact review lists the consumers that lose access. For an example of how the options change access, refer to [Example: The inherited rule plus specific consumers](sharing-rules.md#add-consumers).

## Change the organization base rule {#change-base-rule}

Change the organization base rule to set the default sharing for the assets that inherit it, for example to move from sharing with the whole organization to sharing with no asset by default.

You need the **Share elements** permission at organization scope.

<div class="warning" markdown="1">

**Share within portfolio** and **Don't share by default** can break template creation, publishing, and Forge installs when the producers involved aren't shared. Create the rules you need first. For more information, refer to [Restrict sharing safely](restrict-sharing-safely.md).

</div>

Follow these steps:

1. In ODC Portal, go to **Management** > **Govern** > **Sharing**.

1. Select the **Organization** tab.

1. In **Organization base rule**, select **Edit**.

1. Select one of the following options:

    * **Share with organization**
    * **Share within portfolio**
    * **Don't share by default**

    For what each option does, refer to [The organization base rule](sharing-rules.md#base-rule). ODC Portal shows **Share within portfolio** only when your organization has more than one portfolio.

1. Review the impact of the change, and then confirm.

The updated organization base rule applies only to the assets that inherit it. An asset keeps its current sharing when it has a rule of its own, or when the team or portfolio it inherits from has one. The change applies from the next publish of each consumer. For more information, refer to [Sharing rules when you publish, clone, and install](sharing-rules-and-publishing.md).

## Delete an invalid rule {#not-enforced-rules}

A rule is invalid when the asset types don't allow the sharing that it describes. For example, no asset can use the shareable elements of a workflow, so a rule that makes a workflow the producer is invalid. The API doesn't check the asset types, so a rule that you create through the API can be invalid. An invalid rule isn't enforced and has no effect. ODC Portal warns about it on both assets, in the **Producer** view of the consumer and in the **Consumer** view of the producer, and highlights the row. Delete the rule to clean it up.

To delete a rule, you need the **Share elements** permission over the producer that the rule is set on, at asset scope or at organization scope. For a rule set on a team or a portfolio, you need it at organization scope. Follow these steps:

1. In ODC Portal, open the sharing page of an asset that the invalid rule names, either the consumer or the producer. For the ways to get there, refer to [Find the rule that applies to an asset](#find-rule).

1. Open the view that shows the warning: the **Producer** view of the consumer, or the **Consumer** view of the producer.

1. Find the row that the warning highlights.

1. Select the trash can icon on the row.

The rule no longer appears on either asset.

---
guid: 4aecf478-c596-4b7d-a93d-907f620aec09
locale: en-us
summary: ODC sharing rules decide which assets can use the shareable elements of other assets. Learn the rule options and how rules combine.
figma:
coverage-type:
  - understand
app_type: mobile apps,reactive web apps
platform-version: odc
audience:
  - Architect
  - Platform administrator
  - Tech lead
  - Developer
tags:
  - Architecture
  - Authorization
  - Libraries
  - Modular Programming
content-type:
  - conceptual
outsystems-tools:
  - odc portal
  - odc studio
topic:
  - module-exposure-and-reuse
  - producer-consumer-apps
isautopublish: true
---

# Control element reuse with sharing rules

A developer marks an element as shareable to declare that other assets can use it. A sharing rule then decides which assets can use the element. You set a rule to share with every asset in the organization, with chosen assets, teams, or portfolios, or with no asset.

Sharing rules decide which assets a developer can add shareable elements from in ODC Studio, and ODC checks them when a consumer publishes. A change to a rule takes effect on the next publish of each consumer, and running apps are never affected.

## How sharing rules relate to roles, teams, and portfolios {#roles-teams-portfolios}

Four concepts answer four different questions about an asset. The following table shows the question that each concept answers.

| Concept | Question it answers about an asset |
| --- | --- |
| Teams | Who is responsible for the asset? |
| Organization roles | What can people do with the asset? |
| Sharing rules | Which assets can use the asset's shareable elements? |
| Portfolios | Which requirements and delivery process does the asset follow? |

Roles decide access and sharing rules decide consumption, so team membership grants no consumption rights and a sharing rule grants no role.

For more information about the other concepts, refer to [Teams and asset ownership](../../user-management/it-users/teams.md) and [Asset portfolios](../portfolios/portfolios-overview.md).

## Shareable elements and sharing rules {#shareable-elements}

An asset that owns shareable elements is a producer, and an asset that uses them is a consumer. An asset can be both, for example a library that uses elements of another library. For more information about producers, consumers, and dependencies, refer to [Reuse elements across apps](../../app-architecture/reuse-elements.md).

Whether a consumer can use an element depends on two things:

* **The Shareable property**: A developer sets it to **Yes** on an element to declare that other assets can use the element. The property alone doesn't share anything. For some element types the value is fixed. For example, a service action is always **Yes**, and a server action in an app is always **No**.
* **A sharing rule**: Someone who manages sharing, typically an architect or a tech lead, decides which consumers can use the shareable elements of a producer.

A sharing rule has the following characteristics:

* It applies to the current version of each producer that the rule applies to, and to all of that producer's shareable elements, including elements that a developer adds later, so you don't need to change the rule when the producer gets a new shareable element. It can't apply to a single element or a single version.
* It applies to assets, not to individual users, so every developer of a consumer sees the same dependencies.
* It's global across stages.
* It can exist before the producer has any shareable element.

You can set a rule on an asset, and you can set a base rule on a team, a portfolio, or the organization so that one rule applies to many assets at once. A base rule is the default rule for the assets it contains that have no rule of their own. ODC Portal shows the portfolio level only when your organization has more than one portfolio.

You can check which consumers an asset allows and where its rule comes from. For more information, refer to [Find the rule that applies to an asset](manage-sharing-rules.md#find-rule).

## Sharing rule options {#rule-options}

When you set the rule of an asset, or the base rule of a team or a portfolio, ODC Portal asks which assets can consume shareable elements. The organization base rule has its own three options, described in [The organization base rule](#base-rule). For the other levels, you choose one of the following four options:

| Option | What it does |
| --- | --- |
| **Use inherited rule** | Takes the rule that it inherits, and updates when that rule changes. You can see which team, portfolio, or organization the rule comes from. If you already selected consumers, ODC Portal keeps them and selects **Add specific consumers**. |
| **Share with organization** | Grants access to all current and future assets in the organization. If your organization has more than one portfolio, the rules for [sharing across portfolios](#across-portfolios) also apply. |
| **Choose consumers** | Grants access only to the consumers you select (specific consumers only). It replaces the inherited rule. |
| **Don't share** | Shares the shareable elements with no asset. |

The four options are exclusive, so setting one replaces the others. While **Use inherited rule** is selected, you can also select the **Add specific consumers** checkbox. The checkbox isn't a fifth option. It works on top of the inherited rule: the selected assets, teams, or portfolios get direct access, and the inherited rule still gives access to the consumers that it already allows.

Use **Choose consumers** when only the consumers you select should have access. Use **Add specific consumers** when the inherited rule should continue to apply and you want to grant access to more consumers, which matters most when the inherited rule restricts sharing. When you add specific consumers, ODC Portal marks the consumers that the inherited rule already allows, so you can see who already has access and who your selection adds.

When you switch between **Choose consumers** and **Use inherited rule** with **Add specific consumers**, ODC Portal keeps the consumers that you selected. Switching to **Use inherited rule** adds the inherited rule to them. Switching to **Choose consumers** removes the inherited rule, and only the selected consumers keep access. This way you don't lose your selection when you decide whether the inherited rule applies.

On an asset or a team, you can select assets, teams, and portfolios as consumers. Selecting a team or a portfolio lets all of its assets use the producer. On a portfolio, you can select only portfolios. ODC Portal offers portfolios as consumers only when your organization has more than one portfolio.

Before it saves a change, ODC Portal shows the impact, so you can see which consumers would lose access. A consumer that loses access can't publish until it has access again.

### Sharing across portfolios {#across-portfolios}

This section applies only when your organization has more than one portfolio.

In an organization with several portfolios, only libraries can be used across portfolios. Apps and every other asset type share their elements only with assets in their own portfolio, even under **Share with organization**. No sharing rule changes this. For more information, refer to [Element availability across portfolios](../portfolios/portfolios-develop.md#element-availability).

With the organization base rule on **Share with organization**, a consumer in another portfolio can use a library with no rule set. In [Example: An asset in a team and an asset in no team](#team-no-team), the Support Assistant agentic app can use the Accounts library, which is in another portfolio. The Rewards app can never use the Home Banking app, because the apps are in different portfolios.

## Where an asset's rule comes from {#rule-order}

ODC looks for the rule that applies to a producer in the following order, from the most specific to the most general:

1. **The asset.** A rule set on the producer applies only to that producer.
1. **The base rule of the asset's team, or of its portfolio if the asset belongs to no team.**
1. **The organization base rule.**

ODC Portal shows the portfolio level only when your organization has more than one portfolio. Without it, an asset that belongs to no team goes from the asset to the organization base rule.

The asset, the team, and the portfolio are each in one of the following three states:

| State | What happens |
| --- | --- |
| Uses the inherited rule | The level has no rule of its own for the producer, so ODC looks at the next level. |
| Uses the inherited rule and adds specific consumers | The level allows the consumers you added, and ODC looks at the next level for everyone else. |
| **Share with organization**, **Choose consumers**, or **Don't share** | The level has a rule of its own. It decides, and the search stops. |

If every level before it uses the inherited rule, the organization base rule decides.

The following diagram shows the order for an asset in a team and for an asset in no team. Each arrow shows where ODC looks next when a level uses the inherited rule, with or without specific consumers. The search stops at the first level that has a rule of its own, and that rule decides.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#F5F6FA","primaryTextColor": "#0A141E","primaryBorderColor": "#0A141E","lineColor": "#0A141E","secondaryColor": "#FFFFFF"}}}%%
graph TD
    classDef primary fill:#F5F6FA,stroke:#0A141E,stroke-width:2px,color:#0A141E;
    classDef action fill:#F5F6FA,stroke:#0A141E,stroke-width:1px,color:#0A141E;
    classDef decision fill:#1783EF,stroke:#0A141E,stroke-width:1px,color:#0A141E;

    ASSET[Rule of the asset]:::primary
    TEAMQ{Asset in a team?}:::decision
    TEAM[Base rule of the team]:::action
    PORT[Base rule of the portfolio]:::action
    ORG[Organization base rule]:::action

    ASSET -- Uses the inherited rule --> TEAMQ
    TEAMQ -- Yes --> TEAM
    TEAMQ -- No --> PORT
    TEAM -- Uses the inherited rule --> ORG
    PORT -- Uses the inherited rule --> ORG
```

For more information about how ODC combines these rules, refer to [How rules combine and resolve](#how-rules-combine).

An asset in a team inherits the base rule of its team and never the base rule of its portfolio. A team can own assets in several portfolios, so a team that uses the inherited rule inherits the organization base rule, never the base rule of a portfolio.

### Example organization {#example-org}

Consider an organization with three assets: the Accounts library, the Home Banking app, and the Rewards app. The organization base rule is **Share with organization**, and no asset has a rule of its own, which is the state before anyone sets a rule. The examples that follow use this organization, and they add a team or portfolios only where they need them.

### Example: An asset with a rule of its own {#own-rule}

Every asset can use the Accounts library, because it inherits the organization base rule.

An architect opens the Accounts library, selects **Choose consumers**, and selects only the Home Banking app. Only the Home Banking app can use the library. The Rewards app loses access, even though the organization base rule still says **Share with organization**. The library has a rule of its own, so its rule decides and the organization base rule isn't consulted.

The following diagrams show the order for the Accounts library before and after the change. Before the change, the library inherits the organization base rule:

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#F5F6FA","primaryTextColor": "#0A141E","primaryBorderColor": "#0A141E","lineColor": "#0A141E","secondaryColor": "#FFFFFF"}}}%%
graph LR
    classDef primary fill:#F5F6FA,stroke:#0A141E,stroke-width:2px,color:#0A141E;
    classDef action fill:#F5F6FA,stroke:#0A141E,stroke-width:1px,color:#0A141E;
    classDef terminator fill:#F5F6FA,stroke:#0A141E,stroke-width:1px,color:#0A141E;

    A1[Rule of the Accounts library]:::primary
    O1[Organization base rule]:::action
    R1((Every asset can use it)):::terminator

    A1 -- Uses the inherited rule --> O1
    O1 -- Decides --> R1
```

After the architect chooses consumers, the library has a rule of its own, so the organization base rule isn't consulted:

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#F5F6FA","primaryTextColor": "#0A141E","primaryBorderColor": "#0A141E","lineColor": "#0A141E","secondaryColor": "#FFFFFF"}}}%%
graph LR
    classDef primary fill:#F5F6FA,stroke:#0A141E,stroke-width:2px,color:#0A141E;
    classDef terminator fill:#F5F6FA,stroke:#0A141E,stroke-width:1px,color:#0A141E;
    classDef skipped fill:#FFFFFF,stroke:#0A141E,stroke-width:1px,stroke-dasharray: 5 5,color:#0A141E;

    A2[Rule of the Accounts library]:::primary
    R2((Only the Home Banking app)):::terminator
    O2[Organization base rule]:::skipped

    A2 -- Decides --> R2
    A2 -. Not consulted .-> O2
```

### The organization base rule {#base-rule}

The organization base rule is the last place that ODC looks, so every organization always has one. It applies to every producer that has no more specific rule, including assets created later. You can change it but not delete it, and it can't use the inherited rule because no rule is above it. It has three options:

* **Share with organization**: Producers are shared with every asset in the organization. If your organization has more than one portfolio, the rules for [sharing across portfolios](#across-portfolios) also apply.
* **Share within portfolio**: Producers are shared only with the assets in their own portfolio. ODC Portal shows this option only when your organization has more than one portfolio.
* **Don't share by default**: Producers are shared with no asset unless a more specific rule shares them.

Until an administrator changes it, the organization base rule is **Share with organization**, so reuse works without any rule.

<div class="info" markdown="1">

Elements that were public before sharing rules are shareable and shared under the organization base rule, so existing apps keep working and no action is needed. Elements that weren't public aren't shareable, so nothing more is exposed.

</div>

The organization base rule also applies to built-in, template, and Forge assets, so restricting it means creating rules for those assets first. For more information, refer to [Restrict sharing safely](restrict-sharing-safely.md).

To change the organization base rule, refer to [Manage sharing rules](manage-sharing-rules.md).

### Team and portfolio base rules {#team-portfolio-rules}

A team or a portfolio can hold a base rule for the assets it contains, and you can set it before it contains any asset. The base rule of a team applies to the producers that the team owns, including assets added to the team later. The base rule of a portfolio applies to the producers in the portfolio that belong to no team, including assets added later. A team and a portfolio use the inherited rule until you set a base rule of their own, so they inherit the organization base rule. A base rule applies only to the assets that inherit it, that is, the assets that use the inherited rule, with or without specific consumers added. A new asset has no rule of its own, so it inherits the base rule of the team that owns it, or of its portfolio when it belongs to no team. An asset with a rule of its own isn't affected by the base rule of its team or portfolio.

Moving an asset into a team, out of a team, or between teams changes the base rule it inherits, as well as the permissions that team roles grant. When an asset leaves a team, the base rule of its portfolio applies again. When it moves to another team, it inherits the base rule of that team.

For more information about teams, refer to [Teams and asset ownership](../../user-management/it-users/teams.md).

### Example: An asset in a team and an asset in no team {#team-no-team}

This example applies only when your organization has more than one portfolio.

Add two portfolios and a team to the [example organization](#example-org). The Core Banking portfolio holds the Accounts library and the Home Banking app. The Customer Experience portfolio holds the Rewards app and a fourth asset, the Support Assistant agentic app. The Home Banking Solutions team owns the Accounts library and the Home Banking app.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#F5F6FA","primaryTextColor": "#0A141E","primaryBorderColor": "#0A141E","lineColor": "#0A141E","secondaryColor": "#FFFFFF"}}}%%
graph TD
    classDef primary fill:#F5F6FA,stroke:#0A141E,stroke-width:2px,color:#0A141E;
    classDef action fill:#F5F6FA,stroke:#0A141E,stroke-width:1px,color:#0A141E;
    classDef layer fill:#FFFFFF,stroke:#0A141E,stroke-width:2px,stroke-dasharray: 5 5;

    subgraph ORG [Organization]
        subgraph CB [Core Banking portfolio]
            ACC[Accounts library]:::action
            HB[Home Banking app]:::action
        end
        subgraph CE [Customer Experience portfolio]
            SA[Support Assistant agentic app]:::action
            RW[Rewards app]:::action
        end
    end
    TEAM[Home Banking Solutions team]:::primary

    TEAM -- owns --> ACC
    TEAM -- owns --> HB
    class ORG,CB,CE layer;
```

The architect sets the base rule of both portfolios, Core Banking and Customer Experience, to **Don't share**. The organization base rule stays **Share with organization**, and no team or asset has a rule of its own.

* The Accounts library belongs to a team, so the base rule of Core Banking never applies. The asset and the team use the inherited rule, so the organization base rule decides, and the Support Assistant agentic app can still use the library.
* The Rewards app belongs to no team, so the base rule of Customer Experience decides, and the app is shared with no asset.

To restrict the Accounts library, the architect sets the base rule of the team or a rule on the library itself. If the architect moves the library out of the team, the base rule of Core Banking is back in the order, so **Don't share** applies. If the architect moves the Rewards app into the team, the Rewards app inherits the base rule of the team instead of the base rule of Customer Experience.

## How rules combine and resolve {#how-rules-combine}

To decide whether a consumer can use a producer, ODC checks the levels in order, as described in [Where an asset's rule comes from](#rule-order). At each level, the option selected for the producer in ODC Portal decides what happens. In the following table, a consumer is selected when the asset itself, or its team or portfolio, is one of the consumers selected in ODC Portal.

| Option of the level | Result for the consumer |
| --- | --- |
| **Share with organization** | The consumer can use the producer, within the limits of [sharing across portfolios](#across-portfolios). |
| **Choose consumers** | The consumer can use the producer if it's selected. If it isn't, the consumer can't use the producer. |
| **Don't share** | The consumer can't use the producer. |
| **Use inherited rule** with **Add specific consumers** | The consumer can use the producer if it's selected. If it isn't, ODC checks the next level. |
| **Use inherited rule** | ODC checks the next level. |

The organization base rule is always the last level, so ODC always finds an answer. It has its own options. With **Share with organization**, the consumer can use the producer. With **Share within portfolio**, the consumer can use the producer if it's in the same portfolio. With **Don't share by default**, the consumer can't use the producer.

This has the following consequences:

* A rule of its own on a more specific level always wins. A broader rule gives access to a consumer only through levels that use the inherited rule.
* Consumers that you select on the same level add up. A consumer can use the producer if it is one of the selected assets, or if it belongs to a selected team or portfolio.
* A change to a base rule never changes the rules that an asset has of its own. It affects only the assets that inherit the base rule.

The following diagram shows how ODC decides. It checks one level at a time, starting with the asset. A consumer that no level allows is blocked at publish. If your organization has more than one portfolio, the rules for [sharing across portfolios](#across-portfolios) also apply to **Share with organization**.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#F5F6FA","primaryTextColor": "#0A141E","primaryBorderColor": "#0A141E","lineColor": "#0A141E","secondaryColor": "#FFFFFF"}}}%%
graph TD
    classDef level fill:#F5F6FA,stroke:#0A141E,stroke-width:2px,color:#0A141E;
    classDef terminator fill:#F5F6FA,stroke:#0A141E,stroke-width:1px,color:#0A141E;

    L1[Level 1: the asset]:::level
    L2[Level 2: team or portfolio]:::level
    L3[Level 3: organization base rule]:::level
    YES1([Consumer can use it]):::terminator
    YES2([Consumer can use it]):::terminator
    YES3([Consumer can use it]):::terminator
    NO1([Consumer can't use it]):::terminator
    NO2([Consumer can't use it]):::terminator
    NO3([Consumer can't use it]):::terminator

    L1 -- Share with organization, or consumer selected --> YES1
    L1 -- Use inherited rule, consumer not selected --> L2
    L1 -- Don't share, or Choose consumers and not selected --> NO1
    L2 -- Share with organization, or consumer selected --> YES2
    L2 -- Use inherited rule, consumer not selected --> L3
    L2 -- Don't share, or Choose consumers and not selected --> NO2
    L3 -- Share with organization, or Share within portfolio and same portfolio --> YES3
    L3 -- Don't share by default, or another portfolio --> NO3
```

### Example: A change to the organization base rule {#base-change}

In the [example organization](#example-org), the organization base rule is **Share with organization**. The Accounts library has a rule of its own that chooses one consumer, the Home Banking app. The Rewards app uses the inherited rule, so it inherits the organization base rule.

An administrator changes the organization base rule to **Don't share by default**. The Rewards app gets the change, so it's shared with no asset. The Accounts library keeps its own rule, so the Home Banking app can still use it.

When the administrator changes the organization base rule back to **Share with organization**, the Rewards app is shared with the organization again. The Accounts library still has its own rule, because changing the organization base rule back doesn't undo the rules that assets have of their own. To make the Accounts library inherit the organization base rule again, select **Use inherited rule** and remove the consumers that you selected for the library.

### Example: The inherited rule plus specific consumers {#add-consumers}

Add a team to the [example organization](#example-org). The Home Banking Solutions team owns the Accounts library and the Home Banking app, and its base rule chooses one consumer, the Home Banking app. The Accounts library uses the inherited rule, so only the Home Banking app can use it, and the Rewards app can't.

The architect wants the Rewards app to use the library without changing the base rule of the team, which also applies to other assets of the team, and without removing access from the Home Banking app. There are two ways to do it in the Accounts library:

* **Choose consumers**: The architect selects **Choose consumers** and selects the Rewards app. Only the Rewards app can use the library. The Home Banking app had access only through the inherited rule, so it loses access and its next publish is blocked.
* **Add specific consumers**: The architect keeps **Use inherited rule**, selects **Add specific consumers**, and adds the Rewards app. The library adds the Rewards app to what it inherits from the team. The Home Banking app can use the library through the inherited rule, the Rewards app can use it as a specific consumer, and no other asset can.

With the inherited rule kept, the architect can later switch the library to **Choose consumers**. The Home Banking app loses access, and the Rewards app keeps it. When the architect keeps the inherited rule again, the Home Banking app's access is restored. If the architect removes the last specific consumer instead, the inherited consumer keeps its access and no other asset gains any.

## Next steps {#next-steps}

To work with sharing rules, refer to:

* [Manage sharing rules](manage-sharing-rules.md): Find the rule that applies to an asset, change the organization base rule, set the rule of an asset, a team, or a portfolio, and delete invalid rules.
* [Restrict sharing safely](restrict-sharing-safely.md): Create the rules that keep your assets working before you change the organization base rule.
* [Sharing rules when you publish, clone, and install](sharing-rules-and-publishing.md): Learn how ODC checks sharing rules when a consumer publishes, when you clone an asset, and when you install from Forge.
* [Troubleshoot sharing rules](troubleshoot-sharing-rules.md): Find out why an asset can't use an element or can't publish.

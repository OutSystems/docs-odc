---
guid: 45c803d1-400d-4788-93be-bd538d4543e3
locale: en-us
summary: A team in OutSystems Developer Cloud (ODC) owns a set of assets and gives members a role that applies to every asset it owns.
figma: https://www.figma.com/design/KpEoUxciqaFLGLlZxo7Hiu/User-management?node-id=4524-10
coverage-type:
  - understand
app_type: mobile apps,reactive web apps
platform-version: odc
audience:
  - Platform administrator
  - Architect
  - Tech lead
  - Developer
tags:
  - Authorization
  - IT Roles
  - IT Teams
  - IT Users
  - Roles
content-type:
  - conceptual
outsystems-tools:
  - odc portal
topic:
  - manage-team-assets-odc
  - manage-team-members-odc
isautopublish: true
---

# Teams and asset ownership

A team in OutSystems Developer Cloud (ODC) is a group of members (IT-users) that owns a set of assets, such as apps, libraries, and agentic apps. As your organization grows, teams help you track who's responsible for each asset, and effectively manage access for the whole group of assets in one place.

Here's how teams work:

* [Create a team](manage-teams.md#create) to group, for example, a product team or a business unit.
* [Add assets](manage-teams.md#add-assets) to the team. An asset belongs to at most one team.
* [Add members](manage-teams.md#add-members) to the team. A user can belong to several teams and holds one role in each team, which can differ from team to team. Each member holds the team's role on every asset the team owns.

![Diagram of two teams with one common member.](images/teams-diag.png "Two Teams, Members, and Assets")

For more information about how permissions from the organization, team, and asset scopes combine, refer to [Effective permissions calculation](../roles.md#effective-permissions-calculation).

## Benefits of teams {#benefits}

Here are some key benefits of using teams to manage asset ownership and access within your ODC organization:

* **Simplified bulk access management:** Add an asset to a team, and every member immediately gets their team role on it, instead of assigning roles one by one. Add a member to a team, and they immediately get the team's role on every asset the team already owns.

    For example, the Home Banking Solutions team owns the Home Banking app, the Accounts Lib library, and the Card Assistant agentic app. Max has the **Tech Lead** role in the team, and Joe and Mary have the **Developer** role. Adding a fourth asset to the team immediately gives all three of them their team role on it, without an asset-by-asset assignment.

* **Flexible access through roles that add up:** Assign a least-privilege role at the organization scope, and grant a member more access through a team role or an asset role instead of raising their organization role for everyone.

    For example, Max holds the **Developer** role at the organization scope. He's also the **Tech Lead** in the Home Banking Solutions team, so he has **Developer** plus **Tech Lead** permissions on the Home Banking app, the Accounts Lib library, and the Card Assistant agentic app. He additionally holds the **Architect** role directly on the Risk Scoring app, which the team doesn't own, so there he has **Developer** plus **Architect**. On any other asset in the organization, he only has his organization-scope **Developer** permissions.

* **Clear ownership across portfolios:** A team can own assets from more than one [portfolio](../../manage-platform-app-lifecycle/portfolios/portfolios-overview.md), so you can see and manage who's responsible for a group of assets regardless of which portfolio each one is in.

## Teams, roles, and sharing rules {#concepts}

Four concepts answer four different questions about an asset. The following table shows the question that each concept answers.

| Concept | Question it answers about an asset |
| --- | --- |
| Teams | Who is responsible for the asset? |
| Organization roles | What can people do with the asset? |
| Sharing rules | Which assets can use the asset's shareable elements? |
| Portfolios | Which requirements and delivery process does the asset follow? |

Roles decide access and sharing rules decide consumption, so team membership grants no consumption rights and a sharing rule grants no role.

A team defines ownership, not visibility. A team doesn't hide assets from anyone.

For more information about the other concepts, refer to [Control element reuse with sharing rules](../../manage-platform-app-lifecycle/sharing-rules/sharing-rules.md), [Roles and permissions for members (IT-users)](../roles.md), and [Asset portfolios](../../manage-platform-app-lifecycle/portfolios/portfolios-overview.md).

## Team base rules and consumers {#sharing-scope}

A team can hold a base rule, and it can be chosen as a consumer. The base rule of a team covers the assets it owns. A team chosen as a consumer lets all of its assets use the shareable elements of a producer.

An asset added to a team, or created in one, inherits the base rule of the team while it uses the inherited rule. If the asset has a rule of its own, the base rule of the team doesn't apply to it. Moving an asset into, out of, or between teams changes the rules it inherits and the permissions granted through team roles. For more information, refer to [Team and portfolio base rules](../../manage-platform-app-lifecycle/sharing-rules/sharing-rules.md#team-portfolio-rules).

## Related resources {#related}

* [Grant and revoke user roles](../grant-and-revoke-user-roles.md)
* [Control element reuse with sharing rules](../../manage-platform-app-lifecycle/sharing-rules/sharing-rules.md)

---
helpids: 30493, 30704
summary: OutSystems Developer Cloud (ODC) member roles assign cumulative permissions at the organization, team, and asset scopes, with built-in and custom roles.
locale: en-us
guid: 766ab743-31f2-4f58-ad91-a4cd0db8ab93
app_type: mobile apps,reactive web apps
figma: https://www.figma.com/design/KpEoUxciqaFLGLlZxo7Hiu/User-management?node-id=4576-261&p=f&t=aGWvbdZBABAdUhs1-0
platform-version: odc
tags:
  - Authorization
  - IT Roles
  - IT Teams
  - IT Users
  - Roles
  - Security
audience:
  - Architect
  - Developer
  - Platform administrator
  - Tech lead
outsystems-tools:
  - odc studio
  - odc portal
coverage-type:
  - remember
  - understand
  - apply
topic:
  - create-a-team
  - create-custom-member-role-odc
  - organizational-roles-overview
  - permission-precedence-odc
isautopublish: true
---

# Roles and permissions for members (IT-users)

This article covers permissions for [members (IT-users)](intro.md#members-it-users) who build and manage apps in ODC. For information about end-user roles, refer to [Secure your app with end-user roles](secure-app-with-roles.md).

In ODC, you control what your members (IT-users) can do by assigning them roles. A role is a set of permissions that you can grant at the **organization**, **team**, and **asset** [scopes](intro.md#organization-app-stage-and-app-scope).

ODC allows implementing user access control policies on these domains:

* Organization management
* User and access management
* Support
* Subscriptions
* Portfolio management
* Asset management
* Analyze
* Connection management
* Release management
* Monitoring
* Configuration management
* End-user management
* Maintenance
* Forge
* App Conversion

## Effective permissions calculation { #effective-permissions-calculation }

To understand how ODC calculates permissions for members (IT-users), consider the following:

* Permissions are applied to a role at the **organization** or **stage** [scope](intro.md#organization-app-stage-and-app-scope).

* You can assign a user with one role for the **organization** scope, one role for each **team**, and one role for each **asset**.

* You can add a member to several [teams](it-users/teams.md) with different roles. Adding a user to a team gives them the team's role on every asset the team owns.

A user's total permissions are the sum of all roles assigned to them at the **organization**, **team**, and **asset** [scopes](intro.md#organization-app-stage-and-app-scope).

![Diagram illustrating scopes for permission and role assignment, including organization, stage, team, and asset scopes](images/role-permission-diag.png "Scopes for roles and permissions")

The fundamental rule is that permissions are cumulative. A role assigned at the team or asset scopes adds to the permissions granted at the organization scope. A team-level or asset-level role can grant additional permissions for an asset, but it can't revoke permissions a user already has from an organization-level role.

<div class="info" markdown="1">

An organization-only permission, such as **Manage users**, has no effect when granted through a team or asset role.

</div>

### Permission scenarios

Here's how this principle works in practice.

#### Scenario 1: A more permissive role is assigned at the app level

A user has a general role for the organization but needs elevated permissions for one app:

* Organization Role: Developer.
* App Role: Administrator.
* Result: The user has Developer permissions across the organization. For the specific app where they're an Administrator, they gain the additional permissions of that role. For example, they can now manage that app's configurations in Production stage, a permission the Developer role doesn't have.

#### Scenario 2: A less permissive role is assigned at the app level

A user has a high-level role for the organization, and a more restrictive role is assigned for one app:

* Organization Role: **Administrator**.
* App Role: **Developer**.
* Result: The organization-level permissions prevail. Since app-level roles can't remove permissions, the user remains an Administrator for the entire organization, including the specific app. The Developer role at the app level has no effect.

#### Scenario 3: A more permissive role is assigned at the team level

A user has a general role for the organization and is also a member of a team with a more permissive role:

* Organization Role: Developer.
* Team Role: Administrator.
* Result: The user has Developer permissions across the organization. On every asset the team owns, they gain the additional permissions of the Administrator role.

## Types of roles for members (IT-users) {#types-of-roles}

ODC provides two types of roles for members (IT-users), built-in roles, and custom roles.

<div class="info" markdown="1">

For details on how to assign or remove roles for members, refer to [Grant and revoke user roles](grant-and-revoke-user-roles.md#grant-roles-to-members).

</div>

### Built-in roles

ODC includes two built-in organization roles:

| Role | Description |
| ---------------- | --------------------------------------------------------------------------------------------- |
| Administrator | Full access to all platform features, including user management, deployment, and configuration. |
| Developer | Access to the ODC Portal and ODC Studio to build and manage apps, and to open apps and view their details. Can invite new users and grant end-user roles, but only for the **Development** stage. |

In a multi-portfolio organization, built-in roles behave differently. For more information, refer to [User management with multiple portfolios](../manage-platform-app-lifecycle/portfolios/portfolios-user-management.md).

You can't delete or modify built-in roles, but you can duplicate them to create custom roles.

To see the full list of permissions for the **Admin** or **Developer** role, in the ODC Portal, go to **Management** > **Govern** > **Organization roles**, and then click **Admin** or **Developer**. Both roles display the **Built-in role** label.

### Custom roles {#custom-roles}

You can create custom roles to tailor permissions to your organization's needs. Custom roles let you select specific [permissions](#permissions-registry) and apply them at **organization** or **stage** [scope](intro.md#organization-app-stage-and-app-scope). After creating a custom role, you need to assign it to users either at **organization scope**, or to specific **teams** or **assets**. In a multi-portfolio organization, you assign custom roles per portfolio. For more information, refer to [User management with multiple portfolios](../manage-platform-app-lifecycle/portfolios/portfolios-user-management.md). For more details on creating custom roles and assigning roles to users, refer to [Create custom roles for members](#create-custom-roles-for-it-users) and [Grant or revoke roles to members](grant-and-revoke-user-roles.md#grant-roles-to-members).

For more details about recommended custom roles, refer to [Recommended custom roles for members (IT-users)](#recommended-custom-roles).

## Create custom roles for members (IT-users) {#create-custom-roles-for-it-users}

To create a custom role for members, follow these steps:

1. In the ODC Portal, go to **Management** > **Govern** > **Organization roles**.
1. Click **Create role**.
1. Enter a name for the role.
1. Select the permissions you want to assign. You may limit some [permissions](#permissions-registry) to specific stages if needed.  
1. Click **Create** to save the role.

## ODC permissions {#permissions-registry}

The following table lists the permissions you can assign to custom roles. For more details on **organization** (global) and **asset** scope, refer to [Organization, stage, asset, and team scope](intro.md#organization-app-stage-and-app-scope).

<div class="info" markdown="1">

Some permissions are automatically inherited by others to ensure consistent behavior and prevent errors. When you configure custom roles in the ODC Portal, selecting a permission may automatically select additional related permissions due to these dependencies.

</div>

| Category | Permission Name | Purpose | Scope |
| --------------------------- | ------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------- |
| Asset management | Open | Users can open assets. | Organization <br/> Team <br/> Asset |
| Asset management | Create | Users can create new assets. | Organization |
| Asset management | Debug | Users can view, open and debug assets. | Organization <br/> Team <br/> Asset |
| Asset management | Change | Users can view, open, debug and publish assets. | Organization <br/> Team <br/> Asset |
| Asset management | Delete | Users can delete assets. | Organization <br/> Team <br/> Asset |
| Asset management | **Share elements** | Users can manage the sharing rules over all shareable elements of assets. | Organization <br/> Asset |
| Mentor | Use | Users can use Mentor to generate or edit assets. | Organization |
| Mentor | Access chat history | Users can access and export the Mentor prompts of all developers in the organization, including attached files. | Organization |
| Portfolio management | Manage portfolio | Users can rename a portfolio and reorder its stages. | Organization |
| Portfolio management | Manage stage | Users can rename a stage within a portfolio. Necessary to configure self-hosted stages. | Organization |
| Portfolio management | View stage | Users can view a given stage. | Organization |
| Release management | Deploy assets | Users can initiate asset deployments to a specified stage and undeploy from the production stage. | Organization <br/> Team <br/> Asset |
| Release management | Release | Users can release an asset, assign a version number (1.0.0), and add release notes. | Organization <br/> Team <br/> Asset |
| Release management | Upload to stores | Users can upload a mobile package to an app store. | Organization <br/> Team <br/> Asset |
| Monitoring | Access asset logs and traces | Users can view asset logs and traces in a given stage. | Organization <br/> Team <br/> Asset |
| Monitoring | Access user information | Users can view user information connected to a given log or activity. | Organization <br/> Team <br/> Asset |
| Analyze | Manage code quality findings | Users can comment and change the status of code quality findings. | Organization <br/> Team <br/> Asset |
| Analyze | View code quality findings | Users can view code quality findings in apps they have permissions to open. | Organization <br/> Team <br/> Asset |
| Analyze | View evaluations | Users can view runs, results, and reports for evaluations in the Development stage. | Organization |
| Analyze | Manage evaluations | Users can create, configure, and run evaluations in the Development stage. | Organization |
| Configuration management | View configurations | Users can view all configurations listed below in this table for selected stages. | Organization <br/> Team <br/> Asset |
| Configuration management | Edit asset configurations | Users can change app, library, or knowledge base configurations in a given stage. | Organization <br/> Team <br/> Asset |
| Configuration management | Configure connections | Users can edit connection and AI models configurations in a given stage. | Organization |
| Configuration management | Manage domains | Users can create, edit, and delete stage level domains for end-user access. | Organization |
| Configuration management | Manage email configurations | Users can create, edit, and delete SMTP emails. | Organization |
| Configuration management | Manage CSP | Users can create, edit, and delete CSP (Content Security Policy) rules at each stage. | Organization |
| Configuration management | Manage certificates | Users can create, edit, and delete certificates in a given stage. | Organization |
| Configuration management | Manage app analytics stream | Users can view, create, edit, and delete streams. | Organization |
| Configuration management | Manage IP filters | Users can create, edit and delete IP rules and assign to applications. | Organization |
| Configuration management | Manage private gateways | Users can activate and deactivate private gateways and renew a gateway's access token. | Organization |
| Configuration management | Manage agent guardrails | Users can configure agent guardrails to be applied to agent elements. | Organization |
| Connection management | Create | Users can create connections and add AI models. | Organization |
| Connection management | Change | Users can edit connections and AI models. | Organization |
| Connection management | Delete | Users can delete connections and AI models. | Organization |
| User and access management | View members | Users can view users with organization roles. | Organization |
| User and access management | Manage users | View, activate, deactivate, and delete other organization members and end-users. | Organization |
| User and access management | Manage member access | Users can invite organization members and grant or revoke organization roles. | Organization |
| User and access management | Manage organization roles | Users can create, edit, and delete organization roles. | Organization |
| User and access management | Manage teams | Users can create, edit, and delete teams, set asset ownership for a team, and assign users and their org roles to team assets. | Organization |
| User and access management | Manage authentication | Users can view and manage the authentication providers to access the organization and apps. | Organization |
| User and access management | Manage API clients | Users can manage API Clients, create, suspend, delete, change permissions, and rotate secrets.  <br/>**Note:** This permission allows users to create API clients that can modify their own permissions. | Organization |
| End-user management | View end-users | Users can view users with end-user roles. | Organization <br/> Team <br/> Asset |
| End-user management | Manage end-user access | Users can invite users and grant or revoke end-user roles. | Organization <br/> Team <br/> Asset |
| End-user management | Manage end-user groups | Users can view, create, edit, and delete end-user groups and group mappings. | Organization |
| Organization management | Manage organization | Users can edit the organization domain as well as the organization display name. | Organization |
| Organization management | View audit trail | Users can view the audit trails. | Organization |
| Organization management | Manage audit trail stream | Users can view, create, edit, and delete audit trail streams. | Organization |
| Organization management | Manage O11 infrastructures | Provides users access to the OutSystems 11 infrastructures, to enable data and logic interoperability, and app conversions. | Organization |
| Forge | Install/Update assets | Users can install or update assets from Forge. | Organization |
| Forge | Submit/Edit assets | Users can submit assets to Forge and edit them. | Organization |
| Support | Open support cases | Users can open and view their support cases. | Organization |
| Support | View all support cases | Users can view all the organization's support cases. | Organization |
| Subscriptions | Manage subscription | Users can manage their subscription's internal user email domains. | Organization |
| Subscriptions | View subscription | Users can view the organization's subscription information. | Organization |
| Maintenance | View platform updates | Users can view the list of asset and platform updates. | Organization <br/> Team <br/> Asset |
| Maintenance | Manage platform updates | Users can manage the scheduling of updates. | Organization |

### Manage teams permission {#manage-teams}

The **Manage teams** permission applies to every team in the organization. You can't scope it to one team. A team role can't grant **Manage teams**: grant it through an organization role.

You don't need the **Manage teams** permission to add an asset that you created, and that has no team, to a team you belong to. For more information, refer to [Add assets to a team](it-users/manage-teams.md#add-assets).

### Share elements permission {#share-elements}

The **Share elements** permission lets a user manage the sharing rules that decide which assets can use the shareable elements of other assets. The permission works as follows:

* The **Share elements** permission is granted per portfolio, at organization scope (for the portfolios the role covers) or at asset scope (for one asset). Changing the rules of an asset needs it over that asset. Changing the rules of a team, a portfolio, or the organization needs it at organization scope.
* It doesn't grant **Open**. A user needs the **Open** permission to open an asset.
* The built-in Administrator role has it.
* If you remove it from a role, the sharing rules that users already created stay in place.

For more information, refer to [Control element reuse with sharing rules](../manage-platform-app-lifecycle/sharing-rules/sharing-rules.md).

## Recommended custom roles for members (IT-users) {#recommended-custom-roles}

As a general guideline, you can create these custom roles based on the scope to use when assigning roles to a member:

* **Team or asset scope**: Basic Developer, Tech Lead.
* **Organization scope**: Basic Member, Architect, Tenant Admin.

In this reference model, the **Architect** role owns and manages the asset lifecycle, including creating, deleting, and installing assets from Forge, and managing releases. The **Tenant Admin** role focuses on global infrastructure configurations, not on asset or release management. If a user needs both sets of permissions, assign the built-in **Admin** role, which combines all capabilities.  

This approach supports a DevOps-oriented model, where delivery teams (**Tech Lead** + **Developers**) have full ownership of their assigned assets (and only theirs). [Teams](it-users/teams.md) are the recommended way to implement this model, giving every member their role across the whole set of assets without assigning roles asset by asset.

The following table outlines the permissions you can configure for each of these recommended custom roles:

| Category | Basic Developer | Tech Lead | Basic | Architect | Tenant Admin |
| ---------------------------------------- | --------------------------------------------------- | -------------------------------------------------------- | ------------------------- | --------------------------------------------------- | ----------------------------------------------------- |
| Asset management | Change assets | Change assets | Not allowed | Create and delete assets | Not allowed |
| Stage visibility | View all stages | View all stages | View Development Stage | View all stages | View all stages |
| Release management | Release Assets<br/>Deploy to Development | Release Assets<br/>Deploy to all stages | Not allowed | Release Assets<br/>Deploy to all stages | Not allowed |
| Monitoring | Monitor all stages | Monitor all stages<br/>View security vulnerabilities | Not allowed | Monitor all stages<br/>View security vulnerabilities | Monitor all stages<br/>View security vulnerabilities |
| Analyze | View <br/>Code Quality findings | Edit <br/>Code Quality finding | Not allowed | Edit <br/>Code Quality finding | Edit <br/>Code Quality finding |
| Configuration <br/>Connection management | Apply app configurations <br/>in Development | Apply app configurations <br/>in all stages<br/>Configure external entities | Not allowed | View app configurations <br/>in all stages<br/>Configure external entities | Apply infra configurations in all stages<br/>Create and delete connections <br/>Manage API Clients |
| User management | View end users | Manage <br/>end-user access and groups | Not allowed | View organization users | Manage users and organization roles<br/>Manage authentication providers |
| Forge access | Not allowed | Submit assets | Not allowed | Install and submit assets | Not allowed |
| Support | Open support cases | Open support cases | Not allowed | Open and view <br/>all support cases | Open and view <br/>all support cases |
| Subscriptions | Not allowed | Not allowed | Not allowed | Not allowed | Allowed |

## Related resources

* [Managing authorization and authentication for members (IT-users)](it-users/intro.md)
* [Create, activate, deactivate, and delete users](create-deactivate-and-delete-users.md)
* [Grant or revoke roles to members](grant-and-revoke-user-roles.md#grant-roles-to-members)
* [Best practices for user governance](best-practices-user-management.md)
* [User management with multiple portfolios](../manage-platform-app-lifecycle/portfolios/portfolios-user-management.md)
* [Role-based security](https://learn.outsystems.com/training/journeys/role-based-security-575) online course
* [Managing authorization and authentication for end-users](end-users/intro.md)
* [User management](intro.md)

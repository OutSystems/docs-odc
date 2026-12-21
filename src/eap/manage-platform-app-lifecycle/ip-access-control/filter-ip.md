---
summary: OutSystems Developer Cloud (ODC) IP filters let you restrict app access by stage using Allowlist or Denylist rules in the ODC Portal.
tags:
  - Agentic
  - Authorization
  - Deploy
  - Groups
  - IP Filters
  - Infrastructure
  - Security
locale: en-us
guid: 269db566-d03b-49ae-84d8-c4aa181d8a88
app_type: mobile apps, reactive web apps
figma: https://www.figma.com/file/AOyPMm22N6JFaAYeejDoge/Configuration-management?type=design&node-id=3438%3A734&mode=design&t=DiHUqvfiUZQzsSzD-1
platform-version: odc
audience:
  - Platform administrator
outsystems-tools:
  - odc portal
coverage-type:
  - understand
  - apply
topic:
  - manage-app-level-filters
  - ip-filter-groups
  - manage-ip-filter-groups
  - self-hosted-ip-filtering
isautopublish: true
---

# Manage IP filters

<div class="info" markdown="1">

IP filters require an add-on [subscription](../subscription-console.md). Contact your OutSystems account team for more information.

</div>

This article is intended for administrators who need to control network access to their apps in ODC. Administrators can enhance security by creating and managing IP filter groups and defining access rules for each stage to specify which IP addresses are allowed. In a multi-portfolio organization, IP filter rules are applied per stage within a portfolio. For more information, refer to [Configuration management with multiple portfolios](../portfolios/portfolios-configurations.md). IP filters in ODC don't restrict access to the ODC Portal itself. They only apply to deployed assets such as apps, agentic apps, workflows, custom code executions, and REST API calls between apps.

On OutSystems-hosted stages, you can manage IP-based access control directly from the ODC Portal. For self-hosted stages, skip to [IP filtering on self-hosted stages](#sh-ip-filtering).
For more information about ODC's built-in security, refer to [Security of OutSystems Developer Cloud](../../security/security.md).

## Prerequisites {#prerequisites}

* A subscription to Sentry for ODC. Contact your account manager for provisioning.  

* **View configurations** and **Manage IP Restrictions** permissions.  

## Control access with IP filters {#control-access-with-ip-filters}

ODC provides a method to manage network access to your apps through IP filters, enhancing security. This system revolves around **IP filter groups**, logical containers for access policies. Within these groups, you define rules, specifying the IP addresses permitted or blocked from accessing your apps. Each IP filter group can contain up to 20 rules, and each rule can contain up to 20 IP address entries.

<div class="info" markdown="1">

You can also create, update, and delete IP filter groups and their rules programmatically using the [Environment Configurations API](../../reference/apis/env-config-v1.md).

</div>

A use case includes:

* Restricting access to internal apps.

If your apps contain sensitive company data, you can use IP filters to ensure they're only accessible from your internal network.

An example includes:

* Limiting access to an employee database to only office IP addresses.

ODC automatically generates a **default IP filter group** for each stage. Administrators can change the access control method of this pre-defined group at any time. Apps are automatically associated with each stage's default group when you create them. For more specific control, administrators can create **IP filter groups**. These customizable groups enforce tailored access policies for designated app sets.

When configuring an IP filter group, you must select its access control method:

* **Allowlist**, where all traffic is denied unless specifically permitted by a rule.

* **Denylist**, where all traffic is allowed unless explicitly denied by a rule.

IP filter groups and their rules are stage-specific, operating independently for each app stage. Administrators can associate an app with only one IP filter group per stage. For operational flexibility, administrators can enable or disable individual IP filter rules within a group through rule activation without requiring deletion.

End users whose IP address is blocked by an active filter rule receive a **403 Forbidden** response and the screen displays `RBAC: access denied` when attempting to access the application.

<div class="info" markdown="1">

In environments with both IPv4 and IPv6 (dual-stack networks), IP filters need extra care. Modern operating systems and browsers prefer IPv6 when it is available. If a client has both IPv4 and IPv6 connectivity, it connects using IPv6. It doesn't use IPv4 for that connection. Only the IPv6 address is evaluated by the IP filter, so IPv4 rules aren't tested. When you configure Allowlists or Denylists, add both IPv4 and IPv6 addresses for each client or network you want to control. That way you maintain full access control and avoid unexpected behavior.

</div>

A use case includes:

* Partner access to Production (Allowlist).

To secure a Production app for specific partners, create a user-defined IP filter group using the **Allowlist** method. Then, add rules specifying the IP addresses of your trusted partners. Only traffic from these IPs is permitted in the production environment.

An example includes:

* For the Production stage, an IP filter group uses an **Allowlist**. Rules within it allow access from partner IPs: `203.0.113.0/24` (Partner A), `198.51.100.10` (Partner B), and `2001:DB8:0002::/48` (Partner C). The system blocks all other IPs. The Development stage for the same app can have a different IP filter group and access control method, demonstrating the **stage-specific** nature of the configuration.

### IP filtering for agentic apps {#agentic-apps}

An AI agent has no endpoint of its own that's reachable from the public internet. A request reaches an agent through the app, workflow, or platform API that consumes it, and the IP filter applies at that entry point. A request that an active filter rule blocks never reaches the agent.

### Associate apps with IP filter groups before deployment {#associate-apps-ip-filter-groups}

To ensure consistent security from deployment, associate an app with a specific IP filter group for a given stage. You can do so even if the app hasn't been deployed to that stage yet. This approach guarantees that the system applies the correct IP filter rules to the app immediately upon deployment. It prevents any brief period in which the app is exposed to default or incorrect rules.

<div class="info" markdown="1">

This pre-deployment association isn't available for agentic apps. Agentic apps are always associated with the stage's default IP filter group. You control their IP filtering through the default group's rules, not by assigning them to a specific group.

</div>

## Create an IP filter group {#create-ip-filter-group}

Follow these steps to create an IP filter group:

1. Go to the ODC Portal.  

1. Go to **Management** > **Configure** > **IP filters**.  
1. Select the stage.

1. Click **Create group**.

1. Enter the following:  

    * **Name**: A unique name for the group.  

    * **Description** (Optional).  

    * **Access control method**:  

        * Allowlist  
        * Denylist

![ODC Portal interface for creating an IP filter group with options for name, description, and access control method.](images/create-filter-group-pl.png "Create IP Filter Group")

### Add rules to a group {#add-rules-to-group}

Follow these steps to add rules to a group:

1. Select the IP filter group.

1. Click **Edit**.

1. In the **Group configuration** section, click the **Rules** tab.

1. Click **Add allow rule** if the access control method is Allowlist, or **Add deny rule** if the access control method is Denylist.

1. Enter the following:  

    * **Name**: A name for the rule.  

    * **IP addresses**: Enter up to 20 IPv4 or IPv6 addresses or ranges.

   <div class="info" markdown="1">

   When adding IP addresses to a rule, include both the IPv4 and IPv6 addresses for each client or network you want to control. Modern systems typically prefer IPv6 connections when available, so an IPv4-only rule can fail to provide the expected access control if the client connects via IPv6.

   </div>

1. Click **Add**.

1. Click **Done**.

1. In the **Group configuration** section, click the **Apps** tab.

1. Select **Manage apps** and add apps to the group and apply rules. Since an app can only belong to one group at a time, adding apps to this IP filter group removes them from their current group. Agentic apps aren't available to add here, because they remain in the stage's default group at all times.

1. Click **Done**.

![ODC Portal interface for adding an allow rule to an IP filter group, including fields for rule name and IP addresses.](images/add-rule-pl.png "Add Allow Rule")

## Manage IP filter groups and rules {#manage-ip-filter-groups}

You can manage IP filter groups and the rules. For IP filter groups, you have the flexibility to:

* **Manage apps:** Add or remove apps associated with a specific IP filter group. This doesn't apply to agentic apps, which stay in the stage's default group.

* **Edit group details:** Modify the group's name and description. Note that administrators can't change the access control method (Allowlist/Denylist) after creating the group.  

* **Edit or delete rules:** Modify existing rules within a group or remove them entirely.  

* **Copy groups:** Duplicate a user-created IP filter group to another stage, including associated apps, rules, or both.  

* **Delete groups:** Remove user-created IP filter groups when they're no longer needed.

## IP filtering in self-hosted stages {#sh-ip-filtering}

For self-hosted stages, IP-based access control isn't managed through the ODC Portal. Inbound traffic reaches your apps through a customer-managed load balancer and ingress layer. You can apply access restrictions at those layers. For example, use load balancer rules, cluster network policies, or firewall and security group settings upstream of the cluster. The right approach depends on your network architecture and where you need enforcement in the traffic path.

For an overview of inbound traffic to self-hosted stages, refer to the [inbound traffic configuration guide](../self-hosted/sh-domain-config.md). For network requirements, refer to [network requirements](../self-hosted/sh-install-reqs.md#network-reqs).

## Related resources {#related-resources}

For more information about restricting access to the ODC Portal, Studio, and Platform APIs themselves (rather than end-user apps), refer to [Understand IP restrictions](understand-ip-restrictions.md).

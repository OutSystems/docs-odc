---
summary: Learn about platform-level IP restrictions and application-level IP filters in ODC, when to use each, and how they work together.
tags:
  - Infrastructure
  - IP Filters
  - Platform Server
  - Security
locale: en-us
guid: 5d325531-5fdd-46b9-a581-7ce07b80e7b2
app_type: mobile apps, reactive web apps
platform-version: odc
figma: null
audience:
  - Platform administrator
outsystems-tools:
  - odc portal
coverage-type:
  - understand
topic:
  - ip-filter-layers-scope
isautopublish: true
---

# IP restrictions {#ip-filters}

IP restrictions in ODC restrict access based on network location, protecting both your development infrastructure and your deployed apps from external attacks. You can configure IP restrictions at two distinct layers, the platform layer (who can access ODC itself) and the application layer (who can access your deployed apps). Together, they provide security that ensures only authorized networks can reach your development infrastructure and deployed apps.

## Layers of IP control {#layers-of-ip-control}

IP restrictions operate at two independent layers, each with its own configuration, rules, and scope. Platform-level IP restrictions protect your management infrastructure (ODC Portal, ODC Studio, and Platform APIs), while application-level IP filters protect your deployed apps.

### Platform-level IP restrictions {#platform-level-ip-filters}

Platform-level IP restrictions restrict access to the ODC Platform itself, protecting all inbound connections to your development infrastructure and administrative tools.

* **Who it protects:** Your ODC platform and development infrastructure from external attacks.

* **What it secures:** All inbound connections to the ODC platform management layer including the ODC Portal, ODC Studio, Platform APIs, MCP client connections, and external integrations. Private Gateway connections are self-hosted and aren't restricted by platform-level IP restrictions.

* **When you use it:** You want to ensure all development, administrative, and integration activity occurs only from your corporate network or approved VPN.

### Application-level IP filters {#application-level-ip-filters}

Application-level IP filters restrict access to your deployed apps and APIs, including the apps and workflows your end users access.

* **Who it protects:** Your applications from external attacks and unauthorized access.

* **What it secures:** Deployed apps, agents, workflows, and custom code executions.

* **When you use it:** You want to limit access to specific apps based on stage (Development, Testing, Production).

## Key differences {#key-differences}

This table shows how platform-level IP restrictions and application-level IP filters differ.

| | Platform-level IP restrictions | Application-level IP filters |
| --- | --- | --- |
| **Protects** | ODC Portal, ODC Studio, Platform APIs, and external connections | Deployed apps and workflows |
| **Configured by** | Platform administrator | Platform administrator |
| **Scope** | Organization-wide | Per app and per stage |
| **Rule count** | Single configurable group | Multiple groups per stage |
| **Access method** | Allowlist or Denylist for all platform resources | Allowlist or Denylist per group |
| **Requires subscription** | Sentry subscription (add-on) | Sentry subscription (add-on) |

## Common scenarios {#common-scenarios}

The following scenarios show how to apply IP restrictions to common organizational needs.

### Restrict who can develop and deploy {#scenario-1-restrict-who-can-develop-and-deploy}

You only want developers in your office or corporate VPN to access ODC Studio and the ODC Portal.

* Use platform-level IP restrictions to restrict ODC Portal, ODC Studio, and Platform APIs to your corporate IP ranges.

* Platform-level IP restrictions apply organization-wide, automatically protecting all developers and administrators

### Limit end-user app access by location {#scenario-2-limit-end-user-app-access-by-location}

You have a payroll app that must be accessible only from your office.

* Use application-level IP filters to restrict that specific app to office IP addresses.

* This is independent of who can access ODC itself. Developers can work remotely while the app remains restricted.

### Multi-layer protection {#scenario-3-multi-layer-protection}

You want both layers protected.

* Use platform-level IP restrictions to ensure developers and administrators can only work from secure locations, and prevent credential stuffing attacks on your ODC platform.

* Use application-level IP filters to further restrict specific sensitive apps (such as payroll or HR systems) to office-only access.

* Use application-level IP filters to hide development and staging apps from the public internet, while keeping production apps publicly accessible.

This provides defense in depth. If a user's login credentials are compromised, both platform-level IP restrictions and application-level IP filters block unauthorized access.

## Related resources {#related-resources}

Refer to the following documentation to learn more about IP restrictions and implement them.

### Platform-level IP restrictions {#related-platform-level-ip-filters}

The following resources cover platform-level IP restriction configuration and management.

* [Understand IP restrictions](understand-ip-restrictions.md): Learn how platform-level IP restrictions work.

* [Plan your IP restrictions](plan-ip-restrictions.md): Assess your needs and plan your approach.

* [Restrict platform access to your organization](restrict-ip-restrictions.md): Step-by-step for implementation

* [IP restrictions reference](reference-ip-restrictions.md): Technical specifications and CIDR notation
* [Troubleshooting IP restrictions](troubleshoot-ip-restrictions.md): Resolve issues and lockouts.

### Application-level IP filters {#related-application-level-ip-filters}

The following resource covers application-level IP filter configuration for your deployed apps.

* [Manage IP filters](filter-ip.md): Restrict access to your deployed apps by stage.

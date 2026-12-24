---
summary: Learn how IP restrictions protect your ODC Portal, Studio, and Platform APIs from unauthorized access and security threats.
tags:
  - Authorization
  - IP Filters
  - Security
locale: en-us
guid: ef57e6e9-a3ec-4f9b-95be-ca192daf6960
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
  - ip-filter-strategy
  - why-ip-filters-matter
isautopublish: true
---

# Understand IP restrictions {#understand-ip-filters}

IP restrictions restrict access to your ODC platform based on the network location (IP address) of the user or system trying to connect. Unlike IP filters for your end-user apps, they protect the management layer, that is, your ODC Portal, ODC Studio, Platform APIs, and external connections.

IP restrictions work with your existing authentication (username/password, SSO, and other authentication methods). Users must have both valid credentials and connect from an approved IP address to access the platform. If either requirement isn't met, access is denied. Configuration changes for both platform-level IP restrictions and application-level IP filters take effect immediately, typically within seconds.

## Why IP restrictions matter {#why-ip-filters-matter}

Your apps can be secured with IP restrictions, but without platform-level IP restrictions, the tools and infrastructure used to build and deploy those apps remain exposed. This creates a security gap where:

* Platform users can access sensitive environments from unsecured networks (public Wi-Fi, home networks).

* Attackers can attempt credential-based attacks against your portal and APIs, even if your apps are protected.

* You can't meet compliance requirements that mandate internally-only access.

IP restrictions prevent this gap by enforcing network restrictions at the platform layer.

## How IP restrictions work {#how-ip-filters-work}

When you apply IP restrictions to ODC Portal access, the same restrictions automatically apply to ODC Studio because ODC Studio authenticates through the ODC Portal. Platform APIs are filtered separately because API clients (systems and integrations) often originate from different IP ranges than ODC Portal and ODC Studio users.

You can apply IP restrictions to the following platform components and connections:

* **ODC Portal:** The web interface where admins manage apps, configurations, and deployments.

* **ODC Studio:** The development environment where developers build apps (authenticates through the Portal).

* **Platform APIs:** System-to-system integrations and automation that call ODC programmatically.

* **MCP connections:** Connections from Model Context Protocol clients and external tools

* **External database connections:** Connections to external databases and data sources

## IP rules and default actions {#configuring-ip-rules-and-default-actions}

IP restrictions work with a default action setting and individual rules:

* **Default action**: The behavior when no rule matches an incoming request. You can choose from the following options:

    * **Deny all (recommended)**: Only explicitly allowed IPs can access. More secure but requires planning.

    * **Allow all**: All IPs can access unless explicitly blocked. More flexible but less restrictive.

* **Individual rules**: Create allow or deny rules for specific IP ranges. Rules are evaluated in order from top to bottom, so the first matching rule takes effect. For example, if you set the default action to Deny all, you create individual allow rules for each trusted IP range. Conversely, with Allow all as the default, you create deny rules for untrusted ranges. Rule order is important because if an earlier rule matches an incoming request, later rules for the same IP aren't evaluated.

## When to use allowlist versus denylist {#when-to-use-allowlist-versus-denylist}

Choose the strategy that fits your security posture and network visibility:

### Allowlist (recommended for most cases) {#allowlist-recommended-for-most-cases}

Use allowlist when you have a known set of corporate networks or VPNs from which all development activity originates.

* **Benefit:** Highest security. Only explicitly trusted IPs can access the platform.

* **Example:** Only allow access from your corporate office (192.0.2.0/24) and corporate VPN (203.0.113.0/25).

### Denylist {#denylist}

Use denylist when you know which specific networks or IP ranges pose a threat, but you can't maintain a comprehensive allowlist.

* **Benefit:** Flexible. Allows most traffic while blocking known bad actors.

* **Example:** Block traffic from known malicious regions or compromised data center IP ranges.

**Recommendation:** Start with an allowlist. It requires more planning but provides stronger security.

## Related resources {#related-resources}

Refer to the following resources to implement IP restrictions and maintain compliance:

* [Plan your IP restrictions](plan-ip-restrictions.md): Assess your needs before implementing.

* [Restrict platform access to your organization](restrict-ip-restrictions.md): Step-by-step for platform-level implementation

* [IP restrictions reference](reference-ip-restrictions.md): Technical reference for IP formats and CIDR notation

* [Troubleshooting IP restrictions](troubleshoot-ip-restrictions.md): Diagnose and resolve common issues.

**Next step:** To plan your implementation, refer to [Plan your IP restrictions](plan-ip-restrictions.md).

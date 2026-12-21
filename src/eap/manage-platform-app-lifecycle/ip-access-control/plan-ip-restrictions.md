---
summary: OutSystems Developer Cloud (ODC) IP restriction planning helps you choose allowlist or denylist rules and protect platform or app access.
tags:
  - Infrastructure
  - IP Filters
  - Security
locale: en-us
guid: 31f2dec0-ea51-4a59-aedf-10914f6f2f9a
app_type: mobile apps, reactive web apps
platform-version: odc
figma: null
audience:
  - Architect
  - Platform administrator
outsystems-tools:
  - odc portal
coverage-type:
  - understand
  - apply
  - evaluate
topic:
  - allowlist-versus-denylist
  - plan-ip-filter-implementation
isautopublish: true
---

# Plan your IP restrictions {#plan-your-ip-filters}

Before implementing IP restrictions, determine whether they align with your organization's security and compliance needs, and plan your approach.

## When to implement IP restrictions {#when-to-implement-ip-filters}

Your organization needs IP restrictions if:

* You have a regulatory or internal security requirement to reduce attack surfaces.

* Your development team works from distributed locations and you want to enforce secure network requirements.

* You're protecting sensitive apps and want defense-in-depth security.

* You need to demonstrate access controls to compliance auditors.

## Why implement IP restrictions {#why-implement-ip-filters}

IP restrictions provide the following security, compliance, and operational benefits:

**Security:** Reduces attack surface, enforces location-based access, adds defense-in-depth protection.

**Compliance:** Demonstrates controls to auditors, meets regulatory mandates, and provides an audit trail.

**Operations:** Prevents accidental exposure to public internet, reduces support burden from compromised accounts.

For a deeper understanding of how IP restrictions protect your platform, refer to [Understand IP restrictions](understand-ip-restrictions.md).

## Planning before you implement {#planning-before-you-implement}

Before configuring IP restrictions, gather the following information and decide on your restriction strategy and scope.

### Assess your network landscape {#assess-your-network-landscape}

Document your current network infrastructure:

* **Corporate networks:** What are your office IP ranges (in CIDR notation)?

* **VPN infrastructure:** What IP ranges does your corporate VPN use?

* **API clients:** What systems call ODC Platform APIs? What are their IP ranges?

* **Remote workers:** Do remote employees use corporate VPN, or do they connect from personal networks?

* **Backup connectivity:** Are there failover or disaster recovery networks that need access?

### Choose your strategy {#choose-your-strategy}

Choose between allowlist and denylist approaches:

* **Allowlist (recommended):** Only specified IPs can access. This approach is more secure but requires planning.

* **Denylist:** Only specified IPs are blocked. This approach is more flexible but less restrictive.

For more information about platform-level strategies, refer to [Understand IP restrictions](understand-ip-restrictions.md).

### Decide scope {#decide-scope}

Choose which layers need protection:

* **Platform-level IP restrictions only:** Restrict ODC Portal, Studio, and Platform APIs. Use this when you want to protect your development infrastructure from public internet.

* **Application-level IP filters only:** Restrict specific deployed apps. Use when only certain apps contain sensitive data or have compliance requirements.

* **Both layers:** Implement defense in depth. Platform-level IP restrictions protect your development infrastructure; application-level IP filters add protection for sensitive customer-facing apps.

## Next step {#next-step}

To implement IP restrictions, refer to [Restrict platform access to your organization](restrict-ip-restrictions.md).

## Related resources {#related-resources}

Refer to the following resources to learn more and implement IP restrictions:

* [Understand IP restrictions](understand-ip-restrictions.md): Learn how the feature works in detail.

* [Restrict platform access to your organization](restrict-ip-restrictions.md): Step-by-step for platform-level implementation

* [IP restrictions reference](reference-ip-restrictions.md): Technical specifications and CIDR notation

* [Troubleshooting IP restrictions](troubleshoot-ip-restrictions.md): Resolve issues and lockouts.

* [Manage IP filters](filter-ip.md): Step-by-step for application-level implementation

---
summary: ODC IP restrictions help you resolve access denied errors, shadowed rules, invalid CIDR formats, and Portal lockouts.
tags:
  - IP Filters
  - Security
  - Troubleshooting
locale: en-us
guid: 9b39f840-f7fe-4cc9-8fe7-a605e5bf54f0
app_type: mobile apps, reactive web apps
platform-version: odc
figma: null
audience:
  - Platform administrator
outsystems-tools:
  - odc portal
coverage-type:
  - unblock
topic:
  - troubleshoot-access-denied
  - recover-from-lockout
isautopublish: true
---

# Troubleshooting IP restrictions {#troubleshooting-ip-filters}

When configuring and managing IP restrictions, you can encounter errors or get locked out of your ODC Portal. This page helps you diagnose and resolve common issues.

## Common errors {#common-errors}

The following are common issues that occur when configuring and managing IP restrictions.

### Access denied {#access-denied}

You received an access denied message or 403 error when trying to access the ODC Portal, ODC Studio, Platform APIs, or any connected apps or integrations. An IP address is blocked by the configured IP restriction rules.

The blocked IP is either:

* Your IP address (if accessing from a browser or system)

* Your app or integration's outbound IP address (if an app or integration is being blocked)

The IP is blocked when a deny rule matches it, or when it doesn't match any allow rule and the default action is Deny. Rules evaluate top-to-bottom, so the first matching rule determines the result.

#### Resolution {#access-denied-resolution}

To resolve access denied errors, identify your IP address and verify it's in an active allow rule.

1. Identify your IP address:

    * If accessing from a browser, search `what is my IP`

    * If accessing from an app or integration, identify the system's outbound IP. If you don't know it, ask your network administrator.

1. Provide the IP address to your Platform administrator.

1. In the ODC Portal, the Platform administrator goes to **Administration** > **Platform Configuration** > **IP Access Restrictions**.

1. The Platform administrator reviews the rules and verifies the IP is in an active allow rule.

1. If needed, the Platform administrator reorders rules so allow rules appear before deny rules, or adds the IP to the allowlist.

1. The Platform administrator clicks **Save** to apply changes.

If you can't access the ODC Portal at all to modify rules, refer to [Emergency: You're locked out of your ODC Portal](#emergency-im-locked-out-of-my-portal) below.

### Rules saved but appear to have no effect {#rules-saved-but-appear-to-have-no-effect}

Your rule overlaps with a previous rule (shadowed rule). If a higher rule in the list already matches the IP, your rule is never evaluated. For example, if rule 1 denies `192.0.2.0/24` and rule 2 allows `192.0.2.1`, rule 2 has no effect because rule 1 already blocks that IP.

#### Resolution {#shadowed-rules-resolution}

To fix shadowed rules, reorder your rules so more specific rules appear before broader ones.

1. In the ODC Portal, go to **Administration** > **Platform Configuration** > **IP Access Restrictions**.

1. Click **Edit**.

1. Review the order of your rules.

1. Reorder rules so more specific rules appear above broader ones, or remove redundant rules.

1. Click **Save** to apply changes.

### Invalid IP format error when adding a rule {#invalid-ip-format-error-when-adding-a-rule}

You entered an IP address in an unsupported format. The system accepts CIDR notation with valid subnet masks. IPv4 supports `/1` to `/31`, and IPv6 supports `/1` to `/127`. To add a rule for a specific IP address, use the next smaller range (for example, use `/31` for two IPs or `/24` for a network segment).

#### Resolution {#ip-format-resolution}

To fix the format error, verify you're using a valid IP format and subnet mask.

1. Verify you're using one of these formats:

    * Single IP: `192.0.2.1`

    * CIDR notation: `192.0.2.0/24` (IPv4 or IPv6)

1. Ensure the subnet mask is valid for your IP version.

1. Try again with the corrected format.

1. Refer to [IP restrictions reference](reference-ip-restrictions.md) for more examples.

## Emergency: You're locked out of your ODC Portal {#emergency-im-locked-out-of-my-portal}

Lockout occurs when your IP is blocked by configured IP restriction rules. The UI prevents you from accidentally locking yourself out, so if you're locked out, either an API call blocked you or another administrator changed the rules. You have the following options to regain access:

### Log in from an allowed IP {#logging-in-from-an-allowed-ip}

If you can access from an allowed IP, you can fix it yourself.

1. Connect to a network in your allowlist.

1. Go to the ODC Portal and adjust the rules.

1. Add your current IP to the allowlist or remove the blocking rule.

If you can't access from an allowed IP, you need your Platform administrator to add your IP to the allow rules. Provide them with your current IP address. If no administrator is available, [submit a support ticket](https://www.outsystems.com/support/portal/open-support-case).

### Contacting support {#contacting-support}

If you can't access an allowed IP, [submit a support ticket](https://www.outsystems.com/support/portal/open-support-case). OutSystems support can help verify your identity and restore your Portal access.

## Related resources {#related-resources}

Refer to the following resources for more information:

* [Understand IP restrictions](understand-ip-restrictions.md): Understand how IP restrictions work.

* [Plan your IP restrictions](plan-ip-restrictions.md): Plan your implementation strategy.

* [Restrict platform access to your organization](restrict-ip-restrictions.md): Step-by-step implementation

* [IP restrictions reference](reference-ip-restrictions.md): Technical specifications and CIDR notation

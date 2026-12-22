---
summary: OutSystems Developer Cloud (ODC) IP restrictions reference covers CIDR formats, rule order, limits, and enforcement layers.
tags:
  - IP Filters
  - Security
locale: en-us
guid: 83e04f05-3c4d-4398-ae58-a106905a12b9
app_type: mobile apps, reactive web apps
platform-version: odc
figma: https://www.figma.com/design/la33iciyGndnV5JRqR359g/Managing-OutSystems-platform-and-apps?node-id=5179-201
audience:
  - Platform administrator
outsystems-tools:
  - odc portal
coverage-type:
  - remember
topic:
  - cidr-notation-ip-formats
  - identify-bypass-paths
  - ip-filter-groups
  - ip-rule-evaluation-order
isautopublish: true
---

# IP restrictions reference {#ip-filters-reference}

Use this page to look up technical details, IP formats, and CIDR notation for configuring IP restrictions.

## IP address formats {#ip-address-formats}

ODC accepts IP addresses in the following formats:

### IPv4 addresses {#ipv4-addresses}

When configuring IP restriction rules, specify IPv4 addresses as a single IP address or as a range using CIDR notation.

#### Single IP address {#single-ip-address}

```
192.0.2.1
```

#### CIDR notation (IP range) {#cidr-notation-ip-range}

```
192.0.2.0/24
```

The number after the slash (`/24`) is the prefix length, indicating how many bits define the network.

#### Common CIDR prefix lengths {#common-cidr-prefix-lengths}

| Prefix | Range | Use case |
| --- | --- | --- |
| `/32` | Single IP (1 address) | Specific server or device |
| `/24` | 256 addresses (192.0.2.0 to 192.0.2.255) | Small office or network segment |
| `/16` | 65,536 addresses (192.0.0.0 to 192.0.255.255) | Large corporate network |
| `/8` | 16.7 million addresses | Entire ISP or major carrier |

### IPv6 addresses {#ipv6-addresses}

When configuring IP restriction rules, specify IPv6 addresses using the same format options as IPv4 (single IP address or CIDR notation range).

#### Single IPv6 address {#single-ipv6-address}

```
2001:db8::1
```

#### IPv6 CIDR notation {#ipv6-cidr-notation}

```
2001:db8::/32
```

## Rule configuration technical specifications {#rule-configuration-specifications}

Understand the technical limits, rule evaluation order, and enforcement model for IP restrictions.

### Rule limits and model {#rule-limits-model}

Your IP filter groups have the following limits and configuration options.

* **Maximum rules:**

    A rule is a grouping of IP addresses or ranges. Each rule holds up to 20 addresses or ranges.

    * Platform-level: 20 customer-defined rules in a single platform access group

    * Application-level: 20 customer-defined rules per app and per stage

* **Managed rules:** ODC Portal application outbound IPs are automatically managed by OutSystems and don't count toward the 20-rule limit.

* **Per-rule actions:** Each rule has an individual allow or deny action (unlike application-level IP filters, which use group-level allowlist/denylist)

* **Mixed policies:** Platform-level IP restrictions allow you to mix allow and deny rules in the same group. Application-level IP filters use a single allowlist or denylist strategy per group.

### Rule evaluation and default action {#evaluation-default-action}

Rules evaluate in order, with the first match determining the result. When no rule matches, the default action applies.

* **Evaluation order:** Rules are evaluated from first to last in the order you configure them.

* **First match wins:** The first rule that matches an incoming request determines the result (allow or deny). Rules below it aren't evaluated.

* **Default action:** When an incoming request doesn't match any rule, the group's default action applies:

    * **Deny** (recommended): Block all traffic except explicitly allowed IPs (allow list mode). Also called "closed posture."

    * **Allow**: Allow all traffic except explicitly denied IPs (deny list mode). Also called "open posture."

* **Shadowed rules:** A rule that never matches because an earlier rule already covers it. For example, if rule 1 denies `192.0.2.0/24` and rule 2 allows `192.0.2.50`, rule 2 is shadowed and has no effect. Reorder rules so more specific rules appear before broader ones.

* **Lockout warning:** When configuring rules, ensure your own IP address is included in an allow rule. If you're locked out, you won't be able to modify rules from a blocked IP.

The following diagram shows how to validate your IP restriction configuration and check for common issues.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#FFFFFF","primaryTextColor": "#0A141E","primaryBorderColor": "#686E76","lineColor": "#686E76"}}}%%
graph LR
    classDef start    fill:#C8E6C9,stroke:#00802D,color:#0A141E
    classDef stop     fill:#C8E6C9,stroke:#00802D,color:#0A141E
    classDef decision fill:#BBDEFB,stroke:#1783EF,color:#0A141E
    classDef process  fill:#FFF9C4,stroke:#F9A825,color:#0A141E
    classDef warning  fill:#FFE0B2,stroke:#F79646,color:#0A141E

    A([Start]):::start
    B{Default action<br/>configured?}:::decision
    C(Closed posture<br/>warning):::warning
    D(Open posture<br/>warning):::warning
    E{Own IP<br/>included?}:::decision
    F(Lockout warning):::warning
    G{Shadowed<br/>rules?}:::decision
    H(Shadowed rules<br/>warning):::warning
    I{Other changes<br/>made?}:::decision
    J(Changes summary):::process
    K([End]):::stop

    A --> B
    B -->|Deny| C
    B -->|Allow| D
    C --> E
    D --> E
    E -->|No| F
    E -->|Yes| G
    F --> G
    G -->|Yes| H
    G -->|No| I
    H --> I
    I -->|Yes| J
    I -->|No| K
    J --> K
```

### Example: Mixed allow/deny rules {#example-mixed-rules}

Rule order matters when you mix allow and deny rules. The first matching rule determines the result, even if later rules have different outcomes.

If your group's default action is **deny** with these rules:

1. Allow `203.0.113.0/24` (corporate network)

1. Deny `203.0.113.50/32` (specific blocked IP within the corporate range)

1. Allow `198.51.100.0/24` (partner network)

An incoming request from `203.0.113.50` matches rule 1 first (allow), so it's allowed. If you want to block that specific IP, move the deny rule before the allow rule.

### How IP restrictions are enforced {#how-ip-restrictions-are-enforced}

IP restrictions protect the ODC platform through multiple enforcement layers designed to eliminate publicly reachable bypasses:

* **Edge enforcement:** IP rules are enforced at the edge before requests reach your platform infrastructure. This provides the primary enforcement point for your configured IP allow and deny rules.

* **Origin validation:** Requests that reach the platform origin are validated to ensure they're legitimate requests to your platform. This prevents unauthorized direct access to internal platform hostnames.

* **Portal application isolation:** When you configure IP restrictions, they apply uniformly to the ODC Portal, ODC Studio, and Platform APIs. The Portal app's calls to Platform APIs are validated internally to ensure proper isolation.

Your IP restriction configuration is only meaningful if all layers work together. OutSystems implements and maintains these protective mechanisms as part of the platform security.

## CIDR calculator {#cidr-calculator}

Convert between IP ranges and CIDR notation using these examples.

If you need to convert an IP range to CIDR notation or vice versa, use these examples:

### Example 1: Single IP to CIDR {#example-1-single-ip-to-cidr}

Single IP: `192.0.2.1`

CIDR: `192.0.2.1/32`. The `/32` means all 32 bits define the network, so it's just one IP.

### Example 2: IP range to CIDR {#example-2-ip-range-to-cidr}

Range: `192.0.2.0` to `192.0.2.255` (256 addresses total)

CIDR: `192.0.2.0/24`. The `/24` means the first 24 bits define the network, allowing 256 addresses.

For complex conversions, use an online CIDR calculator or ask your network administrator.

## Related resources {#related-resources}

For more information about configuring and managing IP restrictions, refer to the following documentation.

* [Understand IP restrictions](understand-ip-restrictions.md): Learn how IP restrictions work at the platform layer.

* [Restrict platform access to your organization](restrict-ip-restrictions.md): Step-by-step for configuring and managing platform-level IP restrictions.

* [Troubleshooting IP restrictions](troubleshoot-ip-restrictions.md): Resolve common issues and lockout scenarios.

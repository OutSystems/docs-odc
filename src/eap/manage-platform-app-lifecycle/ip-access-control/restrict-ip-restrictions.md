---
summary: Configure IP restrictions to block all public web traffic to your ODC Portal, Studio, and APIs, allowing only access from internal networks.
tags:
  - IP Filters
  - Security
locale: en-us
guid: 6e30afed-8c88-48d6-826c-4ba6ec9a1f53
app_type: mobile apps, reactive web apps
platform-version: odc
figma: null
audience:
  - Platform administrator
outsystems-tools:
  - odc portal
coverage-type:
  - understand
  - apply
topic:
  - configure-platform-level-filters
isautopublish: true
---

# Restrict platform access to your organization {#restrict-platform-access-to-your-organization}

You can configure IP restrictions to restrict ODC Portal, Studio, and Platform APIs to your internal networks only, preventing public web traffic from reaching your development infrastructure.

This article  implements the allowlist strategy (deny all by default). If you haven't yet decided between allowlist and denylist approaches, refer to [Plan your IP restrictions](plan-ip-restrictions.md) to compare strategies and choose the one that fits your infrastructure.

## Prerequisites {#prerequisites}

Before you can configure platform-level IP restrictions, ensure you have the following:

* **Portal access IP ranges:** Identify the IP address ranges (in CIDR notation) from which your developers and admins can access the ODC Portal and ODC Studio. Examples include:

    * Your corporate office network range

    * Your corporate VPN exit node(s)

    * Any remote office networks

* **API client IP ranges:** If you have system-to-system integrations or automation that calls the ODC Platform APIs, identify the IP ranges of those systems.

* **Manage organization permissions:** You must have Manage organization permissions in the ODC Portal to view and edit IP restrictions.

## Configure platform access rules {#configure-platform-access-rules}

To configure IP rules for ODC Portal, ODC Studio, and Platform APIs:

1. In the ODC Portal, go to **Administration** > **Platform Configuration** > **IP Access Restrictions**.

1. Select **Platform Access**.

1. Review the default action setting (defaults to **Deny all**).

1. Create rules as needed:

    * Click **Create rule** to add an allow or deny rule.

    * Enter your IP ranges in CIDR notation (for example, `192.0.2.0/24`).

    * If you have multiple IP ranges, click **Add another range** to include additional networks.

1. Click **Save rules**.

Your rules are active for ODC Portal, ODC Studio, and Platform APIs.

## API client considerations {#api-client-considerations}

Platform APIs are controlled by the same **platform access** group as the ODC Portal and Studio. However, API clients, such as automation systems or integrations, often originate from different IP ranges than Portal and Studio users.

When creating rules within the platform access group, you can create separate rules to account for different IP ranges if needed:

* Rules for ODC Portal/ODC Studio users (developers and admins)

* Rules for API clients (system integrations and automation)

Both types of traffic use the same allow/deny rules and default action configured in the platform access group.

## Platform-level IP restrictions that apply to ODC Studio {#platform-ip-filters-that-apply-to-odc-studio}

Studio access is automatically controlled by your platform-level IP restrictions. ODC Studio authenticates through the ODC Portal. If you configure platform-level IP restrictions, those same restrictions automatically apply to Studio. You don't need to configure Studio separately.

Configuring platform-level IP restrictions blocks access to the ODC Portal, which is the authentication and authorization system needed for users to use ODC Studio. If a user's IP is blocked by platform-level IP restrictions, they can still open the app, but they can't log in and remain on the login screen.

## Test your rules to ensure access works correctly {#test-your-rules-to-ensure-access-works-correctly}

After configuring your IP restrictions, you can test from the following different network scenarios to verify access is restricted correctly:

* **From an allowed IP:** Verify that you can successfully log in to the ODC Portal and access ODC Studio.

* **From a blocked IP (if possible):** Verify that access is denied. You get an error message that indicates access is restricted.

* **Test API access:** If you have API integrations, verify they can still authenticate and call the APIs from their configured IP ranges.

If you're testing from outside your corporate network:

* Use your corporate VPN if you configured it as an allowed IP range.

* Ask a colleague in an allowed network to test on your behalf.

* If you get locked out of the ODC Portal or ODC Studio, refer to [Troubleshooting IP restrictions](troubleshoot-ip-restrictions.md).

## Related resources {#related-resources}

Refer to the following resources for more information:

* [Plan your IP restrictions](plan-ip-restrictions.md): Plan your implementation strategy.

* [Understand IP restrictions](understand-ip-restrictions.md): Understand how IP restrictions work.

* [IP restrictions reference](reference-ip-restrictions.md): Technical specifications and CIDR notation

* [Troubleshooting IP restrictions](troubleshoot-ip-restrictions.md): Resolve issues and lockouts.

---
guid: 0fb1e2f0-a05d-46c8-b70f-930add9672b8
locale: en-us
summary: Sentry for ODC adds IP restrictions, audit trail streaming, intrusion detection, and malware scanning.
figma:
coverage-type:
  - understand
topic:
  - check-sentry-subscription-odc
  - sentry-capabilities-odc
app_type: mobile apps, reactive web apps
platform-version: odc
audience:
  - Platform administrator
  - Architect
  - Tech lead
tags:
  - IP Filters
  - Logging
  - Monitoring
  - Security
outsystems-tools:
  - odc portal
helpids:
isautopublish: true
---

# Sentry for ODC

Sentry for OutSystems Developer Cloud (ODC) is a security and compliance add-on that extends [ODC's built-in platform security](security.md) with advanced protection, compliance certifications, and advanced self-service security configuration. With Sentry for ODC, you get elevated security capabilities for building and operating mission-critical applications.

## Capabilities

Sentry for ODC includes the following capabilities:

* **Compliance certifications**: Attestation and documentation for regulatory standards including HIPAA and PCI DSS. For more information, refer to [HIPAA compliance with ODC](hipaa.md) and [PCI compliance with ODC](pci.md). For SOC 2 customer responsibilities, refer to [SOC 2 customer responsibilities in ODC](soc2-cuec.md). For a current list of all certifications and attestations, refer to [OutSystems ODC with Sentry security](https://security.outsystems.com/?product=odcwithsentry).

* **IP restrictions**: Restrict access by IP address. Platform-level IP restrictions control who can access the ODC Portal, ODC Studio, and Platform APIs. Application-level IP filters control who can access your deployed apps. Create application-level rules at the app level, within app groups, or by stage to control which traffic reaches your deployed assets. For more information, refer to [IP restrictions](../manage-platform-app-lifecycle/ip-access-control/overview-ip-restrictions.md) and [Manage IP filters](../manage-platform-app-lifecycle/ip-access-control/filter-ip.md).

* **Audit trail streaming**: Stream platform audit logs to your preferred security information and event management (SIEM) tool for real-time threat detection, centralized security operations, and extended log retention. For more information, refer to [Stream audit trail logs](../monitor-and-troubleshoot/audit-trail/audit-trail-streaming.md).

* **Intrusion detection**: Advanced detection safeguards your apps and data against known, unknown, and undisclosed threats by monitoring for anomalous patterns and activities. This applies to shared platform infrastructure. Application runtime isn't covered.

* **Malware scanning**: Continuous scanning detects unexpected, unauthorized, or malicious activity across the platform infrastructure. Application runtime isn't covered.

## Check your subscription

To confirm that Sentry for ODC is active for your organization, check the [Subscription page](../manage-platform-app-lifecycle/subscription-console.md) in ODC Portal. If Sentry for ODC isn't listed, contact your OutSystems account manager.

Sentry for ODC is purchased together with 24x7 Extended Support. For details about support levels, refer to [Support terms and service level agreements](https://www.outsystems.com/legal/success/support-terms-and-service-level-agreements-sla-of-the-outsystems11-and-odc-software).

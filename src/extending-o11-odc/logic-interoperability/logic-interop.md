---
guid: 1edc897d-d7ca-494f-9379-d8ce57467cc9
locale: en-us
summary: Logic interoperability between O11 and ODC apps uses bidirectional REST to share business logic, with security, licensing, and prerequisite guidance.
figma: https://www.figma.com/design/epaiN2jasbbKgJA0iSYfZn/Extending-with-ODC?node-id=2703-200
coverage-type:
  - understand
topic:
  - o11-odc-interop-overview
  - reuse-logic-o11-odc
  - route-logic-reuse-secure-connection
app_type: mobile apps,reactive web apps
platform-version: odc
audience:
  - Architect
  - Developer
  - Tech lead
tags:
  - Authentication
  - Best Practices
  - Logic
  - Performance
  - Private Gateway
  - REST
  - Security
outsystems-tools:
  - service studio
  - odc studio
helpids:
isautopublish: true
---

# Logic interoperability

OutSystems enables you to keep mission-critical core logic in O11 while [leveraging ODC modern capabilities](https://www.outsystems.com/low-code-platform/developer-cloud/) through REST integrations without affecting your [license consumption](#licensing).

Logic interoperability between O11 and ODC is bidirectional. You can:

* **Consume O11 logic in ODC**, for example, to trigger existing O11 business processes, validations, or integrations from an ODC app or agent. ODC-to-O11 REST API requests can be routed through a [private trusted communication channel](#security).

* **Consume ODC logic in O11** to extend your O11 apps with ODC cloud-native capabilities, such as AI agents, or a conversational agent embedded experience.

This page provides an overview of logic interoperability between ODC and O11. For further details, refer to [Reuse logic between O11 and ODC](logic-interop-reuse-o11-odc.md).

## Security

When **consuming O11 logic in your ODC apps**, you can [route REST API requests over a secure connection](logic-interop-secure-connection.md), which you can allowlist in your O11 firewall or network access policies. This secure connection is available for:

* Any stage of an ODC Cloud organization

* The Development stage of an [ODC self-hosted](../../eap/manage-platform-app-lifecycle/self-hosted/sh-overview.md) organization

    For the Test and Production stages of an ODC self-hosted organization, which run on customer infrastructure, you're responsible for creating a secure connection for those REST API requests yourself. Refer to [add a secure connection for O11 logic interoperability](logic-interop-secure-connection.md) for details.

When **consuming ODC logic in your O11 apps**, your REST APIs are accessible by the internet as any other REST integration.

In both cases, you should protect your endpoints from unauthorized access. OutSystems recommendation is using [token-based authentication](logic-interop-best-practices.md#authentication).

![Diagram of logic interoperability REST integrations](images/logic-interoperability-security-diag.png "Logic Interoperability REST Integrations")

## Performance

When reusing business logic between O11 and ODC through REST APIs, app performance depends on the network latency between your O11 and ODC environments.
This should be considered in your application design.

## Licensing {#licensing}

REST integrations between O11 and ODC for interoperability purposes don't affect your license consumption, as they don't contribute to the [Application Object](https://www.outsystems.com/tk/redirect?g=cd994c70-9dcc-46ed-b423-84099beac39a) count. See how to [set up your REST integration for interoperability purposes](logic-interop-reuse-o11-odc.md).

REST integrations with any other external system follow the regular license consumption, contributing to the [Application Object](https://www.outsystems.com/tk/redirect?g=cd994c70-9dcc-46ed-b423-84099beac39a) count.

## Limitations {#limitations}

The secure private connection for logic interoperability has the following limitations:

* **Consuming O11 logic in ODC apps:** This secure connection, which uses [Private Gateway](../../eap/manage-platform-app-lifecycle/private-gateway.md), **isn't supported** for the following O11 environments:

    * O11 Personal environments
    * O11 trial environments
    * Partner's Cloud demo environments

* **Consuming ODC logic in O11 apps:** The secure private connection **isn't supported** in this scenario, where your endpoints work like any other [internet-accessible REST integration](#security).

## Prerequisites {#prerequisites}

Before you start, make sure the following requirements are met:

* You have an O11 infrastructure and an ODC organization.

* Your O11 environments and development tools meet the required **Platform Server** and IDE versions.
  Refer to [interoperability version requirements](../version-requirements.md#logic-interop) for the full list.

* If you want to consume O11 logic in your ODC apps through a [secure private connection](logic-interop-secure-connection.md), ensure the following:

    * You have an enterprise cloud or self-managed O11 infrastructure. Refer to the [limitations](#limitations) for the unsupported environments.

    * Your ODC organization [is already connected to the O11 infrastructure](../connect-o11-infrastructure.md) exposing that logic.

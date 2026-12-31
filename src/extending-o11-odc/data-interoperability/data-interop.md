---
guid: 42156dc2-2ec5-4f2d-bf5c-b5af28072cfa
locale: en-us
summary: Data interoperability between OutSystems Developer Cloud (ODC) and O11 lets you reuse O11 entities in ODC apps via Data Fabric without migrating data.
figma: https://www.figma.com/design/epaiN2jasbbKgJA0iSYfZn/Extending-with-ODC?node-id=1-2
coverage-type:
  - understand
topic:
  - data-interoperability-overview
app_type: mobile apps,reactive web apps
platform-version: odc
audience:
  - Architect
  - Developer
  - Platform administrator
  - Tech lead
tags:
  - Architecture
  - Data
  - Development lifecycle
  - Entities
  - External Databases
  - Infrastructure
  - Security
outsystems-tools:
  - lifetime
  - odc portal
helpids: 30730, 30686
isautopublish: true
---

# Data interoperability

OutSystems enables you to build ODC applications that can directly consume entities residing in O11 databases via [Data Fabric](../../eap/integration-with-systems/external-databases/intro.md). This allows for secure access to your O11 trusted data - such as Customers, Orders, or Employees - without the need of data migration.

This page provides a conceptual overview of data interoperability between ODC and O11, its architecture and development lifecycle.

## Reuse O11 Data in ODC

![Diagram of data interoperability process](images/data-interoperability-process-diag.png "Data interoperability process")

Reusing your O11 data in ODC apps involves three key steps:

1. [Expose O11 entities](expose-entities.md)

    In the LifeTime console of your O11 infrastructure, you select which app entities to expose. For each entity you expose, OutSystems creates a corresponding database view in your O11 database.

1. [Configure O11 connection](configure-connection.md)

    In the ODC Portal, you create an O11 data connection to your O11 infrastructure and import the exposed O11 entities as external entities.

1. [Consume O11 data in ODC apps](consume-entities.md)

    Once the connection is configured, you can use the ODC Studio to add the exposed O11 entities to your ODC apps as dependencies, just like any other ODC entity.

### Mapping O11 environments to ODC stages {#mapping}

As part of the data interoperability setup, you map each ODC stage (Development, Test, and Production) to its corresponding environment in your O11 infrastructure.

If your O11 infrastructure pipeline has more environments than the number of stages in your ODC organization, choose the O11 environments that best match the ODC stages in your development lifecycle.

![Diagram of data interoperability architecture](images/data-interoperability-architecture-diag.png "Data interoperability architecture")

The following mapping rules apply:

* Your ODC production stage can only connect to an O11 production environment. This prevents your live apps from depending on non-production data, which might be unstable or incomplete.

* Your ODC development and testing stages can connect to any of your non-production O11 environments. This prevents non-production apps from accessing sensitive production data.

* For O11 infrastructures with additional pipelines, map your ODC stages to O11 environments of a single pipeline. For example, consider you have two O11 pipelines, **Finance** and **HR**. If you want to consume entities from both pipelines in your ODC apps, you need to [configure a separate O11 connection](configure-connection.md) to map each pipeline.

    ![Diagram of data interoperability architecture for additional pipelines](images/data-interoperability-architecture-pipelines-diag.png "Data interoperability architecture for additional pipelines")

* For O11 self-managed infrastructures using multiple database catalogs or schemas, each O11 connection maps to a single catalog or schema. If you want to consume entities from more than one catalog or schema, [configure a separate O11 connection](configure-connection.md) for each one.

In case you have multiple O11 infrastructures exposing entities, you must [configure a different O11 connection](configure-connection.md) for each O11 infrastructure.

![Diagram of data interoperability for multiple O11 infrastructures](images/data-interoperability-multiple-infrastructures-diag.png "Data interoperability for multiple O11 infrastructures")

### Security

The connection between ODC and your O11 infrastructure is designed with security as a priority.

![Diagram of data interoperability security](images/data-interoperability-security-diag.png "Data interoperability security")

Application runtime communication depends on your O11 infrastructure setup:

* For **OutSystems Cloud**:

    * For an **ODC Cloud** organization, or the Development stage of an **[ODC self-hosted](../../eap/manage-platform-app-lifecycle/self-hosted/sh-overview.md)** organization:

        * The integration uses the private gateway to establish a **secure private connection** from each ODC stage to the mapped O11 environment, which avoids exposing your database to the public internet. This process is automated and doesn't imply additional licensing costs.

        * For each connection, ODC automatically creates a dedicated least-privileged database user and manages the authentication tokens, so you don't need to handle credentials directly.

    * The Test and Production stages of an ODC self-hosted organization run on customer infrastructure, where Private Gateway isn't available. Customers are responsible for:

        * Enabling the network connectivity between their self-hosted cluster and their O11 Cloud infrastructure, for example by [configuring a VPN](https://www.outsystems.com/tk/redirect?g=f05c9cb8-7c15-4b9d-bf6c-c2da72993ff8). For more information, refer to [system and network requirements for self-hosted ODC](../../eap/manage-platform-app-lifecycle/self-hosted/sh-install-reqs.md#network-reqs).

        * Obtaining a database user for each O11 environment. For more information, refer to [Access the database of your OutSystems Cloud](https://www.outsystems.com/tk/redirect?g=4cdae94f-8633-4875-98bd-a3a4ac1bd89a).

* For **OutSystems self-managed**, customers are responsible for:

    * Enabling the network communication from the ODC stage to their O11 infrastructure:

        * For an **ODC Cloud** organization, OutSystems recommends that customers configure an [ODC Private Gateway](../../eap/manage-platform-app-lifecycle/private-gateway.md) for a secure connection.

        * For an **[ODC self-hosted](../../eap/manage-platform-app-lifecycle/self-hosted/sh-overview.md)** organization:

            * The Development stage runs on OutSystems Cloud, so OutSystems recommends that customers configure an [ODC Private Gateway](../../eap/manage-platform-app-lifecycle/private-gateway.md) for a secure connection.

            * The Test and Production stages run on customer infrastructure, where Private Gateway isn't available. Customers are responsible for the network connectivity between their self-hosted cluster and their O11 self-managed infrastructure. Refer to [system and network requirements for self-hosted ODC](../../eap/manage-platform-app-lifecycle/self-hosted/sh-install-reqs.md#network-reqs) for further details.

    * Creating a dedicated database user for each O11 environment, and managing the database permissions required for the integration. Refer to [data interoperability for O11 self-managed infrastructures](data-interop-self-managed.md) for further details.

Platform communication from ODC to O11 LifeTime is established via a REST API over HTTPS, restricted by IP allowlisting, and bound to your ODC organization. ODC validates the organization ID when you configure the connection, preventing another ODC organization from connecting to your O11 infrastructure.

If your ODC self-hosted organization connects to an O11 Cloud infrastructure, you can route the traffic to the O11 LifeTime environment over the public internet or privately over your VPN, depending on your network setup. However, you must keep using the public O11 Cloud LifeTime hostname and its public certificate. Private-only hostnames and certificates issued by an internal certificate authority aren't supported.

To protect against repeated configuration attempts across organizations, ODC also applies an exponential cooldown to failed configuration attempts per organization and LifeTime target.

### Data access governance

You [control how O11 entities are exposed to ODC](expose-entities.md#control-data) at design-time:

* Only public entities can be exposed to ODC.  

* ODC apps can't change data (create, update, or delete records) of O11 entities exposed as read-only.

Additionally, only IT users with the [required permissions](expose-entities.md#prerequisites) can expose O11 entities to ODC.

### Performance

ODC directly accesses the O11 database through automatically generated database views, ensuring high-performance access without intermediate service layers.

However, to ensure your O11 applications continue to run smoothly alongside ODC apps and AI Agents, follow the standard high-load application best practices - writing efficient queries in ODC, monitoring your apps, and conducting performance tests.

### Licensing {#licensing}

Consuming O11 entities in ODC apps or agents through the ODC Data Fabric connector doesn't affect your [license consumption](https://www.outsystems.com/tk/redirect?g=cd994c70-9dcc-46ed-b423-84099beac39a), as it doesn't contribute to the AO count.

## Exposing O11 entities lifecycle

The integration uses a specific lifecycle model to ensure consistency and safety from development through to production:

* **Expose O11 entities in a baseline environment**

    You manage the definition of all exposed entities in an O11 [**baseline environment**](expose-entities.md#configure-baseline) that is the single source where you define the set of entities that you want to expose. This is typically your O11 Development environment.

* **Promote exposed entities to other environments**

    From the baseline environment, you then [promote the exposed entities](expose-entities.md#promote) definition to other O11 environments in your pipeline. The promotion process is sequential and follows the pipeline order defined in LifeTime.

    The promotion process copies the exposed entity definitions (the database views) to the target environment. This ensures that when you deploy your ODC app to its next stage, it connects to the corresponding O11 environment and finds the exact data structures it expects.

* **Always update exposed entities definition in the baseline environment**

    Because your ODC apps have a runtime dependency on the exposed entities, it's critical to manage ongoing changes carefully. Thus, you must first [update the exposed entities definition](expose-entities.md#update-exposed) in the baseline environment, and then promote the changes to other environments.

This approach aligns with the best practice of managing and testing all changes in a non-production environment first.

## Limitations {#limitations}

Data interoperability **isn't supported** for the following infrastructure setup:

* O11 Personal environments
* Partner's Cloud demo environments

The following O11 entities **can't be exposed** to ODC:

* System entities, except **User** and **Tenant**, which are [exposed by default](expose-entities.md#user-tenant) - you can only expose application entities
* Static entities defined in libraries
* Local storage entities of mobile apps

### Temporary limitations

OutSystems is working to improve the data interoperability capability. Meanwhile, consider these additional limitations:

* O11 static entities are available in ODC as regular read-only entities (doesn't apply to static entities defined in libraries, which can't be exposed). See [how to work with O11 static entities](consume-entities-best-practices.md#o11-static-entities).

* Data interoperability isn't supported for Hybrid O11 infrastructures.

## Prerequisites {#prerequisites}

Before you start, make sure the following requirements are met:

* You have an enterprise cloud or self-managed O11 infrastructure. Take into account the [limitations](#limitations) for the O11 infrastructure setup.

* Your O11 infrastructure and environments meet the required **LifeTime** and **Platform Server** versions.
  Refer to [interoperability version requirements](../version-requirements.md#data-interop) for the full list.

* The **O11 LifeTime environment** is accessible over HTTPS (TCP on port 443) from your ODC organization.

    * If you have an [internal network](https://www.outsystems.com/tk/redirect?g=2326f357-2f2a-4a5c-a05d-fb20edd7be5f) configured or other IP restrictions, make sure the O11 LifeTime environment allow inbound connections from the [ODC IP addresses](../../eap/manage-platform-app-lifecycle/odc-public-ips.md#platform-unification). For O11 cloud infrastructures, contact [OutSystems Support](https://www.outsystems.com/SupportPortal/CaseOpen/) to configure the required network connectivity.

* If you have an **O11 self-managed infrastructure**, ensure the following:

    * You're responsible for ensuring the databases of the [mapped O11 environments](#mapping) are accessible from the ODC stage:

        * For an **ODC Cloud** organization, the recommended approach is to [configure an ODC private gateway](../../eap/manage-platform-app-lifecycle/private-gateway.md). Alternatively, you can allowlist the [ODC public IP addresses](../../eap/manage-platform-app-lifecycle/odc-public-ips.md#platform-unification) in your firewalls or access policies.

            <div class="info" markdown="1">

            If you already configured a private gateway for [logic interoperability](../logic-interoperability/logic-interop-secure-connection.md), configure a distinct reserved port for the data interoperability tunnel with your [Cloud Connector](https://github.com/OutSystems/cloud-connector#usage). Each tunnel requires its own reserved port.

            </div>

        * For an **[ODC self-hosted](../../eap/manage-platform-app-lifecycle/self-hosted/sh-overview.md)** organization:

            * The Development stage runs on OutSystems Cloud, so the recommended approach is to [configure an ODC private gateway](../../eap/manage-platform-app-lifecycle/private-gateway.md), or alternatively allowlist the [ODC public IP addresses](../../eap/manage-platform-app-lifecycle/odc-public-ips.md#platform-unification).

            * The Test and Production stages run on customer infrastructure, where Private Gateway isn't available. You set up the network connectivity between your self-hosted cluster and the O11 self-managed databases. Refer to [system and network requirements for self-hosted ODC](../../eap/manage-platform-app-lifecycle/self-hosted/sh-install-reqs.md#network-reqs).

    * Database administrator access to the databases of the mapped O11 environments to perform [the required database operations](data-interop-self-managed.md) at specific moments.

* If your **[ODC self-hosted](../../eap/manage-platform-app-lifecycle/self-hosted/sh-overview.md)** organization is connected to an **O11 Cloud infrastructure**, ensure the following:

    * The Test and Production stages run on customer infrastructure, where Private Gateway isn't available. You're responsible for ensuring the databases of the [mapped O11 environments](#mapping) are accessible from your self-hosted cluster, for example by [configuring a VPN](https://www.outsystems.com/tk/redirect?g=f05c9cb8-7c15-4b9d-bf6c-c2da72993ff8). For more information, refer to [system and network requirements for self-hosted ODC](../../eap/manage-platform-app-lifecycle/self-hosted/sh-install-reqs.md#network-reqs).

    * You have a database user for each mapped O11 environment of the Test and Production stages. For more information, refer to [Access the database of your OutSystems Cloud](https://www.outsystems.com/tk/redirect?g=4cdae94f-8633-4875-98bd-a3a4ac1bd89a).

## Next steps

Now that you understand the concepts, you can proceed with the setup:

* [For O11 self-managed infrastructures only] [Initial set up for data interoperability](data-interop-self-managed.md#setup)

* [Expose O11 entities to ODC](expose-entities.md)

* [Configure the O11 connection in the ODC Portal](configure-connection.md)

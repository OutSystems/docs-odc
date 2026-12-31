---
guid: 500ca4f7-24b5-4b70-9534-8f2873b745dd
locale: en-us
summary: O11 connection configuration in ODC Portal covers creating the connection, importing exposed entities, and refreshing entity changes.
figma: https://www.figma.com/design/epaiN2jasbbKgJA0iSYfZn/Extending-with-ODC?node-id=2618-222
coverage-type:
  - apply
topic:
  - configure-o11-connection
  - import-o11-entities
  - reflect-o11-changes
app_type: reactive web apps,mobile apps
platform-version: odc
audience:
  - Platform administrator
  - Tech lead
tags:
  - Asynchronous Processes
  - Data
  - Data Model
  - Entities
  - External Databases
  - Infrastructure
  - Private Gateway
outsystems-tools:
  - odc portal
helpids:
isautopublish: true
---

# Configure the O11 connection in ODC Portal

After [exposing your O11 entities](expose-entities.md), you need to configure the O11 connection to make those entities available in ODC.

![Diagram of data interoperability process](images/data-interoperability-process-2-diag.png "Data Interoperability Process")

Configuring the O11 connection involves [creating the data connection](#create-connection) and [importing the O11 entities](#import-exposed) that developers can [use in their ODC apps](consume-entities.md).

## Prerequisites

Before you start, ensure the following requirements are met:

* The ODC organization [is already connected to the O11 infrastructure](../connect-o11-infrastructure.md) exposing the entities.

    In case you have multiple O11 infrastructures exposing entities, your ODC organization must have a connection to each O11 infrastructures.

* The O11 entities you want to use in ODC have already [been exposed in LifeTime](expose-entities.md).

* The user creating the data connection has **Connection management > Create** permission.

* The user defining which entities are imported in the data connection has the **Configuration management > Configure connections** permission.

* The [required network connectivity](data-interop.md#prerequisites) from ODC to your O11 infrastructure is in place.

* If you have an O11 self-managed infrastructure, ensure the following:

    * A database administrator performed the [required database operations](data-interop-self-managed.md#on-expose) for the O11 environments where developers exposed or promoted entities.

    * You have the details of the database connection (Server, Port, Database Name or Host, Port, Service Name), and database dedicated user (username and password) for each of the [O11 environments to map](data-interop.md#mapping).

* If you're connecting an O11 Cloud infrastructure to an ODC self-hosted organization, ensure you have the following for each O11 environment you map to a Test or Production stage:

    * The details of the database connection (Server, Port, Database Name or Host, Port, Service Name)

    * A database user (username and password). For more information, refer to [Access the database of your OutSystems Cloud](https://www.outsystems.com/tk/redirect?g=4cdae94f-8633-4875-98bd-a3a4ac1bd89a).

## Create an O11 data connection {#create-connection}

<div class="info" markdown="1">

This step requires the **Connection management > Create** permission.

</div>

An O11 data connection connects to a unique O11 infrastructure. If you are exposing entities from multiple O11 infrastructures, create an O11 connection for each O11 infrastructure.

You can create different O11 data connections for the same O11 infrastructure. For example:

* You can group O11 entities from different business apps in different connections to be used by different teams in ODC.

* If your O11 infrastructure has additional pipelines, create one connection per pipeline.

To create the data connection, follow these steps:

1. In the ODC Portal, go to **INTEGRATE > Connections**.

1. Click **Create connection**.

1. Select the **OutSystems 11** provider.

    ![Select OutSystems 11 as external data provider](images/configure-connection-o11-provider-pl.png "OutSystems 11 Provider Selection")

1. If your ODC organization is connected to more than one O11 infrastructure, select the **Infrastructure** from the dropdown.

    <div class="info" markdown="1">

    If you have a single O11 infrastructure, this field is not shown. The connection is automatically linked to that infrastructure.

    </div>

1. Enter a unique **Name** and an optional **Description** for your connection.

1. Map each ODC stage to the [corresponding O11 environment](data-interop.md#mapping).

    <div class="info" markdown="1">

    For O11 infrastructures with additional pipelines, make sure the selected O11 environments are part of the O11 pipeline you are mapping.

    For example, consider you have two O11 pipelines, **Finance** and **HR**. If you are creating the connection for the **Finance** pipeline, make sure you select only O11 environments from that pipeline. To import O11 entities from the **HR** pipeline, create another connection to map the O11 environments from that pipeline.

    </div>

    The configuration is different for O11 Cloud and O11 self-managed infrastructures:

    * For an **O11 Cloud** infrastructure:

        * For an **ODC Cloud** organization, or the Development stage of an **ODC self-hosted** organization, use the dropdowns in the **Setup by stage** section to map each ODC stage to the corresponding O11 environment.

            ODC automatically handles the underlying complexity, such as creating the dedicated database users and connection details for each mapping.

            ![Configure OutSystems 11 connection details](images/configure-connection-o11-details-pl.png "OutSystems 11 Connection Details")

        * For the Test and Production stages of an **ODC self-hosted** organization, which run on customer infrastructure, in the **Setup by stage** section, provide the database connection details and test the connection for each stage:

            * Set the **Username** and **Password** of the database user you got from [Access the database of your OutSystems Cloud](https://www.outsystems.com/tk/redirect?g=4cdae94f-8633-4875-98bd-a3a4ac1bd89a).

            * For SQL Server, set the **Server**, **Port**, and **Database** for each O11 environment.

            * For Oracle, set the **Host**, **Port**, and **Service name** for each O11 environment.

    * For an **O11 self-managed** infrastructure, in the **Setup by stage** section, provide the database connection details and test the connection for each ODC stage, similar to [creating connections to external data sources](../../eap/integration-with-systems/external-databases/create-connection-external-data.md):

        * Set the **Username** and **Password** of the dedicated database user for interoperability created during [the initial setup](data-interop-self-managed.md#setup).

        * For SQL Server, set the **Server**, **Port**, and **Database** for each O11 environment. If the server uses a certificate from a private certificate authority or a self-signed certificate, upload the certificate in ODC Portal. For more information, refer to [Use custom certificates in external database connections](../../eap/integration-with-systems/external-databases/custom-certificates.md). To allow the client to bypass certificate validation instead, add `trustServerCertificate=true;` to the **Additional parameters** field.

        * For Oracle, set the **Host**, **Port**, and **Service name** for each O11 environment.

        * If the O11 environment uses multiple database catalogs or schemas, do the following:

            * For SQL Server, enter `metadataDatabase=META_CATALOG;` in the **Additional parameters** field. The `metadataDatabase` parameter targets the main catalog or schema. In the **Database** field, enter the catalog or schema you want to connect to for that environment.
            * For Oracle, enter `current_schema=SCHEMA_NAME&metadata_schema=META_CATALOG;` in the **Additional parameters** field. The `current_schema` parameter targets the catalog or schema you want to connect to for that environment, and `metadata_schema` targets the main catalog or schema.

            Replace the following:

            * `META_CATALOG` with the name of the catalog or schema set as main.
            * `SCHEMA_NAME` with the name of the catalog or schema you want to connect to.

        <div class="info" markdown="1">

        If you are using a **Private gateway**, switch the toggle on and fill the corresponding information.

        </div>

        ![Configure OutSystems 11 connection details for self-managed infrastructure](images/configure-connection-o11-details-self-managed-pl.png "Self-Managed Infrastructure Connection Details")

1. Click **Save**. The system now begins the connection setup process in the background.

<div class="info" markdown="1">

For O11 cloud infrastructures, creating the connection is an asynchronous process that may take a few minutes. You can monitor its progress on the Connections screen. If the setup fails, the status updates to **Failed**, and the page displays an error message to help you diagnose the issue. You can use the **Retry** option to attempt the setup again.

</div>

## Import exposed O11 entities {#import-exposed}

<div class="info" markdown="1">

This step requires the **Configuration management > Configure connections** permission.

</div>

Once the connection is successfully created, you can import the exposed entities you want to use. The connection automatically preserves the familiar logical names from O11, so you can work with entities like `Customer` directly.

![Select exposed O11 entities for OutSystems 11 connection](images/configure-connection-o11-select-entities-pl.png "O11 Exposed Entities Selection")

Follow these steps to import the exposed entities:

1. In the ODC Portal, go to **INTEGRATE > Connections**.

1. In the connections list, click **Import** for the OutSystems 11 connection you want to use.

1. Select the exposed O11 entities you want to import. OutSystems automatically selects and imports all the attributes for each O11 entity.

    <div class="info" markdown="1">

    The O11 system entities **User** and **Tenant** are [exposed to ODC by default](expose-entities.md#user-tenant) and available to import. Filter the **O11 modules** by **(O11 system)** to see them in the entities list.

    </div>

1. Click **Import**.

Developers can now [consume the imported O11 entities](consume-entities.md) in their ODC apps.

## Refresh the exposed O11 entities {#refresh-exposed}

When there's a [change to the exposed O11 entities](expose-entities.md#update-exposed), you need to refresh the connection in ODC:

1. In the ODC Portal, go to **INTEGRATE > Connections**.

1. In the connections list, click **Import** for the OutSystems 11 connection including the entities you want to refresh.

1. Click **Refresh list**.

Developers can now update the dependencies in their ODC apps to reflect the changes. For further details, see how to [handle O11 data model changes in ODC apps](handle-o11-data-model-changes.md).

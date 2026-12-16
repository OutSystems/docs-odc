---
summary: OutSystems Developer Cloud (ODC) system requirements for ODC Studio and ODC Portal, including hardware, OS support, browsers, and platform limits.
tags:
  - End-users
  - External Databases
  - Infrastructure
  - Mobile app
  - OIDC
  - Performance
  - Web
locale: en-us
guid: D940C32D-0409-4D49-B6FE-BB831E5EF12C
app_type: mobile apps, reactive web apps
figma: https://www.figma.com/design/zohMj3VpAEA6P9J9azwqQq/Getting-started-with-ODC?node-id=3406%3A10&t=SDUOaeXeeu7S6LQG-1
platform-version: odc
audience:
  - Developer
  - Platform administrator
outsystems-tools:
  - odc studio
  - odc portal
coverage-type:
  - remember
topic:
  - odc-setup-requirements
  - app-user-requirements
  - odc-platform-limits
isautopublish: true
---

# OutSystems system requirements for ODC

This article provides recommendations for compatible tools and software versions that you can use with OutSystems Developer Cloud (ODC) Portal and ODC Studio.

To access ODC Portal and connect to ODC Studio, ensure your local network allows access to `*.outsystems.dev` domains. For end-users to access ODC apps, their network must allow access to the `*.outsystems.app` domain or the [custom domain](../manage-platform-app-lifecycle/domains/custom-domains.md) defined for each stage.

<div class="info" markdown="1">

ODC Portal and ODC Studio validate authentication tokens against UTC time. If your computer's clock drifts more than 5 minutes from the actual time, token validation fails and you can't log in. Enable the "set time automatically" setting in your operating system to prevent this issue.

</div>

## ODC Portal

Use the most recent version of any of the following browsers:

* Edge
* Firefox
* Google Chrome
* Safari

## ODC Studio

Before you set up ODC Studio, make sure your computer meets the following requirements.

<div class="info" markdown="1">

If your network uses an HTTP proxy, then refer to [How to configure HTTP proxy in ODC Studio](configure-http-proxy.md) for configuration instructions.

</div>

### Minimum recommended hardware requirements

The following are the minimum recommended hardware requirements. However, keep in mind that many factors, such as workload, can affect performance.

* 1.8 GHz dual-core processor or better
* 2 GB of RAM (4 GB recommended)
* 1 GB of free disk space

### Operating systems

OutSystems supports the following operating systems. This list is subject to change. OutSystems supports operating systems for six months after the manufacturer's end-of-life date.

* macOS:
    * macOS Golden Gate since ODC Studio 1.7.29
    * macOS Tahoe since ODC Studio 1.6.5
    * macOS Sequoia since ODC Studio 1.5.0

* Windows:
    * Windows 11 (64-bit) since ODC Studio 1.3.15
    * Windows 10 (64-bit)

### Network access requirements {#network-odc-studio}

ODC Studio requires outbound TCP 443 access to `*.outsystems.com` and `outsystems.com` for the following features:

* What's new dialog
* Automatic updates
* Telemetry, feedback, and error submission
* Creating apps from sample apps
* In-product documentation links

### Requirements for client-side debugging

To perform client-side debugging in ODC Studio using a desktop browser, use the most recent version of any of the following browsers:

* Google Chrome
* Microsoft Edge (only available for Windows)

## Software requirements for app users

The following sections specify the software requirements for Apps developed in ODC.

<div class="info" markdown="1">

**End User Requirements**: Support for OutSystems browser continues for 6 months after the end of the support date announcement. This support applies to all end-users running OutSystems on that particular browser.

</div>

### Web apps

Use the most current version of the following browsers:

* Edge
* Firefox
* Google Chrome
* Safari

### Progressive web apps

* The default browser for the most current stable version of Android.
* The default browser for the most current stable version of iOS.

### Native mobile apps

For more information about the latest supported Android and iOS platform versions and the minimum requirements to generate mobile apps, refer to [Mobile Apps Build Service (MABS)](https://success.outsystems.com/support/release_notes/mobile_apps_build_service_versions/)

### Client-side traces

ODC supports the following client-side trace request limits:

* Up to 400 trace requests every minute and 3500 requests daily per stage.

### Supported external data sources

<div class="info" markdown="1">

OutSystems only supports database versions that are supported by their respective vendor.

</div>

The following versions of systems are supported to integrate with ODC using [Data Fabric](../integration-with-systems/external-databases/intro.md):

* **Microsoft SQL Server**:

    * SQL Server 2016
    * SQL Server 2017
    * SQL Server 2019
    * SQL Server 2022

* **Azure SQL**:

    * Azure SQL Database
    * Azure SQL Managed Instance

* **PostgreSQL**:

    OutSystems supports self-managed, Aurora, and Azure provisions for PostgreSQL.

    * PostgreSQL 12
    * PostgreSQL 13
    * PostgreSQL 14
    * PostgreSQL 15
    * PostgreSQL 16
    * PostgreSQL 17

* **MySQL**

  OutSystems supports self-managed, Aurora, and Azure provisions for MySQL.

    * MySQL 8.0
    * MySQL 8.4

* **SAP**:

  OutSystems supports SAP OData and SAP BAPI for the following integrations:

    * SAP ECC 5.0 or higher
    * SAP S/4HANA

* **Salesforce**

* **Oracle**

  OutSystems supports Oracle single-instance database and Oracle Real Application Clusters (RAC).
  
  To connect to Oracle RAC, use a Private Gateway with Oracle Connection Manager (CMAN) configured in Traffic Director Mode as a proxy between ODC and the Oracle Single Client Access Name (SCAN). For configuration details, refer to [Create connections to external data
  sources](../integration-with-systems/external-databases/create-connection-external-data.md).

    * Oracle 19c

For more information, refer to [Integrate with external data sources using Data Fabric](../integration-with-systems/external-databases/intro.md).

### Supported external identity providers { #supported-external-identity-providers }

ODC supports all IdPs that follow the OIDC standard. The following IdPs have been successfully tested to integrate with ODC apps:

* LinkedIn
* Google
* Ping Federation Identity
* Facebook
* Apple
* Microsoft Entra ID (formerly known as Azure AD)
* Microsoft Entra External ID (formerly known as Azure AD B2C)
* Okta
* Keycloak

For more information, refer to [Configure authentication with external identity providers](../manage-platform-app-lifecycle/external-idps/intro.md).

## Platform limits

The following table shows the limits of the ODC to keep in mind when you are building apps. Unless otherwise noted, each limit is stage-specific. These limits cannot be exceeded and may cause errors or a drop in performance if reached.

<div class="info" markdown="1">

In a [multi-portfolio organization](../manage-platform-app-lifecycle/portfolios/portfolios-overview.md), stage-specific limits apply to each portfolio's stages.

</div>

The general platform limits are:

| **Name** | **Limit** | **Description** |
| ---------------------------------------- | :-------: | ----------------------------------------------------------------------------------------------------------------------- |
| DB backup retention (days) | 30 | The maximum number of days database backups are retained. |
| Expose REST API method timeout (seconds) | 60 | The maximum amount of time an Expose REST API method executes before timing out. |
| Service action timeout (seconds) | 100 | The time a service action waits for a response before timing out. |
| Timer execution timeout (minutes) | 60 | The maximum time a timer can execute. |
| Entity Action Execution duration (seconds) | 30 | The maximum execution duration of a single Entity Action in seconds. |
| Upload request size (MB) | 28.6 | The maximum file size allowed when uploading. To upload larger files, use the **File** data type, which supports files up to 2 GB. For more information, refer to [File data type](../building-apps/data/binaries/binaries-native-cloud.md). |
| End-user session | Configurable | The maximum session duration for end-users accessing apps depends on the session settings configured for each stage. You can [configure session duration and idle timeout](../user-management/configure-user-session.md) per stage. |
| Member session (hours) | 12 | The maximum session duration for members (IT-users) accessing the ODC Portal and ODC Studio. This value can't be changed. Applies to your whole organization. |
| Invitation verification token (days) | 7 | The maximum duration the verification token is valid for the user to complete their registration. |
| Self-registration verification token (minutes) | 15 | The maximum duration within which the user can complete the self-registration process. |
| Compute Instances (per app) | 16 | The maximum number of compute instances that can be consumed when scaling apps horizontally. Each stage also has an overall compute instances capacity limit, a cumulative total shared across all apps, agents, workflows, and timers in that stage. When other assets in the stage already consume most of that overall capacity, an app stops scaling once the stage-level limit is reached, even if it hasn't reached its own 16 CI limit. For more information, refer to [Monitor ODC resource capacity](capacity-limits.md#resource-type-capacity-limit). |
| Analytics Stream connections | 5 | The maximum number of Analytics Stream connections that can exist simultaneously. |
| Max IP Filter Rules | 20 | The maximum number of IP filter rules that can be added to each IP filter group. |
| Max IP Addresses (per rule) | 20 | The maximum number of IP addresses that can be added to each IP filter rule. |
| API clients | 35 | The maximum number of API clients that can be defined. Applies to your whole organization. |
| Non-production stages | 10 | The maximum number of non-production stages that can be added to a portfolio. |

<div class="info" markdown="1">

The 16 CI **Compute Instances (per app)** limit is a ceiling, not a guarantee.
</div>

### Logs and traces

The logs and traces limits are:

| **Name** | **Limit** | **Description** |
| ---------------------------------------- | :-------: | ----------------------------------------------------------------------------------------------------------------------- |
| App log retention (days) | 28 | The maximum number of days that logs are retained (plus 21 days of additional backup). |
| Log rate/minute (thousands) | 2 | The maximum rate at which logs can be captured, in thousands per minute. |
| Log size (MB) | 1 | The maximum size of a log record, in MB, streamed with Analytics Stream. |
| Logs shown in ODC Portal | 10 000 | The maximum number of log entries a single search returns in the ODC Portal. If a search matches more entries, narrow the time window so the matching entries fall within this limit. |
| Trace retention (days) | 30 | The maximum number of days that traces are retained. |
| Trace size (number of spans) | 8 000 | The maximum number of spans per trace shown in the ODC Portal. |
| Trace size (KB) | 12288 | The maximum size of a trace, in KB. |
| Trace spans rate/minute (thousands) | 50 | The maximum rate at which trace spans can be captured, in thousands per minute. |
| Trace span size (KB) | 1 | The maximum size of a trace span, in KB, streamed with Analytics Stream. |

### Events {#events}

The event limits are:

| **Name** | **Limit** | **Description** |
| ---------------------------------------- | :-------: | ----------------------------------------------------------------------------------------------------------------------- |
| Concurrent events | 100 | The maximum number of events that can run concurrently per app, regardless of the number of containers supporting the app. |
| Event duration (minutes) | 2 | The maximum duration of a handler of an event in minutes. |
| Events per queue | 10 000 | The maximum number of events that can be queued. Upon reaching the limit, an exception is thrown. |

### Custom code

The custom code limits are:

| **Name** | **Limit** | **Description** |
| ---------------------------------------- | :-------: | ----------------------------------------------------------------------------------------------------------------------- |
| Custom code execution duration (seconds) | 95 | The maximum time a single custom code function can execute. |
| Custom code memory (MB) | 1 024 | The maximum memory available for custom code functions while executing. |
| Custom code storage (MB) | 512 | The maximum amount of ephemeral storage available for custom code functions while executing. |
| Custom code payload size (MB) | 5.5 | The maximum payload for inputs and outputs of a custom code action. |

### Workflows

The workflow limits are:

| **Name** | **Limit** | **Description** |
| ---------------------------------------- | :-------: | ----------------------------------------------------------------------------------------------------------------------- |
| Workflow activity max duration (seconds) | 120 | The maximum duration of a workflow activity. |

### Mentor

The Mentor limits are:

| **Name** | **Limit** | **Description** |
| ------------------------------------------- | :-------: | ----------------------------------------------------------------------------------------------------------------------- |
| App Generator max apps generated per day | 20 | The maximum number of apps that can be generated in a day. |
| App Generator max apps generated per minute | 2 | The maximum number of apps that can be generated in a minute. |
| App Editor tab per user and app | 1 | The maximum number of App Editor tabs that can be opened per user and app |

### Semantic search and knowledge bases

Semantic search over text attributes, semantic search over File attributes, and knowledge bases have usage limits and a maximum file size. Each limit is one of the following types:

* **Soft limit**: The feature keeps working when your usage reaches the limit.
* **Hard limit**: The platform doesn't process content above the limit.

The platform counts the usage limits for each tenant instead of for each stage.

The semantic search and knowledge base limits are:

| **Name** | **Limit** | **Type** | **Description** |
| ---------------------------------------- | :-------: | :--------: | ----------------------------------------------------------------------------------------------------------------------- |
| Query executions per day | 5 000 | Soft limit | The maximum number of query executions per day. Semantic search over text attributes, semantic search over File attributes, and knowledge bases share this limit. |
| Indexed storage for semantic search over File attributes (GB) | 50 | Soft limit | The maximum size of the index for semantic search over File attributes. |
| Indexed storage for knowledge bases (GB) | 50 | Soft limit | The maximum size of the index for knowledge bases. |
| File size for semantic search over File attributes (MB) | 20 | Hard limit | The maximum size of a file that the platform indexes in a searchable File attribute. The platform skips larger files and writes an entry in the app logs. |
| Knowledge base file size (MB) | 20 | Hard limit | The maximum size of a file that you upload to a knowledge base. |

Semantic search over File attributes and knowledge bases count their indexed storage separately from each other.

Semantic search over text attributes stores its index in the app database. The index counts toward the database storage of each stage and has no separate storage limit. For more information, refer to [Resource types and capacity limits](capacity-limits.md#resource-type-capacity-limit).

### ODC REST APIs

For information about ODC API rate limits, refer to [Rate limits for the APIs](../reference/apis/public-rest-apis/rate-limiting.md).

### Default timeout in seconds

The maximum value of the **Default Timeout in Seconds** property is 60 seconds for queries or actions initiated on the client side. The default value of the property is 10 seconds. You can change the default value in the App properties configuration menu, under the Advanced settings.

![Screenshot of the app properties editor with the Default Timeout in Seconds field highlighted under Advanced settings](images/edit-app-properties-odcs.png "App Properties Default Timeout Setting")

For queries or actions inside timer logic, the maximum timeout value is 60 minutes.

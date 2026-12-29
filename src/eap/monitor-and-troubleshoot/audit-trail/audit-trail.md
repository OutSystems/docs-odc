---
helpids: 30635
summary: OutSystems Developer Cloud (ODC) audit trail shows, exports, and streams platform logs so you can audit actions and troubleshoot issues.
tags:
  - Events
  - Logging
  - Monitoring
  - Roles
  - Security
  - Troubleshooting
guid: 3f3bc6b9-7335-4d8b-bb41-2eb396b86f3c
locale: en-us
app_type: mobile apps,reactive web apps
platform-version: odc
figma: https://www.figma.com/design/IStE4rx9SlrBLEK5OXk4nm/Monitor-and-troubleshoot-apps?node-id=3861-224&p=f&t=UTR7yaSje93yuY9L-0
outsystems-tools:
  - odc portal
coverage-type:
  - remember
  - understand
  - apply
content-type:
audience:
  - Platform administrator
topic:
  - audited-operations-scope
  - stream-audit-logs
  - view-audit-logs
isautopublish: true
---
# Audit trail

<div class="info" markdown="1">

This functionality uses the Data platform, which may process data outside your ODC organization region to provide its capabilities. For more information, refer to [Data platform](../../manage-platform-app-lifecycle/platform-architecture/intro.md#data-platform).

</div>

Within the OutSystems ODC platform, an **audit trail** is a critical, chronological record of actions that have affected specific platform operations. This evidence is crucial for fulfilling compliance initiatives and organizational policies, as most forms of auditing are subject to industry standards such as HIPAA and SOX, or country-specific legal regulations.

An audit trail provides an effective way to track temporal information. Every significant action creates a record detailing what happened and when. For effective analysis, these records must be collected in a central place where they can be searched, correlated, and analyzed – for ODC, this central place is the **ODC Portal** > **Management** > **Admin** > **Audit trail**.

ODC's audit trail provides you with a comprehensive, immutable record of significant actions and changes within your environment. It helps you monitor security, maintain compliance, and troubleshoot operational issues by clearly showing who did what, where, and when across your platform.

<div class="info" markdown="1">

In a multi-portfolio organization, an audit trail logs events across the organization. Each entry includes portfolio context, which helps you distinguish stage-level events across portfolios. For more information about portfolios, refer to [Asset portfolios](../../manage-platform-app-lifecycle/portfolios/portfolios-overview.md).

</div>

An audit trail offers significant advantages:

* **Compliance**: Verifiable documentary evidence to meet regulatory standards and internal policies.

* **Troubleshooting**: Help diagnose operational issues by revealing who made changes, where they were made, and when.

* **Incident response**: Crucial for reconstructing events, tracing malicious activity, and understanding the scope of any breach.

* **Real-time monitoring**: Stream audit logs directly to your SIEM tools for continuous threat detection and centralized security operations.

## Prerequisites

Before you can view or export audit logs, you must have the **Audit Trail View** role.

## View an audit trail in the ODC Portal

From the **Audit trail** interface, you can:

* **View logs from the last 30 days**: You can access a rolling 30-day log history directly in the Portal. Audit logs up to 3 months old [can be exported to CSV](#export-csv).
  
* **Search and filter log attributes**: Easily find what you're looking for by searching and filtering on core log attributes.

The logs display the most important information about **platform operations**. You can understand:

* **What action happened**: See the specific operation performed.

* **What entity it happened to**: Identify the resource affected.

* **Where it happened**: Pinpoint the environment or scope.

* **When it happened**: Get the exact timestamp.

* **Who did it**: Know which user performed the action.

    ![Screenshot of the ODC Portal showing the Audit trail screen](images/audit-trail-pl.png "Audit Trail Screen")

### Exporting logs to CSV {#export-csv}

You can export your logs to a CSV file. This gives you even more flexibility:

* **Access three months of data**: When you export, you can retrieve logs up to three months old.

* **Export advanced log attributes**: Get detailed information by exporting advanced log attributes that aren't visible in the ODC Portal.

* **Upload to your SIEM tool**: Upload your audit trail data to your SIEM tool of choice for further analysis.

To download your logs, click the **Export trail** button. This downloads a CSV file directly to your local machine.

![Screenshot of the ODC Portal showing the Export trail screen](images/export-audit-trail-pl.png "Export Trail Screen")

<div class="info" markdown="1">

For continuous, automated log delivery to your SIEM tool without manual exports, refer to [Stream audit trail logs](audit-trail-streaming.md).

</div>

#### Export limitations

Keep the following in mind when exporting:

* **Export up to 50,000 log rows**: If your selected date range contains more than 50,000 log rows, an error is displayed, and the download will be blocked. To resolve this, select a smaller date range.

* **Export 20 files per day**: You can export a maximum of 20 files per day. To re-download the previously generated files from the last 24 hours, click **Export Trail**.

## Stream audit trail logs to SIEM tools

For organizations requiring real-time security monitoring and extended log retention, ODC offers audit trail streaming. This capability allows you to automatically stream audit logs to your preferred SIEM solutions, such as Datadog, Splunk, or AWS Firehose.

With audit trail streaming, you can:

* Receive audit logs in real-time as events occur
* Retain logs beyond the 30-day viewing period and 3-month export limitation
* Integrate ODC audit data with your existing security infrastructure
* Set up automated alerts and anomaly detection
* Eliminate manual CSV export and upload workflows

For more information about setting up and configuring audit trail streaming, refer to [Stream audit trail logs](audit-trail-streaming.md).

## Track auditable events

ODC's Audit trail helps you oversee operations critical to data security and operational integrity. ODC tracks the following types of auditable operations. These operations relate to user actions and configurations made in the ODC Portal, ODC Studio, and through OutSystems Public APIs.

<div class="info" markdown="1">

Audit trail logs do not track actions made within your app's runtime.

</div>

### User login

Track detailed records of successful logins in your tenant to monitor and analyze access activity.

* User Login

<div class="info" markdown="1">

The audit trail only records successful logins. Failed login attempts aren't audited, so they don't appear in the ODC Portal, in exported CSV files, or in streamed audit logs.

</div>

### User management

Track changes made to user accounts, providing transparency and accountability for administrative actions within your system. This includes actions such as:

* Invite User

* Accept Invite

* Password Reset

* Create User

* Delete User

* Grant Org Role to User

* Revoke Org Role from User

* Grant End User Role to User

* Revoke End User Role from User

### Role management

Track how you grant and revoke access within your organization. This includes both internal and end-user roles.

* Create org role

* Delete org role

* Update org role

* Create end user group

* Delete end user group

* Update end user group roles

* Assign users to end user group

* Unassign users from  end user group

### Team management

Track changes to teams, their members, and the assets they own. These events are organization-scoped.

* Create team (`CreateTeam`)

* Update team (`UpdateTeam`)

* Delete team (`DeleteTeam`)

* Update team members (`UpdateTeamMembers`)

* Update team assets (`UpdateTeamAssets`)

### Portfolio management

Track portfolio-level changes, such as renaming a portfolio or changing the order of its stages. These events are portfolio-scoped.

* Update portfolio (`UpdatePortfolio`)

* Reorder stages (`ReorderEnvironments`)

### Stage management

Track stage-level changes, such as renaming a stage or requesting to wake up a hibernated stage.

* Update stage (`UpdateEnvironment`)

* Wake up stage (`Awake`)

### Asset management

Get a detailed record of actions on your core app development resources, including web app, mobile app, workflows, libraries, external libraries, widget libraries, external connections, search connections, extension libraries, AI agents, and AI models.

* Create asset

* Create asset revision

* Delete asset

* Publish asset

* Deploy asset

* Undeploy asset

* Apply configuration

* Set configuration

* Update configuration

* CreateExternalConnection  
  
* CreateSearchServiceConnection  

* CreateMCPConnection

* DeleteExternalConnection

* DeleteSearchServiceConnection

* DeleteMCPConnection

### Sharing rule management

Track changes to the sharing rules that decide which assets can use the shareable elements of other assets. This event is organization-scoped. For more information, refer to [Control element reuse with sharing rules](../../manage-platform-app-lifecycle/sharing-rules/sharing-rules.md).

* Update sharing rules (`UpdateSharingRules`)

### Native mobile build management

ODC tracks the following native mobile build and configuration actions:

* Create native build

* Update mobile app iOS configuration

* Update mobile app Android configuration

* Update mobile app extensibility settings

* Upload package to store

### Mentor prompt history access

Track who reads developers' Mentor prompts and downloads their attached files through the Mentor chat history API.

* ReadMentorTranscript

* DownloadMentorAttachment

When an API client calls the API, the **Performed by** column is empty. The **Message** column contains the client ID of the API client and the ID of the session or file that the request accessed. The **Scope** is **Organization**. The **Entity type** is `ContextSession` for a read of a session's prompts and `ContextAttachment` for an attachment download.

The audit trail also records a failed or denied attempt to read the prompts of a session or download an attachment, for example a request for a session that doesn't exist. The record has the status **Failure**. Listing sessions returns no prompts or files, and the audit trail doesn't record it. For more information, refer to [Audit of Mentor prompt history access](../../reference/apis/public-rest-apis/export-mentor-chat-history.md#audit-of-mentor-chat-history-access).

### OutSystems 11 configuration management

Track changes to your configurations for [O11 and ODC platform interoperability](https://www.outsystems.com/tk/redirect?g=6d794961-6191-4e75-a22d-45b8f8b411e3).

* Configure connection to O11 LifeTime environment

### O11 infrastructure management

Track changes to your OutSystems 11 infrastructure configurations.

* CreateInfrastructure

* UpdateInfrastructure

* DeleteInfrastructure

* UpdateEndUserMigrationSettings

### O11 to ODC conversion

Track actions performed during the conversion of OutSystems 11 assets to ODC.

* ConvertCode

* ExportSourceFiles

* DownloadConvertedCode

* MigrateData

* CancelDataMigration

### Secure connectivity management

Track actions related to secure gateway connections between ODC stages and OutSystems 11 environments.

* CreateSecureGateway

* DeleteSecureGateway

* RetrySecureGateway

## Understanding log attributes

There are two types of log attributes: **Foundational** (visible in the ODC Portal) and **Advanced** (visible in CSV exports).

### Foundational attributes

Foundational attributes help you understand key details about each action directly in the ODC Portal interface.

| **Attribute name** | **Definition** |
| ------------------ | -------------------------------------------------------- |
| **Date** | The timestamp of when the audit event was recorded. |
| **Operation** | The specific action you performed. |
| **Entity type** | The type of entity affected by the action. |
| **User** | The human-readable username of the user who performed the action (often an email address). |
| **Scope** | Identifies where the event took place. Displays the portfolio name for portfolio-scoped events, the stage name for stage-scoped events, or `Organization` for organizational-level events (for example, User Login). |
| **Message** | A descriptive message detailing the effect of the action you took. <br/> **Note:**  The message in the ODC Portal **describes the difference** between the previous and updated configuration values. When you export your logs, the **EntityOldValue** and **EntityNewValue** fields show a **complete view of the changed values**. |
| **Status** | The outcome of the operation:<br/><br/>**Success**: The operation completed as expected.<br/><br/>**Failed**: The operation started but didn't complete.<br/><br/>**Unknown**: The operation started, but its completion status isn't confirmed (often indicates a system issue). |

### Advanced attributes

When you export your audit data to a CSV file, additional, more detailed attributes are provided.

| **Attribute name** | **Definition** | **Data type** |
| ------------------------------- | --------------------------------------------- | ----------------------- |
| **Event_EventId** | A unique identifier for the audit event. | String (unique alphanumeric ID) |
| **Event_TenantId** | The unique identifier for your tenant (organization or customer account). | String (UUID) |
| **Event_PortfolioKey** | The unique identifier of the portfolio where the event took place, if the event is portfolio-scoped. Empty for organizational-level and stage-level events that don't belong to a portfolio. | String (UUID) |
| **Event_PortfolioName** | The human-readable name of the portfolio (for example, `Internal Applications`). Empty for organizational-level events. | String |
| **Event_EnvironmentId** | The unique identifier of the stage where the event took place. | String (UUID) |
| **Event_EnvironmentName** | The human-readable name of the stage (for example, `Production` or `NonProduction`). | String |
| **Event_DateTime** | The timestamp when the audit event was recorded. | ISO 8601 Date-Time String (for example, `2025-02-13T14:35:20Z`) |
| **Event_Request_SourceIp** | The IP address of the user or system that initiated the request. | String (IPv4 or IPv6 address) |
| **Event_Request_TraceId** | A unique identifier used to trace the request across distributed systems. | String (UUID) |
| **Event_Request_UserId** | The unique identifier of the user who performed the action. | String (UUID) |
| **Event_Request_UserName** | The human-readable username of the user who performed the action (for example, `john.doe\@example.com`). | String |
| **Event_Request_EntityType** | The type of entity affected by the action. | String (for example, `User`, `OrgRole`, or `Application`) |
| **Event_Request_EntityId** | The unique identifier of the affected entity. | String (UUID) |
| **Event_Request_EntityName** | The human-readable name of the affected entity (for example, `Developer`, `Team A`, `HR Mgmt App`, `john.doe\@example.com`). | String |
| **Event_Request_EntityOldValue** | The previous value of the affected entity before the action occurred. | JSON (for example, { `role: user` }) |
| **Event_Request_EntityNewValue** | The updated value of the affected entity after the action occurred. | JSON (for example, { `role: user` }) |
| **Event_Request_Action** | The specific action that was performed. | String `(for example, EndUserRoleGrant, OrgRoleUpdate, AppDeploy)` |
| **Event_Effect_Message** | A descriptive message detailing the effect of the action taken. | String (for example, `User permissions updated successfully`) |
| **Event_Response_Status** | The outcome of the operation. | **Success**: The operation completed as expected.<br/><br/>**Failed**: The operation started but didn't complete.<br/><br/>**Unknown**: The operation started, but its completion status isn't confirmed (often indicates a system issue). |

<div class="info" markdown="1">

* **Secret configurations** such as an external database password or an API key, display \*\*\*\*\*\*\* instead of the actual value.

* **Binary configurations** such as uploaded files used for building your app, display \*\*\*\*\*\*\* instead of the binary value. A binary can contain secret data.

* When you add or remove users from end-user groups, the logs show the **difference** between the old value and the new value. All other logs show the old value and the new value. End user groups can contain thousands of user values. To ensure high performance, an audit trail prioritizes showing the smaller `diff` rather than the full list of end users.

* If an OutSystems support agent needs to access your ODC tenant as part of a support ticket, audit trail logs the time of access. Access is automatically revoked when no longer needed, and always expires after a maximum of four hours.

</div>

### How the scope attribute maps to CSV columns

In the ODC Portal audit trail view, the **Scope** attribute shows a single value for each event. In the exported CSV, that information is split across the following columns:

* `Event_EnvironmentId`
* `Event_EnvironmentName`
* `Event_PortfolioKey`
* `Event_PortfolioName`

Which columns have values depends on where the event took place:

| Event scope | `Event_EnvironmentId` | `Event_EnvironmentName` | `Event_PortfolioKey` | `Event_PortfolioName` |
| --- | --- | --- | --- | --- |
| Organizational-level (for example, User Login) | Empty | Empty | Empty | Empty |
| Portfolio-level | Empty | Empty | UUID | Portfolio name |
| Stage-level within a portfolio | UUID | Stage name | UUID | Portfolio name |

When you filter the export by `Event_PortfolioKey`, you get both portfolio-level and stage-level events for that portfolio.

## Related resources

For more information about audit trail and related topics, refer to:

* [Stream audit trail logs](audit-trail-streaming.md)

* [Requirements for streaming audit trail logs](audit-trail-requirements.md)

* [Asset portfolios](../../manage-platform-app-lifecycle/portfolios/portfolios-overview.md)

* [Allowlisting ODC public IP addresses](../../manage-platform-app-lifecycle/odc-public-ips.md)

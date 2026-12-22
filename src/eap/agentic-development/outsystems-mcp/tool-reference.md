---
summary: OutSystems MCP tools reference groups Context, Mentor, Platform, and knowledge base tools for app lookups, app changes, deployments, and monitoring.
tags:
  - Agentic
  - AI
  - Architecture
  - Deploy
  - Forge
  - Mentor
  - Monitoring
guid: a76b6c8f-15b1-4080-a049-4c297ef8c92c
locale: en-us
app_type: reactive web apps
platform-version: odc
figma:
outsystems-tools:
  - claude code
coverage-type:
  - remember
  - understand
content-type:
  - reference
audience:
  - Architect
  - Developer
  - Platform administrator
topic:
  - creating-apps
isautopublish: true
---

# Tool reference

This page groups the tools that the agent in your MCP host uses with OutSystems MCP by the workflow they support. For each tool's parameters and behavior, refer to the tool list in your MCP host and the OutSystems skill.

## Tool catalog and service sets {#how-to-read-this-reference}

The OutSystems MCP server publishes the authoritative tool catalog, and your MCP host shows it in its tool list. This page groups that catalog into the three service sets, Context, Mentor, and Platform, so you know which tool to use, and in what order. For more information about the service sets in the platform architecture, refer to [OutSystems MCP request architecture](architecture.md).

* The live tool list is the source of truth for names. The exact set and the tool names change between releases and vary by tenant, so read the tool list in your MCP host before you rely on a specific name.
* This page covers the remote MCP surface only.

## Operations that change tenant state

The OutSystems tool descriptions instruct the agent to restate the operation and wait for your confirmation before it publishes, deploys, rolls back, or installs a Forge asset. Reads, searches, and edits within a Mentor session run immediately. For more information about how confirmation works and why you confirm against a canonical identifier, refer to [Governance in OutSystems MCP](governance.md#confirming-state-changing-operations).

The knowledge base tools also change tenant state when they do the following:

* Create a knowledge base.
* Rename a knowledge base or change its description.
* Upload a file or retry the indexing of a file.
* Delete a knowledge base, which removes it from every stage permanently.
* Delete a file, which removes the file and its indexed content.

## Context services

Use these read-only tools to query your application estate before you change anything.

* **App lookups:** List the tenant's assets, read one app's details, list an app's references to other modules and libraries, and read an app's revision history.
* **Context lookups:** Typed reads over the Enterprise Context Graph, one per object kind, for entities, actions, screens, structures, roles, themes, connections, and AI agents. A cross-type search spans object kinds in one query.

For more information about what the Enterprise Context Graph indexes and when it updates, refer to [Enterprise Context Graph](../../enterprise-context/context-graph.md). For the app introspection workflow, refer to [Inspect apps and their dependencies](introspect-app.md).

## Mentor services

Use these tools to delegate work to Mentor, which creates and edits app models on the server inside a session.

* Start a session.
* Send a prompt to run a turn that creates an app or changes the apps the prompt names, poll the run until it finishes, and cancel a turn.
* Publish the session's edits, and close the session when the work is done.

A session holds the model of each app that Mentor works on in it, and runs one turn at a time. For more information about delegation and sessions, refer to [Delegation to Mentor](mentor-delegation.md).

## Platform services {#platform-services}

Use these tools to publish, deploy, install, manage, and monitor assets. These operations run under the same role permissions as ODC Portal.

* **Publish:** Track a publish's status and read its build messages. A publish starts from a Mentor session. For more information, refer to [Delegation to Mentor](mentor-delegation.md).
* **Deploy:** Promote a build across stages, roll back, list deployments, and read a deployment's status and messages. Run a deployment-impact analysis and track it.
* **External libraries:** Upload, publish, and delete a .NET library, inspect its contents, read its status and logs, and download its source.
* **Environments:** List your tenant's stages and their keys, and read one stage's details and its deployed apps.
* **Observability:** Read an app's runtime logs and traces, read health metrics for one or more apps, and read one stage's health rollup. Health reads require the stage key, which the tools call `env_key`.
* **Code quality:** Start a code quality analysis of one revision of an app or library, read the analysis status with its quality score and findings, and read what a finding's pattern checks and how to fix it. Starting an analysis requires the **Manage code quality findings** permission. Your organization can start up to 10 analyses per minute, across all users.
* **Forge:** Find Forge assets, install or update them, and track the installations.
    * **Catalog:** Search Forge for assets, get recommendations for a need you describe, and read an asset's details and versions. The search is the same search that Forge in ODC Portal uses.
    * **Install and update:** Install or update an asset and its Forge dependencies at the version you choose. OutSystems MCP installs the asset in your organization's [main portfolio](../../manage-platform-app-lifecycle/portfolios/portfolios-overview.md) unless you name another portfolio in your request. To update an asset that's installed in another portfolio, name that portfolio. The installation fails when the asset, or an app or connection it depends on, is already installed in a portfolio other than the target portfolio. A library dependency is the exception, because Package Manager builds the library in the portfolio where it's already installed. Installing requires the **Forge** > **Install/Update assets** permission on the target portfolio. For install errors, refer to [Package Manager Service](../../../error/pkgs/intro.md).
    * **Installations:** Check an installation's status and list recent installations. The list covers the portfolios where you have the **Forge** > **Install/Update assets** permission, and includes installations that anyone started, from an MCP host or from ODC Portal.

For the full publish and deploy workflow, refer to [Evolve an existing app](evolve-app.md). For external libraries, refer to [Extend an app with custom C# code](extend-with-csharp.md). For monitoring in ODC Portal, refer to [Monitoring and troubleshooting apps](../../monitor-and-troubleshoot/monitor-apps.md). For code quality, refer to [Manage technical debt in ODC](../../monitor-and-troubleshoot/manage-technical-debt/managing-tech-debt.md).

## Database performance {#database-performance}

Use these tools to ask about a stage's database load, capacity, and most expensive queries. For an overview of database performance monitoring in ODC Portal, refer to [Database performance monitoring](../../monitor-and-troubleshoot/database-performance/database-performance-overview.md). For how to read the results, refer to [Database health metrics](../../monitor-and-troubleshoot/database-performance/database-performance-metrics.md) and [Identify the highest-load queries](../../monitor-and-troubleshoot/database-performance/database-performance-identify.md).

* **`db_metrics`:** Database load and capacity over time for a stage, over the last 7 days.
* **`db_top_queries`:** The top 20 queries by load for a stage, over a window from 1 hour to 7 days, with the app or element that ran each one.

Database reads require the stage key, which the tools call `env_key`.

<div class="warning" markdown="1">

The top queries by load include each query's SQL statement text. A value written directly into a query, including personal data, can appear in that text, and the agent sends it to the AI provider of your MCP host. To keep personal data out of queries, refer to [Keep personal data out of queries](../../building-apps/ui/creating-screens/best-practices-fetch-display-data.md#personal-data-queries).

</div>

For the full publish and deploy workflow, refer to [Evolve an existing app](evolve-app.md). For external libraries, refer to [Extend an app with custom C# code](extend-with-csharp.md). For monitoring in ODC Portal, refer to [Monitoring and troubleshooting apps](../../monitor-and-troubleshoot/monitor-apps.md). For database monitoring, refer to [Database performance monitoring](../../monitor-and-troubleshoot/database-performance/database-performance-overview.md).

## Knowledge base tools {#knowledge-base-tools}

Use these tools to manage knowledge bases from your MCP host. A [knowledge base](../../building-apps/build-ai-powered-apps/knowledge-base/knowledge-bases-overview.md) is a set of documents that agents and apps in ODC use to ground their answers.

The tools cover the following operations:

* **Knowledge bases:** List, read, create, rename, and delete knowledge bases.
* **Data sources:** List and read the data sources of a knowledge base.
* **Files:** List, read, upload, download, and delete files, and retry the indexing of a file.

Each tool runs under your identity and permissions, like every OutSystems MCP operation. For each tool's inputs and limits, refer to the tool list in your MCP host.

## Legacy modernization tools

To modernize a legacy app into an ODC app, the legacy modernization plugin calls legacy modernization tools on the OutSystems MCP server.

* The tools are available only on tenants enabled for legacy modernization. On other tenants, the tools don't appear in the tool list of your MCP host.
* The agent calls the tools after you install the legacy modernization plugin.

For more information, refer to [Legacy modernization with OutSystems MCP](../legacy-modernization/legacy-modernization-overview.md). To install the plugin, refer to [Get started with legacy modernization](../legacy-modernization/get-started-legacy-modernization.md).

---
summary: The Enterprise Context Graph indexes the objects of the apps, libraries, and workflows in your tenant, so agents find the entities, actions, and screens that already exist before they change an app.
tags:
  - Agentic
  - AI
  - Architecture
  - Data
  - Entities
  - Indexes
  - Mentor
guid: 88381752-3878-49a1-8f2d-46c231f54a5a
locale: en-us
app_type: reactive web apps
platform-version: odc
figma: https://www.figma.com/design/6G4tyYswfWPn5uJPDlBpvp/Building-apps?node-id=11420-10
outsystems-tools:
  - portal
  - odc studio
  - mentor web
  - mentor studio
  - claude code
coverage-type:
  - understand
content-type:
  - conceptual
audience:
  - Developer
  - Architect
  - Tech lead
topic:
  - creating-apps
isautopublish: true
---

# Enterprise Context Graph

The Enterprise Context Graph is a searchable index of the apps, libraries, and workflows in your tenant. It holds the definitions of their objects, such as entities, actions, and screens, from their published revisions. Agents query the index to find the objects that already exist in your tenant before they create or change an app. In AI engineering, the term context graph also names a record of business decisions and the reasoning behind them. The Enterprise Context Graph holds app definitions instead.

## Indexed object types

The Enterprise Context Graph holds one entry for each object in each app, library, and workflow in your tenant, and each entry holds the definition of that object. Each typed lookup returns one object type, and the cross-type search filters by object type. The cross-type search has no filter for AI agents, AI model connections, or Data Fabric connections. It returns them as assets, together with apps and libraries. The following table lists each object type and the contents of its entries.

| Object type | Contents |
| --- | --- |
| Actions | Server and client actions, with their parameters. |
| AI agents | The AI agents in the tenant, and the ones that an app references. |
| AI model connections | The AI model connections that an app uses. |
| Apps and libraries | One entry for each app and library, with its name, its description, and its latest published revision. A library entry also holds the version tag of its latest release. |
| Data Fabric connections | One entry for each Data Fabric connection, with its provider, such as SQL Server or Snowflake, and its configuration in each stage. The entities of the connection and their attributes are entries of the Entities type. |
| Entities | Entities and static entities, with their attributes. A flag on each result marks static entities. |
| Events and timers | The events and timers that an app defines. |
| Processes and process activities | The process of a workflow and its activities, such as human activities and automatic activities. Each activity holds its type and the next activity in the flow. A human activity also holds the screen that it opens, its assignment, and its roles. An automatic activity also holds the service action that it runs. |
| REST integrations | The REST APIs that an app consumes or exposes, and their methods. |
| Roles | The roles that secure an app. |
| Screens and blocks | The screens and blocks of an app. |
| Settings | The settings of an app. |
| Structures | Structures, with their attributes. |
| Themes and images | The themes and images of an app. |

The Enterprise Context Graph holds definitions only. It holds no records from your databases, no runtime data, and no changes that you haven't published.

## Masked text literals

The Enterprise Context Graph masks the text literals in the logic of an app to protect sensitive data. Text in logic sometimes holds values such as passwords, API keys, or connection strings. Masking keeps these values out of the index. A context lookup never passes them to the agent, the MCP host, or the AI model that the agent sends its context to.

Before ODC indexes a definition, it replaces each text literal in an expression outside the UI with a hash, the length of the text, and its category. Text literals in the UI, such as the text of widgets in screens and blocks, keep their original value.

The index holds only the hash, so a context lookup returns the hash in place of the text. For example, the text of an error message in a server action reaches the agent as a hash.

## Context lookups

From an MCP host, the agent reads the Enterprise Context Graph through context lookups, which are read-only OutSystems MCP tools. The following kinds of context lookup are available:

* **Typed lookups:** One lookup for each of the following object types: entities, actions, screens, structures, roles, themes, AI model connections, and AI agents.
* **Cross-type search:** One search across object types. A filter limits the search to one or more object types, which also reaches the types that have no typed lookup, such as blocks, timers, REST integrations, and the processes and activities of workflows.

Context lookups search the index instead of downloading the app model, so the response holds only the objects that match the query. For the list of tools, refer to [Tool reference](../agentic-development/outsystems-mcp/tool-reference.md).

When a context lookup fails, the Context Service returns an error with the `OS-CTXS` prefix. For the cause and the resolution of each error, refer to [Context Service errors](../../error/ctxs/context-service-errors.md).

## Contents of a context lookup result

Each result of a context lookup describes one object in the Enterprise Context Graph. A result holds the following fields:

* The object type, the object key, the name, and the description.
* The name and asset key of the app that the result belongs to.
* A flag that marks an object that the app references instead of owning, and for a library object, the name and key of the library that provides it.
* The definition of the object, such as the attributes of an entity or the parameters of an action.
* For a library object, the version tag of the library release that the entry comes from.

A lookup shortens long field values by default. To read the full definition of an object, the agent requests full fields, and the lookup then returns up to five results for each page.

## App-scoped and tenant-wide queries

You query the Enterprise Context Graph for a single app or across the whole tenant.

* **App-scoped query:** Returns the objects of one app. You identify the app by its asset key or by its name. By default, a typed lookup returns only the objects that the app owns. On request, it also returns the objects that the app inherits from referenced libraries, and each inherited result names the library that provides it.
* **Tenant-wide query:** Searches across the apps, libraries, and workflows in your tenant that you can access.

For each app, the index also holds the library objects that the app references. This is why an app-scoped query returns inherited objects without a separate query to each library.

The following diagram shows how publishing an app, releasing a library version, and publishing a workflow update the entries in the Enterprise Context Graph. It also shows which entries each kind of query reads.

![Diagram in three steps. Step 1: publishing an app updates the app entries, releasing a library version updates the library entries, and publishing a workflow updates the workflow entries. Step 2: inside the Enterprise Context Graph, the app entries hold the objects that the app owns and the library objects that the app references, and each result names its library. The library entries hold the objects that the library owns. The workflow entries hold the processes and activities that the workflow owns. Step 3: an app-scoped query reads the app entries, with owned objects by default and referenced objects on request. A tenant-wide query reads the apps, libraries, and workflows in the tenant that you can access.](images/ecg-entries-query-scope-diag.png "Entries and query scope in the Enterprise Context Graph")

## Search modes

The cross-type search of the Enterprise Context Graph matches a query in one of the following modes:

* **Semantic search:** Matches the query by meaning, so a query that describes a purpose returns objects whose names and descriptions match that purpose.
* **Full-text search:** Matches the exact text of the query.

When the agent specifies no mode, the Context Service selects one. Each result carries the description of its object. A description on a public entity, action, or structure adds text that a search matches.

## Paging and response size

Each context lookup on the Enterprise Context Graph returns results in pages of up to 100 results. The response reports the total number of matches, whether more results exist, and the offset where the next page starts. The agent passes that offset to the next lookup to read the next page.

Each MCP transport has a maximum response size. When a page exceeds it, the lookup returns an error that names two remedies. Lower the number of results for each page and read the rest by offset, or narrow the query, for example to one app. For a step-by-step paging example, refer to [Inspect apps and their dependencies](../agentic-development/outsystems-mcp/introspect-app.md).

## Agents that read the Enterprise Context Graph

The following agents read the Enterprise Context Graph:

* **Mentor:** In Mentor Studio and in Mentor sessions that an MCP host starts, Mentor searches the index for the public elements of other apps and libraries that the app under work can reuse, and for other elements in the tenant. Mentor reads the asset that you have open from its OutSystems Model instead of the index.
* **The agent in an MCP host:** Reads the index through context lookups, for example from Claude Code.

For the other sources that each agent reads, refer to [Context that agents read in ODC](context-agents-read.md).

## Index updates after a publish

The Enterprise Context Graph holds the published revisions of the apps, libraries, and workflows in your tenant. When you publish an app or a workflow, ODC indexes the new revision after the publish completes, and each entry reflects the latest published revision of its asset. A context lookup right after a publish can return the previous revision. For a library, ODC indexes a revision when you release a version of the library.

Changes that you haven't published are absent from context lookups. Mentor reads the asset that you have open from its OutSystems Model, which includes changes that you haven't published.

## Canonical identifiers

Results from the Enterprise Context Graph identify each app by its name and its asset key. The asset key is the identifier of an app or a library in your tenant. You can rename an app, and two apps can share a name, but the asset key stays the same and belongs to one asset only. Before you act on a result, confirm the app by its asset key.

To find apps across the tenant, query one app step by step, and map its dependencies and dependents, refer to [Inspect apps and their dependencies](../agentic-development/outsystems-mcp/introspect-app.md).

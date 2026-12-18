---
summary: A platform context layer gives every agent a shared index, access checks at read time, and stable IDs. ODC enforces access on the platform, and an agent's instructions guide the agent.
tags:
  - AI
  - Agentic
  - Architecture
  - Security
guid: 0e5b2b43-f713-4e09-a56e-f982933e7fa1
locale: en-us
app_type: reactive web apps
platform-version: odc
figma: https://www.figma.com/design/6G4tyYswfWPn5uJPDlBpvp/Building-apps?node-id=11397-151
outsystems-tools:
  - odc portal
  - mentor web
  - mentor studio
coverage-type:
  - understand
  - evaluate
content-type:
  - conceptual
audience:
  - Developer
  - Architect
  - Platform administrator
topic:
  - context-sent-to-provider-odc
  - kb-stage-isolation
  - platform-context-layer
isautopublish: true
---

# Capabilities of a platform context layer

An agent manages the context window of its own session. A platform context layer serves every agent in the tenant with a shared index, permission checks on every request, and stable identifiers.

## Shared index of the apps in your tenant

The Enterprise Context Graph index locates objects in your apps, and the app model remains the source of truth. Agents search the index instead of downloading the app model.

Every agent that reads the Enterprise Context Graph starts from the same index of the apps in your tenant. Mentor Studio and Mentor sessions that an MCP host starts search the index for the objects of other apps when they build and change apps, and the agent in an MCP host searches the same index through context lookups. For what the index holds and how agents query it, refer to [Enterprise Context Graph](context-graph.md).

## Permission checks on every request

OutSystems authorizes every OutSystems MCP tool call, including each Enterprise Context Graph lookup, against the roles of the signed-in ODC user or API client. Each tool call carries the OAuth bearer token of that identity. Context lookups and the searches that Mentor runs return only the objects of the apps that the identity can access.

An operation requires the same permissions as the equivalent action in ODC Portal. If the identity lacks the permission, the operation fails the same way it fails in ODC Portal.

In your apps, the filters that your app logic sets on the Semantic Search node determine which records an end user receives. For more information about the boundaries of each capability, refer to [Context that agents read in ODC](context-agents-read.md).

## Enforced controls and agent instructions

ODC enforces permissions on every request, whichever agent or MCP host sends it. Confirmation before a change is an instruction that the agent follows.

The confirmation instructions come from the OutSystems tool descriptions and the OutSystems skill. Your MCP host can also ask you to approve a tool call before it runs. To require a confirmation that's independent of the agent, set your MCP host to ask you before it runs the OutSystems tools that change your tenant. For more information, refer to [Governance in OutSystems MCP](../agentic-development/outsystems-mcp/governance.md).

## Stable identity through the asset key

ODC identifies each app and library by an asset key, each stage by a stage key, and each operation by an operation key. A key stays the same when you rename the target, so every agent and tool that works with your tenant refers to the same target by the same key. For how to confirm an app by its asset key before you act on it, refer to [Canonical identifiers](context-graph.md#canonical-identifiers).

## MCP connections to and from ODC

MCP connects ODC and AI applications in both directions:

* **Inbound**: MCP hosts, the AI applications that you connect to OutSystems MCP, such as Claude Code or Cursor, call the OutSystems MCP server. The agent in the MCP host reads the Enterprise Context Graph through context lookups and sends app changes to Mentor.
* **Outbound**: ODC connects to custom MCP servers and imports their tools as server actions. The AI agents in your apps call these server actions as tools.

## Stage isolation of context

Each stage has its own business context. A knowledge base has one configuration for all stages, which includes its name and description, its generated `SearchKB<KnowledgeBaseName>` action, and its chunk method. Each stage has its own files and search index, and the platform keeps the files of each stage separate.

An app calls the same search action in every stage, and in each stage the action searches the files indexed in that stage. Entities follow the same model. An entity has the same attributes in every stage, and the database of each stage holds its own records. Data Fabric connections also have a configuration for each stage.

The following diagram shows the parts of a knowledge base that all stages share and the parts that each stage keeps separate, next to the same split for an entity.

![Diagram with a column for each stage: Development, QA, and Production. For a knowledge base, the name and description, the SearchKB action, and the chunk method each span all stages as one shared bar, and the files and the search index are separate in each stage. For an entity, the attributes span all stages, and the records are separate in each stage.](images/kb-stage-scope-diag.png "Shared and separate parts of a knowledge base and an entity across stages")

## Freshness of indexed context

Each capability that indexes content updates its index at a different point:

* **Enterprise Context Graph**: ODC updates the index after you publish an app or a workflow, or release a version of a library, so context lookups return the published revision.
* **Knowledge bases**: The platform indexes each uploaded file in the background. A file is either fully searchable or absent from the results, and ODC Portal shows the status of each file.
* **Semantic search**: Saving a record or uploading a file completes without waiting for indexing. A change appears in search results after the platform processes it.

## Context that leaves ODC

The OutSystems MCP server, the Enterprise Context Graph, and the lifecycle operations run on OutSystems infrastructure and apply the access controls of your tenant. The large language model (LLM) that the agent in an MCP host runs on receives the context that the agent sends while it processes your prompts.

In a security review, treat the context that the agent sends to its LLM as the data that leaves OutSystems infrastructure.

---
summary: Each agent in ODC reads software context or business context from a specific capability. Choose the capability that supplies the context your agent needs.
tags:
  - AI
  - Agentic
  - Architecture
guid: c8eb8221-229c-40c8-a9d0-0fba95f024ee
locale: en-us
app_type: reactive web apps
platform-version: odc
figma:
outsystems-tools:
  - odc portal
  - odc studio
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
  - Tech lead
  - Platform administrator
topic:
  - choose-context-capability
  - context-boundaries
  - context-per-agent
isautopublish: true
---

# Context that agents read in ODC

To predict what an agent finds and which of its results to verify, identify the context that the agent reads. Mentor, the agent in an MCP host, and the AI agents in your apps read different context in ODC.

## Agents that read context in ODC

The agents differ in the component that runs the retrieval. The platform retrieves context for Mentor, while the agent in an MCP host and an AI agent in an app call context lookups and search actions themselves. The following table compares the agents.

| Agent | Where you use it | How it receives context |
| ----- | ---------------- | ----------------------- |
| Mentor | Mentor Studio, Mentor Web, or a Mentor session that the agent in an MCP host starts | Mentor reads the OutSystems Model of the asset that you work on. Mentor Studio and Mentor sessions that an MCP host starts also search the Enterprise Context Graph for the objects of other apps. |
| Agent in an MCP host | The AI application that you work in, such as Claude Code or Cursor | The agent calls OutSystems MCP tools, such as app lookups and context lookups, and receives the results as tool output. |
| AI agent in an app | Your app, while it runs | The agent logic assembles grounding data, and the AI model calls agent actions, such as a knowledge base search. |

## Context each agent reads

Each context capability in ODC supplies either software context or business context, and each capability serves specific agents. The following table lists the capabilities and the agents that read them.

| Capability | Kind of context | Read by |
| ---------- | --------------- | ------- |
| Enterprise Context Graph | Software context | Mentor, and the agent in an MCP host through context lookups |
| Knowledge bases | Business context | AI agents and app logic, through the `SearchKB<KnowledgeBaseName>` server action |
| Semantic search over text and File attributes | Business context | AI agents and app logic, through the Semantic Search node in a server action |
| Search service connections | Business context | AI agents and app logic, through the search action of the connection |
| Data Fabric | Business context | App logic, through Aggregates and SQL nodes, including the logic that assembles grounding data for an AI agent |
| Tools from MCP servers and prebuilt connectors | Business context | AI agents and app logic, through the server actions that ODC imports |

## Boundaries of agent context

Boundaries such as the tenant, the app, the stage, and the permissions of the caller limit what an agent reads, and each capability applies a different set of boundaries. The following table lists the boundaries of each capability.

| Capability | Boundaries |
| ---------- | ---------- |
| Enterprise Context Graph | A query covers one app, with the objects it inherits from libraries on request, or all the apps and libraries in your tenant. Each lookup from an MCP host runs under the identity of the signed-in ODC user or API client. |
| Knowledge bases | Each stage has its own files and search index. A search returns only the files that an administrator uploaded in that stage. |
| Semantic search | Each stage has its own entity data. The filters that you set on the Semantic Search node determine which records the results include, whatever the access of the end user. |
| Data Fabric | Each stage has its own connection configuration. In an organization with several portfolios, each portfolio has its own connections. |
| Tools from MCP servers | The connection authenticates with the method that the MCP server requires, such as user login with OAuth or system-to-system OAuth. |

## Scope of the Enterprise Context Graph

The Enterprise Context Graph supplies software context, which is the definitions of the objects in the apps and libraries of your tenant. For business context, such as records, documents, and external data, agents use knowledge bases, semantic search, and Data Fabric. For the object types that the index holds, refer to [Indexed object types](context-graph.md#indexed-object-types).

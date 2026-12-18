---
summary: Agents in OutSystems Developer Cloud (ODC) read context about your apps and your business. The context comes from the Enterprise Context Graph, knowledge bases, semantic search, Data Fabric, and MCP servers.
tags:
  - AI
  - Agentic
  - Architecture
guid: be278c44-fa00-4fbf-a691-4f813ba23af1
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
content-type:
  - conceptual
audience:
  - Developer
  - Architect
  - Tech lead
  - Platform administrator
topic:
  - context-kinds
  - ecg-definition
isautopublish: true
---

# Enterprise context in ODC

AI agents that build or run apps need facts about your apps and your business, such as the data model of an app or the policies in a document. ODC supplies these facts to agents through the Enterprise Context Graph, knowledge bases, semantic search, Data Fabric, and connections to MCP servers.

## Software context and business context

Agents in ODC read software context and business context. Each kind of context comes from different capabilities and serves different agents.

Software context describes how your apps are built, such as their entities, actions, screens, roles, and dependencies. Mentor Studio and the agent in an MCP host read software context from the Enterprise Context Graph when they build and change apps.

Business context describes what your apps and systems hold, such as records, documents, and data in external systems. The AI agents in your apps read business context while they run, through knowledge bases, semantic search, Data Fabric, and tools from MCP servers.

## Context capabilities by task

Each context capability in ODC supplies the context for a specific task. The following table maps tasks to the capability that supplies their context. The tasks are examples, not a complete list.

| Task | Capability | Kind of context |
| ---- | ---------- | --------------- |
| Find apps across your tenant and inspect their entities, actions, screens, roles, and dependencies | [Enterprise Context Graph](context-graph.md) | Software context |
| Ground an AI agent in documents that an administrator curates, such as policies and manuals | [Knowledge bases](../building-apps/build-ai-powered-apps/knowledge-base/knowledge-bases-overview.md) | Business context |
| Search the text and files in your app data by meaning | [Semantic search](../building-apps/build-ai-powered-apps/semantic-search/semantic-search-overview.md) | Business context |
| Query data in external systems, such as Salesforce or SAP, from your apps | [Data Fabric](../integration-with-systems/external-databases/intro.md) | Business context |
| Give an AI agent tools from external systems | [Tools and connectors](../building-apps/build-ai-powered-apps/tools/intro.md) | Business context |

For more information about the context that each agent reads and the boundaries that apply, refer to [Context that agents read in ODC](context-agents-read.md).

## Context concepts for AI agents

The concept pages in this section describe the practices and platform capabilities behind the context that agents read:

* [Context engineering and context management for AI agents](context-engineering.md) describes the practices that select what an AI model receives at each step, and the limits of a larger context window.
* [Capabilities of a platform context layer](platform-context-layer.md) describes what ODC adds to the context of every agent in your tenant, such as permission checks and stable identifiers.
* [Context in the agentic development lifecycle](context-lifecycle.md) describes the context that each phase needs, from planning a change to operating an app.

## AI and context terminology

Terms such as context graph, context management, and MCP server have more than one meaning in ODC and in AI engineering. For the meaning that the ODC documentation uses for each term, refer to [Context-dependent terms](../agentic-development/agentic-development-terminology.md#context-dependent-terms).

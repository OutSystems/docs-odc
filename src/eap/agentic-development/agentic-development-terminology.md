---
summary: Definitions of the AI terms used in ODC for agentic development and AI-powered apps, such as Mentor, OutSystems MCP, AI agent, knowledge base, and Enterprise Context Graph.
tags:
  - AI
  - Agentic
  - Mentor
  - Mentor Studio
  - Mentor Web
guid: 98283a24-a179-44a1-a706-435a15f8b838
locale: en-us
app_type: reactive web apps
platform-version: odc
figma:
outsystems-tools:
  - portal
  - odc studio
  - mentor web
  - mentor studio
  - claude code
coverage-type:
  - remember
  - understand
content-type:
  - reference
audience:
  - Developer
  - Architect
  - Tech lead
topic:
  - creating-apps
isautopublish: true
---

# AI terminology in ODC

This page defines the AI terms that the ODC documentation uses for agentic development and for AI-powered apps. In agentic development, AI builds and changes your apps. In AI-powered apps, AI runs inside your apps. Each definition states what the term names and links to the page that explains it in depth. The page also explains terms whose meaning depends on the context, such as agent, context graph, and index.

## Development paths

The following terms name agentic development and the three paths you use it through.

| Term | Definition |
| ---- | ---------- |
| Agentic development | The OutSystems Developer Cloud (ODC) capability that builds and changes apps from natural-language requests. You use it through Mentor Studio, Mentor Web, or OutSystems MCP. Every path produces the same OutSystems Model. Refer to [Agentic development](intro.md). |
| Agentic Systems Engineering | The OutSystems approach to building governed, enterprise-ready agentic systems. Agentic development is its app development capability. Refer to [Agentic development](intro.md#platform-foundation). |
| Mentor | The OutSystems AI that builds and modifies OutSystems assets through conversation. Mentor Studio, Mentor Web, and OutSystems MCP all send app changes to Mentor. Refer to [Mentor](coding-agents.md) and [Mentor and the development paths](mentor-and-development-paths.md). |
| Mentor Studio | Mentor inside ODC Studio. You use Mentor Studio to change the asset you have open, such as a web app, a library, or an agentic app. Refer to [AI development in Mentor Studio](mentor-studio/how-it-works.md). |
| Mentor Web | Mentor inside ODC Portal. You use Mentor Web to create a new app from a prompt or a requirements document. Refer to [AI app generation in Mentor Web](mentor-web/how-it-works.md). |
| OutSystems MCP | The OutSystems capability that lets the agent in an MCP host, such as Claude Code or Cursor, build and manage OutSystems apps. OutSystems MCP has two parts: the OutSystems MCP server, which OutSystems hosts for your tenant, and the OutSystems skill, which your MCP host loads. The agent sends app changes to Mentor and runs publish and deploy operations. Refer to [OutSystems MCP](outsystems-mcp/outsystems-mcp-overview.md). |
| Agent Experience | Another name for OutSystems MCP. These pages use OutSystems MCP, which names the same capability in both OutSystems 11 (O11) and ODC. The word agent in the name refers to the AI agent in your MCP host. |

## Mentor and the app model

The following terms name what Mentor reads, what it proposes, and where its work happens.

| Term | Definition |
| ---- | ---------- |
| Blueprint | The structure that Mentor Web proposes for a new app, including entities, screens, and roles, before it generates the app. You review and refine the blueprint, then Mentor Web builds from it. Refer to [Blueprint](mentor-web/blueprint.md). |
| Mentor session | When you work from an MCP host, the server-side session that holds the apps Mentor works on and runs one Mentor turn at a time. The agent in your MCP host starts a Mentor session, sends prompts to it, and publishes the changes from it. Refer to [Delegation to Mentor](outsystems-mcp/mentor-delegation.md). |
| OutSystems Model | The high-level representation of an asset's structure and behavior, also called the app model. Mentor, ODC Studio, and ODC Portal all work on the same OutSystems Model, and the OutSystems compiler turns it into deployable code when you publish. Refer to [Mentor](coding-agents.md#the-model-mentor-works-on). |
| Plan | The set of changes that Mentor Studio proposes for a complex request, before it applies them. You proceed with the plan, review the changes first, or discard it. Refer to [Review and accept the plan](mentor-studio/how-it-works.md#accept-plan). |

## Enterprise context

The following terms name the context that agents in ODC read about your apps and your business, and the practices that shape that context.

| Term | Definition |
| ---- | ---------- |
| Asset key | The identifier of an asset, such as an app or a library, in your tenant. Asset names can change and can collide, and the asset key identifies the asset through renames and name collisions. Refer to [Canonical identifiers](../enterprise-context/context-graph.md#canonical-identifiers). |
| Business context | The context that describes what your apps and systems hold, such as records, documents, and external data. Knowledge bases, semantic search, Data Fabric, and MCP servers supply business context. Refer to [Enterprise context in ODC](../enterprise-context/enterprise-context-overview.md). |
| Context engineering | The practice of selecting and arranging the context that an AI model receives at each step of an agent's task, such as instructions, tool definitions, retrieved knowledge, and history. Prompt engineering is one part of context engineering. Refer to [Context engineering and context management for AI agents](../enterprise-context/context-engineering.md). |
| Context Service | The ODC service that runs searches over the Enterprise Context Graph index. Mentor Studio, Mentor sessions that an MCP host starts, and the context lookups of OutSystems MCP read the Enterprise Context Graph through the Context Service. Errors from the Context Service use the `OS-CTXS` prefix. Refer to [Context Service errors](../../error/ctxs/context-service-errors.md). |
| Context window | The set of tokens that an AI model receives with a request, up to the maximum that the model accepts. Refer to [Context engineering and context management for AI agents](../enterprise-context/context-engineering.md). |
| Enterprise Context Graph | A searchable index of the apps, libraries, and workflows in your tenant, built from their published revisions. The index holds the definitions of their objects, such as entities, actions, screens, structures, roles, and themes. Mentor Studio and Mentor sessions that an MCP host starts search it for the objects of other apps, and the agent in an MCP host searches it through context lookups. Refer to [Enterprise Context Graph](../enterprise-context/context-graph.md). |
| Software context | The context that describes how your apps are built, such as their entities, actions, screens, roles, and dependencies. The Enterprise Context Graph supplies software context about the apps in your tenant, and Mentor also reads the OutSystems Model of the asset that you have open. Refer to [Enterprise context in ODC](../enterprise-context/enterprise-context-overview.md). |

## MCP and OutSystems MCP

The following terms follow the Model Context Protocol (MCP) specification, which defines how AI applications connect to external tools. OutSystems MCP uses these terms for the parts that connect your AI application to OutSystems.

| Term | Definition |
| ---- | ---------- |
| Agent | When you work from an MCP host, the AI model that the MCP host runs and that directs its own tool use. The agent interprets your requests, calls OutSystems tools, and reports the results to you. Refer to [OutSystems MCP](outsystems-mcp/outsystems-mcp-overview.md). |
| Context Services | The group of read-only OutSystems MCP tools that find apps and their objects in your tenant, such as app lookups and context lookups. Context lookups search the Enterprise Context Graph through the Context Service. Refer to [Tool reference](outsystems-mcp/tool-reference.md). |
| Custom MCP server | An MCP server outside OutSystems that you connect to ODC in ODC Portal. ODC imports the tools of a custom MCP server as server actions, and the AI agents in your apps call them as tools. Refer to [Use MCP servers](../building-apps/build-ai-powered-apps/tools/mcp-connectors.md). |
| MCP client | The component inside the MCP host that maintains a dedicated connection to one MCP server. The MCP host creates one MCP client for each MCP server it connects to. Refer to [OutSystems MCP request architecture](outsystems-mcp/architecture.md). |
| MCP host | The AI application you work in, such as Claude Code, Cursor, Kiro, VS Code with GitHub Copilot, or Claude Desktop. The MCP host runs the agent, manages your session, applies its own permission and consent settings, and creates the MCP clients that connect to MCP servers. For the term harness, refer to [Context-dependent terms](#context-dependent-terms). Refer to [Connect MCP hosts to OutSystems MCP](outsystems-mcp/connect-mcp-hosts.md). |
| Model Context Protocol (MCP) | An open protocol that connects AI applications to external tools and data. MCP defines three roles: the MCP host, the MCP client, and the MCP server. Refer to the [MCP architecture overview](https://modelcontextprotocol.io/docs/learn/architecture). |
| OutSystems MCP server | The remote MCP server at your tenant's `/mcp` endpoint, reached over the Streamable HTTP transport. The OutSystems MCP server is the server part of OutSystems MCP. It exposes the OutSystems tools to the MCP client and runs each tool call against your tenant. Refer to [OutSystems MCP request architecture](outsystems-mcp/architecture.md). |
| OutSystems plugin | The package that delivers the OutSystems skill to Claude Code, Claude Desktop, and the Cursor app. In Claude Code, the OutSystems plugin also registers the OutSystems MCP server for your tenant. Refer to [Connect MCP hosts to OutSystems MCP](outsystems-mcp/connect-mcp-hosts.md). |
| OutSystems Power | The package that delivers the OutSystems skill to Kiro. You install a Power from the Kiro Powers panel. Refer to [Connect MCP hosts to OutSystems MCP](outsystems-mcp/connect-mcp-hosts.md). |
| OutSystems skill | The instructions that tell the agent how to use the OutSystems tools, such as when to confirm an operation and how to sequence a Mentor session. OutSystems packages the skill in the Agent Skills format, as a `SKILL.md` file. Refer to [Connect MCP hosts to OutSystems MCP](outsystems-mcp/connect-mcp-hosts.md). |
| Tool | A function that an MCP server exposes for the agent to call, such as a context lookup, a Mentor prompt, or a deploy. The OutSystems MCP server groups its tools into Context Services, Mentor Services, and Platform Services. Refer to [Tool reference](outsystems-mcp/tool-reference.md). |
| Tool description | The text that an MCP server publishes with each tool to tell the agent what the tool does and how to use it. OutSystems tool descriptions instruct the agent to restate publish, deploy, rollback, and Forge install operations and wait for your confirmation. Refer to [Governance in OutSystems MCP](outsystems-mcp/governance.md). |

## AI in the apps you build

The following terms name AI that runs inside your apps. This AI serves your app's users, while agentic development helps you build the app.

| Term | Definition |
| ---- | ---------- |
| Agent Workbench | The ODC capability for building and managing AI agents. Mentor Studio edits AI agents in Agent Workbench. Refer to [Capabilities and patterns for Mentor Studio](mentor-studio/capabilities.md#element-coverage). |
| Agentic app | An app that uses one or more AI agents to perform tasks, automate workflows, or handle multi-step interactions. Refer to [Agentic apps in ODC](../building-apps/build-ai-powered-apps/agentic-apps.md). |
| AI agent | An orchestrator inside an app that combines AI models, application logic, data sources, and external tools to reach a larger goal. AI agents in ODC run without a user interface. Refer to [Agentic apps in ODC](../building-apps/build-ai-powered-apps/agentic-apps.md#use-ai-agents). |
| AI model | A pre-trained algorithm or deployed machine learning service, such as a large language model, that provides a specific capability, such as summarization, extraction, or generation. An app calls an AI model through its `Call<AIModelName>` server action. Refer to [Agentic apps in ODC](../building-apps/build-ai-powered-apps/agentic-apps.md#ai-models). |
| AI-powered app | An app that applies AI while it runs, to serve its users, such as an app that calls an AI model or an AI agent. Refer to [Build AI-powered apps](../building-apps/build-ai-powered-apps/intro.md). |

## Grounding and retrieval

The following terms name the data that AI agents and AI-powered apps read, and the steps that prepare and search it. Each indexing term states the step where it applies: text extraction, chunking, embedding, or search.

| Term | Definition |
| ---- | ---------- |
| Chunk | A passage of content that the platform splits from a text attribute, a file, or a knowledge base document in the chunking step of indexing. Each chunk is one search result. Refer to [Chunk methods in ODC](../building-apps/build-ai-powered-apps/semantic-search/chunk-methods.md). |
| Chunk method | The rule that the platform applies in the chunking step of indexing to split content into chunks, such as at a fixed number of characters, by sentence, or by document section. Each searchable attribute and each knowledge base has its own chunk method. Refer to [Chunk methods in ODC](../building-apps/build-ai-powered-apps/semantic-search/chunk-methods.md). |
| Data Fabric | The ODC capability that connects your apps to external data sources, such as Salesforce or SAP, so that apps query the data with Aggregates or SQL nodes. Refer to [Integrate with external data sources using Data Fabric](../integration-with-systems/external-databases/intro.md). |
| Embedding | A vector that represents the meaning of a chunk or a query. The platform generates an embedding for each chunk in the embedding step of indexing, and for each query in the search step. Refer to [Semantic search in ODC](../building-apps/build-ai-powered-apps/semantic-search/semantic-search-overview.md). |
| Grounding data | The task-specific data that an AI agent passes to its AI model with each request, assembled by the agent logic from sources such as semantic search, a knowledge base, or an Aggregate. Refer to [Agentic apps in ODC](../building-apps/build-ai-powered-apps/agentic-apps.md#grounding). |
| Knowledge base | A curated set of documents, such as policies and manuals, that an administrator uploads in ODC Portal, separate from app data. The platform extracts the text, chunks it, and generates embeddings, and agents and apps search it through a generated search action. Refer to [Knowledge bases in ODC](../building-apps/build-ai-powered-apps/knowledge-base/knowledge-bases-overview.md). |
| Retrieval-augmented generation (RAG) | A pattern in which an app retrieves relevant content, such as search results, and passes it to an AI model with the request. Refer to [Integrating AI models and search services](../building-apps/build-ai-powered-apps/integrate-ai-models-logic-rag.md). |
| Searchable attribute | A text attribute, or a File attribute that uses the File data type, that you select for semantic search in ODC Studio. After you publish the app, the platform indexes the content of the attribute, and the Semantic Search node searches it. Refer to [Make entity attributes searchable](../building-apps/build-ai-powered-apps/semantic-search/make-attributes-searchable.md). |
| Semantic search | The ODC capability, also known as Native Semantic Search, that returns the chunks closest in meaning to a query, ranked by score, over text attributes, File attributes, and knowledge base documents. Semantic search runs in the search step, after indexing. Refer to [Semantic search in ODC](../building-apps/build-ai-powered-apps/semantic-search/semantic-search-overview.md). |

## Context-dependent terms

Some terms mean different things depending on the context they appear in, such as working from an MCP host, the apps you build, or the wider AI industry. Each of the following entries names the contexts and the term these pages use in each one.

| Term | Definition |
| ---- | ---------- |
| Agent | When you work from an MCP host, the agent is the AI model in your MCP host that calls OutSystems tools. In the apps you build, an AI agent is an orchestrator that runs inside the app. On the Mentor page, Mentor's agents are the internal parts of Mentor that plan and build changes. Refer to the entries for Agent, AI agent, and Mentor on this page. |
| Context graph | In ODC, the Enterprise Context Graph indexes the definitions of the objects in the apps and libraries in your tenant, and it holds no records of business decisions. In AI engineering, context graph also names a record of business decisions and the reasoning behind them. Refer to the entry for Enterprise Context Graph on this page. |
| Context management | In agent engineering, context management means setting what an agent's context window holds during a run and across runs. In knowledge management, it means curating and governing the information that an organization's agents read. Refer to [Context engineering and context management for AI agents](../enterprise-context/context-engineering.md). |
| Environment | In O11, an environment is where you develop, test, or run apps, such as Development or Production. ODC uses a tenant instead, and your tenant has stages, such as Development and Production, that you deploy assets to. The OutSystems MCP server and the OutSystems skill use environment for a stage, for example in the **Environments** tools and the `env_key` parameter. These pages use tenant and stage for ODC. Refer to [Deploying assets](../deploying-apps/deploy-apps.md). |
| Harness | In AI engineering, an agent harness is the software around an AI model that runs its tool loop and manages its memory and context. MCP hosts such as Claude Code include their own agent harness. In some OutSystems tool descriptions and setup guides, harness means the MCP host. These pages use MCP host for the application you work in. Refer to the entry for MCP host on this page. |
| Index | The Enterprise Context Graph index holds the objects of the published revisions of the apps and libraries in your tenant. ODC updates the index after you publish an app or release a version of a library. The indexes of knowledge bases and semantic search hold the embeddings of chunks, which the platform updates in the background. Refer to the entries for Enterprise Context Graph, Embedding, and Semantic search on this page. |
| MCP | Model Context Protocol (MCP) is the open protocol that connects AI applications to external tools. OutSystems MCP is the OutSystems capability that connects the agent in your MCP host to your tenant. In the apps you build, an AI agent calls external MCP servers to use their tools. Refer to the entries for Model Context Protocol (MCP) and OutSystems MCP on this page, and to [Use MCP servers](../building-apps/build-ai-powered-apps/tools/mcp-connectors.md). |
| MCP server | The OutSystems MCP server receives tool calls from the agent in an MCP host and runs them against your tenant. A custom MCP server is an external server that ODC connects to, and ODC imports its tools as server actions for the AI agents in your apps. Refer to the entries for OutSystems MCP server and Custom MCP server on this page. |
| Model | In ODC, the OutSystems Model is the representation of an asset that Mentor and ODC Studio change. In AI, a model is a pre-trained model, such as a large language model, that an app, an AI agent, or the agent in an MCP host runs on. Refer to the entries for OutSystems Model and AI model on this page. |
| OutSystems MCP | In ODC, OutSystems MCP connects the agent to an MCP server that OutSystems hosts for your tenant and works across the tenant. In O11, OutSystems MCP connects the agent to the Service Studio MCP server on your machine and works on the module you have open. Refer to [Use OutSystems MCP in ODC alongside O11](outsystems-mcp/use-with-o11.md) and to [OutSystems MCP](https://www.outsystems.com/tk/redirect?g=716a959b-9b36-4098-9e85-182bba489d8c) in the O11 documentation. |

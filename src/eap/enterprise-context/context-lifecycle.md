---
summary: Each phase of agentic development, from planning to operation, needs different context. ODC capabilities supply that context in each phase.
tags:
  - AI
  - Agentic
  - Development lifecycle
guid: d0ae167f-b625-4da2-9b14-c3d9a5c1c540
locale: en-us
app_type: reactive web apps
platform-version: odc
figma: https://www.figma.com/design/6G4tyYswfWPn5uJPDlBpvp/Building-apps?node-id=11397-150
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
  - context-in-lifecycle
isautopublish: true
---

# Context in the agentic development lifecycle

Each phase of agentic development needs different context, from the app estate during planning to logs and traces during operation. ODC capabilities supply the context for each phase.

The following table summarizes the context of each phase, the capabilities that supply it, and what you verify before you continue.

| Phase | Context that agents read | Supplied by | What you verify |
| ----- | ------------------------ | ----------- | --------------- |
| Plan and specify | The existing apps, their dependencies, and the requirements for the change | The Enterprise Context Graph, your prompts, and requirements documents | Each target app, by its asset key |
| Build | The objects of your apps, and business context for the AI agents in the app | The Enterprise Context Graph, the OutSystems Model, knowledge bases, semantic search, Data Fabric, and MCP servers | Search filters that return only the records that the user can access |
| Review and test | The plan and the proposed changes | Mentor Studio | The plan, and the roles and permissions, before you merge |
| Deploy and run | The data and knowledge base files of each stage | Each stage, and the deployment-impact analysis | The affected apps and dependencies, and the knowledge base files in each stage |
| Operate and maintain | App logs, traces, and health | The OutSystems MCP server and ODC Portal | The stage that each log, trace, or health read covers |

## Context in the plan and specify phase

Before an agent designs a change, it reads the existing apps, their dependencies, and the requirements for the change. The context comes from the following sources:

* **Existing apps**: The Enterprise Context Graph supplies the apps in your tenant, their objects, and their dependencies and dependents. From an MCP host, the agent reads them through app lookups and context lookups.
* **Requirements**: You describe the change in a prompt or provide a document. In Mentor Web, you can upload a requirements document and review the blueprint before Mentor Web generates the app. In Mentor Studio, you can attach a file as context.

Before an agent changes an app, confirm the target app by its asset key.

## Context in the build phase

While an agent builds or changes an app, it reads the objects of your apps through the Enterprise Context Graph. Mentor reads the OutSystems Model of the asset that you work on, and it reuses the public elements that other assets expose, such as entities and actions.

AI agents in the app read business context while the app runs. The agent logic assembles grounding data from sources such as knowledge bases, semantic search, and Aggregates, including Aggregates over Data Fabric entities. The AI model also calls tools from MCP servers as agent actions.

The following diagram shows the context that each agent reads at build time and at run time. Each arrow points from a context source to the agent that reads it, and the diagram shows only the documented context sources.

![Diagram with two phases separated by publish and deploy. At build time, agents read software context: Mentor reads the OutSystems Model and the Enterprise Context Graph, and the agent in an MCP host reads the Enterprise Context Graph. At run time, the AI agent in the app reads business context from knowledge bases, semantic search, Data Fabric, and tools from MCP servers, through its agent logic and tools.](images/build-runtime-context-diag.png "Context that agents read at build time and at run time")

<div class="warning" markdown="1">

The Semantic Search node returns results without checking whether the end user can access a record or a file. Set filters that return only the records that the user can access.

</div>

## Context in the review and test phase

The OutSystems compiler applies the same security, performance, and architecture standards to Mentor output as to assets that you build in ODC Studio. The platform guarantees that the model is valid, and you determine whether it's the correct model for the requirement.

For complex requests, Mentor Studio proposes a plan and generates the changes as a candidate revision. Your app changes only when you merge the revision, in full or element by element. Review the roles and permissions that Mentor sets to confirm that they match your intent.

## Context in the deploy and run phase

Each stage keeps its own data and knowledge base files. After you deploy an app, the app calls the same search actions and Data Fabric entities, and in each stage they return the data of that stage. The platform keeps the knowledge base files of each stage separate, so upload the files to each stage that needs them.

OutSystems checks your permissions on every OutSystems MCP tool call that deploys or changes an app. Before a deployment, the agent in an MCP host can run a deployment-impact analysis, which reports the apps and dependencies that the deployment affects.

## Context in the operate and maintain phase

The OutSystems MCP server reads app logs, traces, and health for one stage per request, and health reads require the stage key. For a health overview across all stages, use ODC Portal.

After you publish a fix, the Enterprise Context Graph returns the objects of the new revision. A file that you upload to a knowledge base appears in search results after the platform indexes it.

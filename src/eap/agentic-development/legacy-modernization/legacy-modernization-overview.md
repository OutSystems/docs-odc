---
summary: Legacy modernization with OutSystems MCP turns validated legacy specs into a running ODC app in the development stage and an Implementation Report.
tags:
  - Agentic
  - AI
  - Architecture
  - Data Model
  - Development lifecycle
  - Logic
  - Mentor
guid: 253b1944-2f09-4a4c-b035-970ed33289dc
locale: en-us
app_type: reactive web apps
platform-version: odc
figma:
coverage-type:
  - understand
  - evaluate
content-type:
  - conceptual
audience:
  - Architect
  - Business analyst
  - Developer
  - Tech lead
  - Product owner
topic:
  - assess-legacy-modernization-fit
  - legacy-modernization-compiler-standards
  - legacy-modernization-app-governance
  - legacy-modernization-agent-permissions
  - plan-legacy-modernization-effort
isautopublish: true
---

# Legacy modernization with OutSystems MCP

Many organizations depend on legacy apps, which are existing apps built on an older technology stack, such as COBOL, Lotus Notes, or MS Access. Legacy apps hold the business logic that the organization relies on every day, such as data validations, calculations, and approval flows. That logic often exists only in the source code, because the documentation is missing or outdated and the people who wrote the code have left.

Legacy modernization extracts the business logic of the legacy app from its source code and uses it to rebuild the app as an OutSystems Developer Cloud (ODC) app with the same business behavior as the legacy app. You run legacy modernization through an AI agent, such as Claude Code, that connects to OutSystems MCP and uses the legacy modernization plugin. The agent extracts the requirements from the legacy source, and your team validates them. Mentor, the OutSystems AI, then generates a working app and deploys it to the development stage of your ODC tenant. In the end an Implementation Report is generated that lists what the app implements and what remains.

The following diagram shows the path from a legacy app to an ODC app. The agent extracts specifications that describe the architecture and business logic of the legacy app, and Mentor builds a governed ODC app from the specifications. Your team approves the specification, chooses the design, and signs off the final app.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#FFFFFF","primaryTextColor": "#0A141E","primaryBorderColor": "#686E76","lineColor": "#686E76","secondaryColor": "#F5F6FA","clusterBkg": "#F5F6FA","clusterBorder": "#686E76","edgeLabelBackground": "#FFFFFF"}, "flowchart": {"subGraphTitleMargin": {"top": 16, "bottom": 16}}}}%%
flowchart TB
    classDef process  fill:#FFFFFF,stroke:#686E76,color:#0A141E
    classDef stop     fill:#FFFFFF,stroke:#686E76,color:#0A141E

    subgraph ROW[" "]
    direction LR
    subgraph TODAY["<span style='font-size:18px;font-weight:500;white-space:nowrap;padding:0 16px'>Legacy application</span>"]
        direction TB
        L0("<div style='width:300px'>COBOL, JAVA, and .NET<br/>&nbsp;<br/>Decades of business rules<br/>&nbsp;<br/>Knowledge locked in code</div>"):::process
    end

    subgraph EXTRACT["<span style='font-size:18px;font-weight:500;white-space:nowrap;padding:0 16px'>Extract specifications</span>"]
        direction TB
        E0("<div style='width:300px'>Architecture<br/>&nbsp;<br/>Business logic<br/>&nbsp;<br/>Open questions identified for experts</div>"):::process
    end

    subgraph TOMORROW["<span style='font-size:18px;font-weight:500;white-space:nowrap;padding:0 16px'>Build a governed ODC app</span>"]
        direction TB
        N0("<div style='width:300px'>Clean data model<br/>&nbsp;<br/>Reusable UI and logic<br/>&nbsp;<br/>Requirements traced, test status recorded</div>"):::process
    end

    TODAY -->|"<span style='font-size:14px'>Extract and<br/>understand</span>"| EXTRACT
    EXTRACT -->|"<span style='font-size:14px'>Rebuild as<br/>ODC app</span>"| TOMORROW
    end

    HUMAN(["<div style='width:1000px'><b>Human validation:</b> Approve the specification, choose the design, and sign off the final app</div>"]):::stop
    ROW ~~~ HUMAN

    style ROW fill:none,stroke:none
```

You work with an AI agent, such as Claude Code, Cursor, or AWS Kiro, that connects to OutSystems MCP. OutSystems MCP provides the agent a set of tools to work with your ODC tenant. The process has the following stages:

* **Prepare:** You scope the source code of one legacy app and set up the environment. The process begins from what the legacy app does today, not from its documentation, which is often missing or outdated.
* **Extract:** The agent analyzes the legacy source and produces specifications, which are structured written descriptions of the app's requirements. Each requirement cites the part of the source that it comes from. The specifications include a Business Spec, which describes what the app must do and not how it's built. Extraction runs through tools on OutSystems MCP, so it requires an ODC tenant that's enabled for extraction, in a region that has an analysis endpoint.
* **Validate:** Developers and business stakeholders check the specifications against the legacy source to confirm that no functionality is lost, and resolve open questions. This stage is required because Mentor builds only what the specifications describe, so an error in a specification appears in the generated app.
* **Design:** You start the `/workflow-legacy-app` command with the validated specifications. If you have a design of the app in Figma, you provide its URL as an optional parameter of the command. Otherwise, the agent proposes design options as HTML and CSS mockups. Your team chooses the design that guides the UI. The approved design is the reference that the generated screens are measured against.
* **Generate:** Mentor, the OutSystems AI, generates the data model, screens, and server-side business logic from the approved specifications and the chosen design. The agent publishes the app, checks it in a browser against the requirements and the design that your team selected, and sends fixes back to Mentor. The output is a deployed and working ODC app in the development stage. The agent also writes an Implementation Report, which lists what the build implements, what it tests, and what's still missing.
* **Review:** Developers and business stakeholders review the generated app to confirm that the screens match the design, and that the app keeps the original functionality and meets the business rules. The Implementation Report shows which use cases passed testing against the specifications. If the screens don't match the design, you return to the Design stage. If the screens are correct but the app doesn't meet the business rules, you return to the Generate stage.
* **Go live:** Your team turns the gaps into a backlog, for example building integrations, testing, and preparing data, completes the app, and hands it over before go-live.

The generated app is a standard ODC app, built on the same OutSystems model as every other OutSystems app. When Mentor publishes the app in the development stage, the OutSystems compiler applies the same security, performance, and architecture standards to it as to an app that your team builds manually in ODC. The same governance, deployment, monitoring, and audit processes apply.

The OutSystems MCP server authenticates every request as your ODC user and applies your role and permissions. You run legacy modernization through your agent, which uses the [legacy modernization plugin](https://github.com/OutSystems/outsystems-mcp/blob/main/legacy-modernization/README.md) to call the OutSystems MCP server. The plugin is a set of skills and commands, such as `/extract-requirements`, that you install in your agent (MCP host), for example Claude Code or Codex. For the prerequisites and the detailed process, refer to [Converting a legacy app to an ODC app](modernizing-legacy-apps.md).

## Challenges addressed by legacy modernization {#challenges}

The following table describes the challenges that legacy modernization with OutSystems MCP addresses.

| Challenge | How legacy modernization addresses it |
| --- | --- |
| The rules that drive the business exist only in code, and the people who wrote them have often left. | Extraction recovers requirements from the legacy source, and each requirement cites its source. |
| Documentation is missing or outdated. | You validate the extracted specifications with people who know the business before you build the app. |
| Your team spends time manually building the data model, screens, and business logic. | Mentor automatically generates these components from the approved specifications and the chosen design. Your effort shifts to validating requirements and to the remaining work in the Implementation Report. |
| The new app can behave differently from the original. | The agent checks the published app against the requirements, and the Implementation Report lists what the build covers and what's still missing. |

## Supported legacy stacks {#supported-stacks}

OutSystems modernizes legacy apps that run on a supported stack. Extraction detects the stack from the files that you provide, so an unsupported stack stops the process before any specification exists. OutSystems supports modernizing the following legacy stacks:

* Lotus Notes / Domino (.dxl)
* Unisys AB Suite (.pmodel exports)
* MS Access
* IBM AS/400 (DDS, RPG and CL source), including CA 2E / Synon model exports
* COBOL
* Java
* .NET
* Node.js

## Related resources {#related-resources}

For more information about legacy modernization, refer to the following pages.

### OutSystems MCP tools, security, and limits {#mcp-tools}

For more information about the tools, terminology, security, and limits, refer to the following pages:

* [OutSystems MCP](../outsystems-mcp/outsystems-mcp-overview.md)
* [Connect MCP hosts to OutSystems MCP](../outsystems-mcp/connect-mcp-hosts.md)
* [Mentor delegation](../outsystems-mcp/mentor-delegation.md)
* [Platform guarantees and AI interpretation](../odc-ai-and-platform.md)
* [Security and safeguards](../security-safeguards.md)
* [Known limitations](../ai-limitations.md)

### Modernization strategy {#modernization-strategy}

To learn about the legacy modernization initiative and plan a project beyond the scope of OutSystems MCP, refer to the following pages:

* [Legacy modernization at OutSystems](https://www.outsystems.com/initiatives/legacy-modernization)
* [Legacy modernization strategies, risks, and best practices](https://www.outsystems.com/digital-transformation/how-to-modernize-legacy-applications)

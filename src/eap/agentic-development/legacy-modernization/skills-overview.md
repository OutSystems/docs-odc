---
summary: Legacy modernization plugin skills for OutSystems Developer Cloud (ODC) extract requirements, orchestrate app generation, and produce test evidence.
tags:
  - Agentic
  - AI
  - Plugins
  - Refactoring
  - Testing
  - Workflows
guid: ffd4ce69-9d1d-4821-9787-adb6ac570a85
locale: en-us
app_type: reactive web apps
platform-version: odc
figma:
outsystems-tools:
  - claude code
coverage-type:
  - understand
content-type:
  - conceptual
audience:
  - Architect
  - Developer
  - Front-end developer
  - Tech lead
topic:
  - creating-apps
isautopublish: true
---

# Skills in the legacy modernization plugin

When an AI agent modernizes a legacy app, it makes many decisions, such as how to read the source, which design to follow, when to publish, and how to test. The skills of the legacy modernization plugin give the agent rules for these decisions.

This article is intended for architects, developers, front-end developers, and tech leads who want to understand which skills the plugin includes and what each group of skills does.

## Skills by purpose {#skills-by-purpose}

The plugin groups its skills by the stage of the modernization where the agent uses them. The following diagram shows the groups and the skills in each group.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#FFFFFF","primaryTextColor": "#0A141E","primaryBorderColor": "#686E76","lineColor": "#686E76","secondaryColor": "#F5F6FA","tertiaryColor": "#F5F6FA","edgeLabelBackground": "#FFFFFF","clusterBkg": "#F5F6FA","clusterBorder": "#686E76","nodeBorder": "#686E76"}, "flowchart": {"subGraphTitleMargin": {"top": 16, "bottom": 16}}}}%%
flowchart TB
    classDef process fill:#FFFFFF,stroke:#686E76,color:#0A141E
    classDef orch fill:#FFFFFF,stroke:#686E76,stroke-width:1px

    subgraph EXTRACT["<span style='font-size:18px;font-weight:500;white-space:nowrap;padding:0 16px'>Extract</span>"]
        direction TB
        E1("<b style='display:inline-block;width:260px'>legacy-requirements-extraction</b>"):::process
    end

    subgraph ORCH["<span style='font-size:18px;font-weight:500;white-space:nowrap;padding:0 16px'>Orchestrate: /legacy-modernization:workflow-legacy-app command</span>"]
        direction TB
        subgraph BUILD["<span style='font-size:18px;font-weight:500;white-space:nowrap;padding:0 16px'>Design, build, and fix</span>"]
            direction TB
            B1("<div style='width:260px'>General OutSystems build skills, when installed</div>"):::process
        end

        subgraph PROVE["<span style='font-size:18px;font-weight:500;white-space:nowrap;padding:0 16px'>Hand-over</span>"]
            direction TB
            P1("<b style='display:inline-block;width:260px'>outsystems-test-evidence-pack</b>"):::process
            P2("<b style='display:inline-block;width:260px'>outsystems-handover-docs</b>"):::process
        end
    end
    class ORCH orch

    EXTRACT --> BUILD
    BUILD --> PROVE
```

The diagram doesn't show the `legacy-modernization-overview` skill, which builds the overview page of the legacy modernization process.

Following the arrows, a modernization moves through the stages in this order: Extract, Design, Build and fix, and Hand-over. The Orchestrate frame shows that the `/legacy-modernization:workflow-legacy-app` command runs the design, build, fix, and hand-over stages as one workflow, after you validate the extracted specifications. The designer, developer, and reviewer roles of the command use general OutSystems build skills when those skills are installed. The legacy modernization plugin doesn't include these skills.

## What each group of skills does {#skill-groups}

The following table describes the purpose of each group and where to find the details.

| Group | What the skills do | Skills | For more information |
| --- | --- | --- | --- |
| Extract | Read the legacy source and write the requirements and the Business Spec, with each requirement cited to its source. | `legacy-requirements-extraction` | [Extraction skill](extraction-skill.md) |
| Orchestrate | Run the stages from design to hand-over as one workflow. The command proposes design options and pauses for your choice, builds the app on your tenant, checks the app against the requirements and the design with fix rounds, and then writes the Implementation Report and the test toolkit. | `/legacy-modernization:workflow-legacy-app` command | [Converting a legacy app to an ODC app](modernizing-legacy-apps.md) |
| Hand-over | Write the test suite that checks each requirement, and the Business Spec and Implementation Report. | `outsystems-test-evidence-pack`, `outsystems-handover-docs` | [Testing and reporting skills](prove-app-skills.md) |

## How the agent uses the skills {#agent-usage}

The agent loads a skill when the task matches, and you don't have to name it. Commands such as `/legacy-modernization:extract-requirements` and `/legacy-modernization:workflow-legacy-app` start a workflow, and the agent loads the skills that the workflow needs. In Codex and Kiro, which load skills but not commands, ask the agent to follow the command file in the `commands` folder of the plugin.

The skills guide the agent and don't replace your review. You validate the requirements, choose the design, and review the generated app and the Implementation Report. For more information about the end-to-end process, refer to [Converting a legacy app to an ODC app](modernizing-legacy-apps.md).

## Related resources {#related-resources}

For more information about legacy modernization, refer to the following pages:

* [Legacy modernization with OutSystems MCP](legacy-modernization-overview.md)
* [Converting a legacy app to an ODC app](modernizing-legacy-apps.md)

For the full instructions that the agent follows, refer to the [skills folder](https://github.com/OutSystems/outsystems-mcp/tree/main/legacy-modernization/skills) in the `outsystems-mcp` repository.

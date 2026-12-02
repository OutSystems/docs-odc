---
summary: The outsystems-test-evidence-pack and outsystems-handover-docs skills guide the agent to deliver a rerunnable test suite and the documents that describe what the generated ODC app does.
tags:
  - Agentic
  - AI
  - Plugins
  - Quality Assurance
  - Testing
guid: d1c3e214-f3b5-4217-ac5c-cb109c7464ad
locale: en-us
app_type: reactive web apps
platform-version: odc
figma:
outsystems-tools:
  - claude code
coverage-type:
  - understand
  - apply
content-type:
  - conceptual
audience:
  - Architect
  - Business analyst
  - Developer
  - Tech lead
  - Product owner
topic:
  - creating-apps
isautopublish: true
---

# Testing and reporting skills

Before an app goes live, stakeholders and approvers need a detailed report that explains which requirements the generated app meets and which it doesn't, and they need tests that they can rerun against the running app to confirm the report without relying on the agent. Two skills in the legacy modernization plugin address these needs. The `outsystems-test-evidence-pack` skill turns the flows that the agent tested into a test suite that anyone can rerun. The `outsystems-handover-docs` skill writes the documents that describe the app.

This article is intended for architects, business analysts, developers, product owners, and tech leads who want to understand how the agent tests the app and writes the documents that describe it.

## Prerequisites {#requirements}

The testing and documentation skills need the following:

* The requirements from extraction, in `requirements.json`, because both skills use the same requirement identifiers.
* A published app that the agent can reach in a browser.
* For the test suite, Node.js 20.12 or later, npm, network access to the deployed app, and a download of the Playwright Chromium browser. Python 3.8 or later runs the scripts that scaffold and check the suite.

## Testing and documentation skills in the plugin {#plugin-skills}

The agent loads each skill when the task matches, and you don't have to name them. The following table describes what each skill covers.

| Skill | The agent uses it to | The skill doesn't cover |
| --- | --- | --- |
| `outsystems-test-evidence-pack` | Create a Playwright project with one test for each requirement, a traceability matrix, and an HTML report with traces and screenshots, and hand it over as a zip file. | The pass or fail verdicts of the validation, and the Implementation Report. |
| `outsystems-handover-docs` | Re-derive the extracted requirements into business capabilities, and write the Business Specification and the Implementation Report for the people who approve the go-live. | The structure of the report and the PDF rendering, which the reporter role covers. |

## What the testing and documentation skills produce {#skill-output}

The following table lists what the agent delivers when you close out a run.

| Output | Description |
| --- | --- |
| Test Evidence Pack | A zip file with the Playwright tests, the traceability matrix, and the HTML report with traces. Anyone can rerun it with `npm test`. |
| Implementation Report | A markdown file that measures the built app against the requirements. The file is named after the app and its revision. |
| Business brief | An optional document, named `APP_NAME-business-brief.md`, that describes the app in business terms. The agent writes it when you ask for it. |

Replace `APP_NAME` with the name of the ODC app.

## Related resources {#related-resources}

For more information about legacy modernization, refer to the following pages:

* [Legacy modernization with OutSystems MCP](legacy-modernization-overview.md)
* [Converting a legacy app to an ODC app](modernizing-legacy-apps.md)

For the full instructions that the agent follows, refer to the following pages in the outsystems-mcp repository:

* [outsystems-test-evidence-pack skill](https://github.com/OutSystems/outsystems-mcp/blob/main/legacy-modernization/skills/outsystems-test-evidence-pack/SKILL.md)
* [outsystems-handover-docs skill](https://github.com/OutSystems/outsystems-mcp/blob/main/legacy-modernization/skills/outsystems-handover-docs/SKILL.md)

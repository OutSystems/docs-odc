---
summary: Modernize a legacy app with OutSystems MCP by preparing, extracting, validating, designing, generating, reviewing, and completing an ODC app.
tags:
  - Agentic
  - AI
  - Deploy
  - Mentor
  - Plugins
  - Refactoring
  - Workflows
guid: d62043ac-69c7-4971-b7e3-c3e10f5dc997
locale: en-us
app_type: reactive web apps
platform-version: odc
figma: https://www.figma.com/design/6G4tyYswfWPn5uJPDlBpvp/Building-apps?node-id=11161-3
coverage-type:
  - understand
  - apply
  - evaluate
content-type:
  - process
audience:
  - Architect
  - Business analyst
  - Developer
  - Product owner
  - Tech lead
topic:
  - scope-legacy-source-to-one-app
  - legacy-source-data-handling
  - judge-legacy-spec-readiness
  - resolve-legacy-extraction-gates-failed
  - choose-legacy-design-option
  - decide-legacy-import-data-screen
  - verify-legacy-security-mapping
  - enable-legacy-app-sign-in
isautopublish: true
---

# Converting a legacy app to an ODC app

To rebuild a legacy app as an ODC app, you extract and validate requirements and specifications from the legacy source, choose a design, generate the app, and close the gaps that the Implementation Report lists before go-live. You run the modernization process with the [legacy modernization plugin](https://github.com/OutSystems/outsystems-mcp/blob/main/legacy-modernization/README.md) that you install in your agent.

## Prerequisites {#prerequisites}

The process runs on your ODC tenant through an AI agent, so set up the environment before you extract requirements. You need the following:

* An ODC tenant with Mentor available and legacy extraction enabled.
* An AI agent that loads the legacy modernization plugin, such as Claude Code, Codex, Kiro, or Cursor.
* OutSystems MCP attached to the agent and signed in.
* A browser that the agent can control, so that it can check the published app.
* Legacy source code in a [supported legacy stack](legacy-modernization-overview.md#supported-stacks).

For the complete list, including optional items, refer to [Prerequisites](get-started-legacy-modernization.md#prerequisites). For the installation steps, refer to [Install the plugin](get-started-legacy-modernization.md#install-plugin).

## Stages from legacy source to ODC app {#stages}

Converting a legacy app takes several stages: Prepare, Extract, Validate, Design, Generate, Review, and Go live. The agent runs the commands, your team makes the decisions and validates the results, and Mentor, the OutSystems AI, generates the data model, screens, and server-side logic of the app. The agent passes the app generation to Mentor through OutSystems MCP.

Mentor generates only what the specifications describe, so an error or gap in a specification appears in the generated app. Ensure that you validate the specifications thoroughly before the design and generation start. During the run, the agent pauses for decisions from your team. You decide whether the app gets an **Import Data** screen and which design guides the UI.

The following diagram shows the different stages as you convert a legacy app to an ODC app:

![Swimlane diagram with three lanes: your team, the agent, and Mentor. In Prepare, your team prepares the source code. In Extract, the agent extracts the specifications. In Validate, your team validates the specifications and returns to Extract if they don't match. In Design, the agent starts the run, your team decides on the Import Data screen, the agent prepares the design, and your team chooses the design. In Generate, Mentor generates the app and the agent tests it. If checks fail, the agent retries the failed checks, Mentor fixes the issues, and the agent tests the app again. When checks pass, the agent writes the report. In Review, your team reviews the generated app. If the screens don't match the design, your team returns to Design. If the business rules aren't met, your team returns to Generate. In Go live, your team hands over the app and goes live.](images/legacy-modernization-stages-diag.png)

## Prepare the source {#prepare-source}

After you meet the [prerequisites](#prerequisites), scope the source so that extraction starts with exactly one legacy app. The output is a scoped source folder.

Before you start, collect the following information:

* The folder that holds the source of one app, so that the extraction covers exactly that app. An app that spans several Lotus Notes databases, or a backend with its own front end, is still one app.
* The customer name, which the agent uses to name the output folder and the Business Spec.
* The hostname of the tenant that your OutSystems MCP server points at, because the agent builds the app on that tenant.
* The URL of the Figma file with the app design, if you have one, so that the agent reads the design from Figma. Otherwise, the agent produces HTML and CSS mockups.

<div class="warning" markdown="1">

Extraction reads the design of the app, not its data. The legacy source can contain personal data, for example names in comments, test records or configuration. Before you upload, remove data the extraction doesn't need, such as data exports, and check what your organization permits. Review the extracted specifications for personal data before you share them or use them in prompts, and don't include real personal data in prompts

</div>

For detailed information, refer to the [extract-requirements command](https://github.com/OutSystems/outsystems-mcp/blob/main/legacy-modernization/commands/extract-requirements.md) in the `outsystems-mcp` repository.

## Extract specifications {#extract-specs}

Extraction recovers the requirements that exist only in the legacy source, so the app build doesn't depend on missing documentation. The agent runs extraction on the scoped source folder and the customer name while your team waits. The duration depends on the size and complexity of the legacy source, and varies from under an hour to several hours. Extraction reads the design of the app, not its data, and each requirement cites its source.

To start extraction, run the `/extract-requirements` command.

The output is a folder with specification files and the Business Spec. The Business Spec explains what the app must do and not how to build it. The agent saves the output in the `generated-specs` folder, and the design command needs its path. The file `12-unknowns.md` lists the open questions.

If extraction ends with the status `gates_failed` or with warnings, the specifications are incomplete, and Mentor builds only what the specifications describe. The report names the check that failed. The cause is usually part of the specifications that needs to be generated again, or an analysis that stopped early, and rarely your source. Run extraction again. If you continue anyway, tell the agent that the specifications are incomplete.

For detailed information, refer to the [extract-requirements command](https://github.com/OutSystems/outsystems-mcp/blob/main/legacy-modernization/commands/extract-requirements.md) in the `outsystems-mcp` repository.

## Validate specifications {#validate-specs}

Validation checks the specifications against the legacy app and the business rules before Mentor builds from them. Mentor builds only what the specifications describe, so an error in a specification appears in the generated app. Code shows what a legacy app does but not why, so the specifications can miss the reasons behind business rules.

Your team validates the specifications together with people who know the legacy app and its business rules. The build checks the app only against the requirements as written. If a requirement is wrong or incomplete, the generated app passes and is still wrong.

This stage has no command. Ask someone who knows the legacy app about each of the following items:

* Each item in `12-unknowns.md`.
* Each data set that the data model lists as not accounted for.

For each item, do one of the following:

* Answer the item.
* Mark the item as an accepted gap.

Write the answers in a short notes file next to the specification folder. When you start the build, pass the notes file together with the specification folder.

## Design the app {#design-app}

Design gives your team a UI to approve before Mentor builds any screen. The generated screens are later measured against the design that you choose. You start the design with the `/workflow-legacy-app` command, which continues into generation after you choose a design. You run it with the specification folder, the notes file from validation, and the app name. For the command and its parameters, refer to [workflow-legacy-app command](https://github.com/OutSystems/outsystems-mcp/blob/main/legacy-modernization/commands/workflow-legacy-app.md).

The design has the following steps:

1. The agent starts the run. The run pauses for your team to decide whether the app gets an **Import Data** screen, which loads the app data in bulk from Excel. The agent doesn't add the screen by default.
1. The agent prepares the design. If you provided a Figma URL, the agent reads the design from the Figma file. Otherwise, the agent proposes design options that each cover a few representative screens, as HTML and CSS mockups.
1. The run pauses for your team to choose the design that guides the UI. The agent draws the remaining screens in the chosen design while the build runs.

The output is the approved design that the generated app is checked against.

## Generate the app {#generate-app}

Generation builds the app from the approved specifications and the chosen design, and checks it against the requirements and the design. The same `/workflow-legacy-app` run continues after you choose the design.

The generation has the following steps:

1. Mentor generates the data model, screens, and server-side logic, and a sign-in that stays switched off.
1. The agent publishes the app, checks it in a browser against the requirements and the selected design, and sends fixes back to Mentor for a limited number of fix rounds. The output is a deployed and working ODC app in the development stage.
1. The agent writes the Implementation Report, which lists what the build implements, what it tests, and what's still missing.

## Review the generated app {#review-app}

Review confirms that the screens match the design, that the generated app meets the business rules, and what remains before go-live. Your team, including people who know the business, reviews the screens against the chosen design and the logic against the business rules, using the Implementation Report.

The Implementation Report measures the built app against the requirements. It has one row for each requirement, business rule, and user story, with its status, the screen or entity that satisfies it, whether it was tested, and why it's missing when it isn't implemented or tested. The report is a markdown file named after the app and its revision. For the full structure, refer to [Requirements & Implementation Report](https://github.com/OutSystems/outsystems-mcp/blob/main/legacy-modernization/app/prompts/reporter.md) in the outsystems-mcp repository.

Use the report as follows:

* Turn each requirement that the report marks as not implemented or not tested into a backlog item.
* Compare what the report marks as implemented and tested with how the business works. The report measures the app against the requirements as written, so it doesn't show business rules that the specifications missed.
* If the screens don't match the design, return to the Design stage, as the diagram shows.
* If the screens are correct but the app doesn't meet the business rules, return to the Generate stage.

## Hand over and go live {#hand-over}

Hand over turns the reviewed app into an app that real users can sign in to. Using the Implementation Report, your team works through the backlog, configures and tests end-user roles for screen, server-side, and data access, replaces the seed data with real data, and enables sign-in. Complete the role configuration and testing before you load real data. For more information, refer to [Broken access control](../../security/owasp-a01-broken-access-control.md#end-user-roles). The Implementation Report explains how to load real data for your app, including the seed timers to disable so that a later publish doesn't seed the data again.

Check sign-in with a real tenant user before you deploy. Some sign-in and deployment failures pass every check and still break the app. Then share the Implementation Report with the people who approve the go-live. If they also need a business-level summary, ask the agent for a business brief. The `outsystems-handover-docs` skill derives it from the report.

## Related resources {#related-resources}

For more information about the concepts and tools that the process builds on, refer to the following pages:

* [Legacy modernization with OutSystems MCP](legacy-modernization-overview.md)
* [Get started with legacy modernization](get-started-legacy-modernization.md)
* [OutSystems MCP](../outsystems-mcp/outsystems-mcp-overview.md)
* [Get started with OutSystems MCP](../outsystems-mcp/get-started.md)
* [Connect MCP hosts to OutSystems MCP](../outsystems-mcp/connect-mcp-hosts.md)
* [Mentor delegation](../outsystems-mcp/mentor-delegation.md)

For more information about the plugin commands and skills, refer to the following pages in the outsystems-mcp repository:

* [extract-requirements command](https://github.com/OutSystems/outsystems-mcp/blob/main/legacy-modernization/commands/extract-requirements.md)
* [workflow-legacy-app command](https://github.com/OutSystems/outsystems-mcp/blob/main/legacy-modernization/commands/workflow-legacy-app.md)
* [legacy-requirements-extraction skill](https://github.com/OutSystems/outsystems-mcp/blob/main/legacy-modernization/skills/legacy-requirements-extraction/SKILL.md)
* [outsystems-handover-docs skill](https://github.com/OutSystems/outsystems-mcp/blob/main/legacy-modernization/skills/outsystems-handover-docs/SKILL.md)

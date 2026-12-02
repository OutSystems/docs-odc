---
summary: Legacy requirements extraction with OutSystems Developer Cloud (ODC) recovers business rules, specifications, and unknowns from legacy source code.
tags:
  - AI
  - Agentic
  - Plugins
guid: 1e1bb5f1-3f64-4ae3-8e7a-dcc7869fc6cf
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
topic:
  - legacy-source-data-handling
  - resolve-legacy-unknowns
isautopublish: true
---

# Extraction skill

When a legacy app has no current documentation, ask your agent to extract its requirements from the source code. The `legacy-requirements-extraction` skill tells the agent how to run the extraction on OutSystems MCP, check the result, and report what's missing. The skill is part of the [legacy modernization plugin](https://github.com/OutSystems/outsystems-mcp/blob/main/legacy-modernization/README.md), and it produces the specifications that the generation stage builds from.

This article describes how the agent uses the `legacy-requirements-extraction` skill to extract requirements from your legacy source. For the end-to-end process, refer to [Converting a legacy app to an ODC app](modernizing-legacy-apps.md). It is intended for architects, business analysts, developers, and tech leads who want to understand how the agent extracts specifications from legacy source.

## Prerequisites {#prerequisites}

The skill needs the following:

* OutSystems MCP that you signed in to before you started the session.
* An ODC tenant that's enabled for extraction, for a stack that's enabled in your region.
* A shell with `python3`, which the agent uses to prepare the source and unpack the specifications.

## When the agent uses the extraction skill {#when-to-use}

The agent loads the skill when you point it at legacy source code and ask for the specifications, requirements, or business specification of the app. It also loads the skill when you ask what the app does, or ask for an analysis before a migration. You don't have to type `/extract-requirements`, because the command and the skill run the same extraction.

The skill covers extraction only.

## Example of an extraction run {#extraction-example}

You can start an extraction with a plain request. The following prompt asks the agent to extract the requirements of an app whose source is in a local folder:

```
Extract the requirements from the legacy source in ./legacy/order-tracker. The customer is Example Corp.
```

The agent confirms the sign-in and the scope of the source, runs the extraction, and checks that the specifications are complete. It then prints the path of every file, starting with the Business Spec, and points you to `/workflow-legacy-app` as the next step.

## What the agent does during extraction {#extraction-actions}

The skill defines the steps that the agent runs on the OutSystems extraction service. The agent doesn't write the specifications itself, because the generation stage trusts the specifications as they are.

The agent runs the following steps:

1. Starts an extraction session with OutSystems.
1. Prepares the legacy source for upload. The agent includes only the files that the extraction service needs, and removes stored data from Lotus Notes exports, because the service reads the design of the app and not its data.
1. Uploads the prepared source to the extraction service.
1. Starts the extraction. The service analyzes the source and writes the specifications. The duration of extraction depends on the size and complexity of the legacy source.
1. Downloads the complete specification collection to your machine.

<div class="warning" markdown="1">

Redaction removes the content of Lotus Notes documents, but a profile document can still hold a user name. Don't assume that the upload contains no personal data.

</div>

## Output of an extraction {#extraction-output}

The extraction produces a specification collection that has the following parts:

* 13 domain slices that run from `00-overview.md` to `12-unknowns.md`.
* `manifest.json`
* `requirements.json`, which lists every requirement with its identifier and the part of the source that it comes from.
* The Business Spec, which describes what the app must do and not how to build it.

The agent prints the absolute path of each file. Keep the path of the folder, because the generation command needs it.

If your MCP host has a preview or browser panel, the agent also opens the Business Spec PDF there. If the collection has no PDF, the agent opens the Markdown version of the Business Spec.

## Related resources {#related-resources}

For more information about legacy modernization, refer to the following pages:

* [Legacy modernization with OutSystems MCP](legacy-modernization-overview.md)
* [Converting a legacy app to an ODC app](modernizing-legacy-apps.md)
* [OutSystems skills](../outsystems-mcp/skills.md)

For the full instructions that the agent follows, refer to the following pages in the outsystems-mcp repository:

* [legacy-requirements-extraction skill](https://github.com/OutSystems/outsystems-mcp/blob/main/legacy-modernization/skills/legacy-requirements-extraction/SKILL.md)
* [extract-requirements command](https://github.com/OutSystems/outsystems-mcp/blob/main/legacy-modernization/commands/extract-requirements.md)

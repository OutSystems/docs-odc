---
summary: OutSystems Developer Cloud (ODC) limitations for Mentor Web, Mentor Studio, and OutSystems MCP, covering sessions, blueprint phases, editor restrictions, and work from an MCP host.
tags:
  - AI
  - Agentic
  - Mentor
  - Mentor Studio
  - Mentor Web
guid: 53247733-479b-4853-90a8-dd366ce0fba3
locale: en-us
app_type: reactive web apps
platform-version: odc
figma:
outsystems-tools:
  - portal
  - odc studio
  - mentor web
  - mentor studio
coverage-type:
  - remember
  - understand
audience:
  - Developer
  - Front-end developer
topic:
  - creating-apps
isautopublish: true
---

# Known limitations

Agentic development uses generative AI, so its output is non-deterministic and varies with task complexity. Some limitations come from how generative AI works; others come from how OutSystems has built AI assistance in ODC. Review results and refine as you go.

This page documents constraints for the three agentic development paths: Mentor Web for app generation, Mentor Studio for development in ODC Studio, and OutSystems MCP for work from an MCP host. Review these limitations alongside the capabilities for [Mentor Web](mentor-web/capabilities.md) and [Mentor Studio](mentor-studio/capabilities.md) when planning projects that use these paths. For the platform limits that apply to every path, refer to [Platform limits](../getting-started/system-requirements.md#platform-limits).

## App generation (Mentor Web) {#app-generation}

The following limitations apply when creating new apps through Mentor Web.

### Session and conversation {#session}

Mentor Web does not persist conversations and work in progress automatically.

* **Session persistence.** Closing or refreshing the browser loses the conversation and blueprint. Save or publish work before closing.
* **Conversation length.** Mentor Web limits conversations to approximately 10 prompts. For longer sessions, publish the app and continue development in ODC Studio.

### Blueprint phase {#blueprint-phase}

You can configure some options only before generating the app for the first time.

* **Validation rules.** You can configure validation rules only before the first blueprint generation.
* **Theme configuration.** You can set or change the theme during the blueprint phase, either through the theme picker or through prompts. After generation, theme changes require ODC Studio. The theme must have the layout block property set and include these placeholders: Header, Breadcrumbs, Title, Actions, and MainContent.

### Editor {#editor}

After generation, Mentor Web restricts some modification capabilities in the editor.

* **Attribute renaming.** You cannot rename attributes in the editor.
* **Data type changes.** You cannot change attribute data types in the editor.
* **UI modifications.** UI changes are limited to adding or removing screens when the data model changes.

To discover available changes at any point, ask Mentor Web "What can I change through this conversational agent?"

## Development in ODC Studio (Mentor Studio) {#studio-development}

The following limitations apply when modifying existing apps through Mentor Studio.

### Scope of operations {#scope-of-operations}

Mentor Studio modifies app elements but doesn't perform stage-level operations, such as deployments.

* **App elements only.** Mentor Studio generates and modifies logic, UI, and data within the app. ODC Studio operations such as one-click publish and changing preferences aren't supported through Mentor Studio.

### Context awareness {#context-awareness}

Mentor Studio has partial awareness of the ODC Studio state. For what Mentor reads from your selection and the open view, refer to [Use the current selection as context](mentor-studio/how-it-works.md#current-selection).

* **Conversation length.** Long iterations may reach the maximum conversation length. Start a new conversation if responses become inconsistent.
* **No chat persistence.** Closing the app clears the conversation history.

### Reliability {#reliability}

Mentor Studio can attempt any change within a web app, but success varies by task complexity. Focused, atomic tasks, such as adding a single entity or creating a server action, tend to produce more consistent results than complex, multi-step changes.

* **Success reporting.** Mentor Studio sometimes reports changes as successful even when not applied. Review affected elements in ODC Studio after each request to confirm changes.
* **Response latency.** Response times vary, even for straightforward tasks. Wait for Mentor Studio to finish before retrying the same request.
* **Apply errors.** "Failed to apply changes" errors occur in some cases and trigger repeated retries. If this happens, start a new conversation and rephrase the request.
* **Screen generation.** Screen generation and editing produces more errors than working with logic or data. Review screen changes carefully after each request.

## Development from an MCP host (OutSystems MCP) {#mcp-development}

The following limitations apply when the agent in your MCP host builds and changes apps through OutSystems MCP. Each item links to the page that describes the behavior.

* **Mobile apps.** Through OutSystems MCP, Mentor doesn't create, load, or edit mobile apps or mobile libraries. Build mobile apps in ODC Studio.
* **Session expiry.** A Mentor session closes after a period of inactivity and discards the edits you didn't publish. Publish before a long pause. For more information, refer to [Session expiry](outsystems-mcp/mentor-delegation.md#session-expiry).
* **Success reporting.** A Mentor turn can finish without applying the edit. Read the result of each turn, or inspect the app, before you continue. For more information, refer to [Task sequence for delegated edits](outsystems-mcp/mentor-delegation.md#why-this-matters-for-your-prompts).
* **Repeated publishes.** Publishing an app again while its previous publish is still running can leave the app unable to publish. Wait for each publish to finish. For more information, refer to [Publish a revision](outsystems-mcp/evolve-app.md#publish-a-revision).
* **External library references.** Mentor can fail to add an external library reference to an app. Add the dependency in ODC Studio, then continue from your MCP host. For more information, refer to [Extend an app with custom C# code](outsystems-mcp/extend-with-csharp.md).

For the limits of your tenant and of Mentor that also apply to work from an MCP host, refer to [Limits](outsystems-mcp/outsystems-mcp-overview.md#limits).

## Related resources {#related-resources}

For a broader view of what agentic development supports, the following resources describe capabilities and workflows for each tool.

* For what Mentor Web generates, including supported UI patterns and dashboard types, refer to [Capabilities and patterns for Mentor Web](mentor-web/capabilities.md).
* For what Mentor Studio generates and modifies within existing apps, refer to [Capabilities and patterns for Mentor Studio](mentor-studio/capabilities.md).
* For Mentor Studio error codes and recommended actions, refer to [Mentor Studio errors](../../error/aisa/mentor-studio-errors.md).
* For Mentor Web error codes and recommended actions, refer to [Mentor Web errors](../../error/aica/mentor-web-errors.md).
* For an overview of the three paths and guidance on when to use each, refer to [Agentic development](intro.md).

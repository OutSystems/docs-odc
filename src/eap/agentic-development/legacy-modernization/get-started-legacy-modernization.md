---
summary: Install the legacy modernization plugin, meet the prerequisites, check the supported sources, and run the first commands to modernize a legacy app into an ODC app.
tags:
  - AI
  - Agentic
  - Mentor
  - Plugins
  - Refactoring
  - Testing
guid: c6e485e1-6c17-4729-9197-e3009518aa50
locale: en-us
app_type: reactive web apps
platform-version: odc
figma:
outsystems-tools:
  - claude code
coverage-type:
  - understand
  - apply
  - unblock
content-type:
  - procedure
audience:
  - Architect
  - Developer
  - Platform administrator
  - Tech lead
topic:
  - prepare-legacy-modernization-run
  - assess-legacy-modernization-fit
  - choose-legacy-modernization-route
isautopublish: true
---

# Get started with legacy modernization

<div class="info" markdown="1">

The legacy modernization plugin has limited availability. Check that your tenant and legacy source are supported before you install.

</div>

To rebuild a legacy app as an ODC app, install the legacy modernization plugin in your agent, connect the agent to your ODC tenant, and run the plugin commands.

For the end-to-end process, including the stages where your team validates the requirements and chooses the design, refer to [Converting a legacy app to an ODC app](modernizing-legacy-apps.md).

## Prerequisites {#prerequisites}

Before you install the plugin, make sure you have the following:

* An ODC tenant with Mentor available to the AI agent.
* Legacy extraction enabled on that tenant. If extraction isn't enabled, contact your OutSystems contact to enable it.
* An agent that loads the plugin, such as Claude Code, Codex, Kiro, or Cursor. Claude Code and Cursor also provide the plugin commands and agent roles.
* OutSystems MCP attached to the agent and signed in. For more information about installing and configuring OutSystems MCP, refer to [Get started with OutSystems MCP](../outsystems-mcp/get-started.md).
* A browser that the agent can control. Use the browser pane of your agent. If the agent has none, add Playwright.
* A frontier-tier AI model for generation. Smaller models finish a run, but they use more Mentor turns and leave more cleanup.
* Optional: A Figma file with the design of the app and the Figma MCP attached. Without the Figma file, the agent proposes designs as HTML and CSS mockups.
* Node.js 18 or later for Playwright MCP and 20.12 or later to run the delivered test suite
  
<div class="warning" markdown="1">

Disable any other OutSystems app-generation plugin before you install the legacy modernization plugin. Two plugins that build OutSystems apps compete for the same commands and skills, and the agent mixes rules from both.

</div>

## Install the plugin {#install-plugin}

The legacy modernization plugin is part of the `outsystems-mcp` marketplace and runs on top of the `outsystems` plugin, which attaches OutSystems MCP. Install the `outsystems` plugin first. The steps depend on your agent.

### Install the plugin in Claude Code {#install-claude-code}

To install the plugin in Claude Code, do the following:

1. Add the plugin marketplace:

    ```
    claude plugin marketplace add OutSystems/outsystems-mcp
    ```

1. Install the `outsystems` plugin, which attaches OutSystems MCP. Skip this step if you already installed it as described in the prerequisites:

    ```
    claude plugin install outsystems@outsystems --config tenant_hostname=TENANT_HOSTNAME
    ```

    Replace `TENANT_HOSTNAME` with the hostname of your ODC tenant, for example `mycompany.outsystems.dev`.

1. Install the legacy modernization plugin:

    ```
    claude plugin install legacy-modernization@outsystems
    ```

1. Restart Claude Code, and complete the sign-in when the browser opens.
1. Confirm that the OutSystems server shows `Connected`:

    ```
    claude mcp list
    ```

1. Start a new session. A session that started before you signed in keeps its failed connection, and `/clear` doesn't reset it.

Every command except `/legacy-modernization:how-it-works` checks that your tenant has access and is enabled for extraction before it runs.

To load the plugin from a local clone instead, run `claude --plugin-dir PLUGIN_PATH`. Replace `PLUGIN_PATH` with the path to the `legacy-modernization` folder in your clone of the [outsystems-mcp repository](https://github.com/OutSystems/outsystems-mcp/tree/main/legacy-modernization).

### Install the skills in other agents {#install-other-hosts}

Other agents load the same skills but have no plugin commands, except Cursor. The `legacy-modernization` folder follows the agent-plugins.org 1.0.0 layout for skills. Hosts that load skills from a folder, such as Codex and Kiro, get the skills but not the commands or the agent roles. Use the following table to install the skills.

| Agent | Installation |
| --- | --- |
| Cursor (team) | In your Team Marketplace, a team admin imports `OutSystems/outsystems-mcp` and enables the `legacy-modernization` plugin next to `outsystems`. |
| Codex | Clone the `outsystems-mcp` repository, and link every folder in `legacy-modernization/skills` into `~/.agents/skills`. |
| Kiro | Clone the `outsystems-mcp` repository, and copy every folder in `legacy-modernization/skills` into `~/.kiro/skills`. |

For Codex and Kiro, copy the skills of the `outsystems` plugin into the same skills folder in the same way, so that the agent has both sets of skills.

For the exact commands for each agent, refer to the [legacy-modernization README](https://github.com/OutSystems/outsystems-mcp/blob/main/legacy-modernization/README.md#install) in the `outsystems-mcp` repository. For information about attaching OutSystems MCP to these agents, refer to [Connect MCP hosts to OutSystems MCP](../outsystems-mcp/connect-mcp-hosts.md).

### Verify the connection {#verify-connection}

To confirm that the agent reaches the tenant you intend to build on, ask the following:

```
list 10 of my outsystems apps
```

The agent returns apps from your tenant. If the agent says it has no OutSystems tools, sign in to OutSystems MCP and start a new session.

## Test the plugin {#test-plugin}

To confirm that the plugin loads and its commands work, run the `/legacy-modernization:how-it-works` command. The command doesn't change your tenant or build an app.

To test the plugin, do the following:

1. Start a new session in your agent.
1. Run the following command:

    ```
    /legacy-modernization:how-it-works
    ```

1. Confirm that the agent returns the overview page of legacy modernization.

If the agent doesn't recognize the command, confirm that the plugin is installed, and start a new session.

## Plugin commands {#plugin-commands}

Each command runs one workflow with the skills of the plugin. In Claude Code and Cursor, run a command with the plugin namespace, for example `/legacy-modernization:extract-requirements`.

| Command | Use it to |
| --- | --- |
| `/legacy-modernization:how-it-works` | Build an overview page of the legacy modernization process, or answer a question about it. |
| `/legacy-modernization:extract-requirements` | Read the legacy source, and publish the requirements collection and the Business Specification. Every item cites its source lines. |
| `/legacy-modernization:generate-design-options` | Draw about three design options for the screens of the new app, pause for your choice, and check the chosen option. This command doesn't build or publish. |
| `/legacy-modernization:workflow-legacy-app` | Run a full migration: design options and your choice, the build on your tenant, the requirements and design checks with their fix rounds, then the Implementation Report and the test toolkit. |

## Update the plugin {#update-plugin}

To update the plugin, use the method that matches how you installed it.

* **Marketplace installation in Claude Code:** Refresh the marketplace catalog and update the plugin with the commands in the numbered steps.
* **Skills linked from a clone of the `outsystems-mcp` repository:** Applies to Codex and to the `skills` folder of a manual Cursor installation. Run `git pull` in the clone. The links pick up the update.
* **Skills copied from a clone of the `outsystems-mcp` repository:** Applies to Kiro and to the `commands` folder of a manual Cursor installation. Run `git pull` in the clone, and then copy the folders again. A copy is a snapshot and doesn't update on its own.

To update the plugin in Claude Code, do the following:

1. Refresh the marketplace catalog:

    ```
    claude plugin marketplace update outsystems
    ```

1. Update the plugin:

    ```
    claude plugin update legacy-modernization@outsystems
    ```

1. Start a new session. A running session keeps the version that it started with.

## Next steps {#next-steps}

To continue, refer to [Converting a legacy app to an ODC app](modernizing-legacy-apps.md) for the stages, the decisions that your team makes, and the review before go-live.

## Related resources {#related-resources}

For more information about the concepts and tools that the plugin builds on, refer to the following pages:

* [Legacy modernization with OutSystems MCP](legacy-modernization-overview.md)
* [Get started with OutSystems MCP](../outsystems-mcp/get-started.md)
* [Mentor delegation](../outsystems-mcp/mentor-delegation.md)

For the plugin source and the full installation recipes, refer to the [legacy-modernization folder](https://github.com/OutSystems/outsystems-mcp/tree/main/legacy-modernization) in the `outsystems-mcp` repository.

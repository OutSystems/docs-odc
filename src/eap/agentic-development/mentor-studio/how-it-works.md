---
summary: In ODC Studio, Mentor Studio generates and modifies web app, library, and agentic app elements from natural language prompts.
tags:
  - AI
  - Agentic
  - Mentor
  - Mentor Studio
  - Workflows
guid: 27f4f846-5c2d-44fd-b9a2-99f5d2770cb2
locale: en-us
app_type: reactive web apps
platform-version: odc
figma: https://www.figma.com/design/6G4tyYswfWPn5uJPDlBpvp/Building-apps?node-id=9351-9
topic:
  - creating-apps
  - outsystems-overview
outsystems-tools:
  - odc studio
  - mentor studio
coverage-type:
  - understand
  - apply
audience:
  - Developer
isautopublish: true
---

# AI development in Mentor Studio

Mentor Studio brings conversational AI into ODC Studio. It works across the assets you build there: web apps, libraries, and agentic apps. You describe requirements in natural language, and Mentor Studio generates or modifies the elements each asset supports. The elements available depend on the asset type. For what Mentor Studio edits in each, refer to [Element coverage](capabilities.md#element-coverage).

Mentor analyzes the app model and generates changes that integrate with the existing elements. Mentor also draws on organization context, so it references and reuses the shareable elements that other assets expose. Mentor creates and modifies elements through conversation. Mentor works within your user permissions and applies OutSystems patterns when generating changes.

The asset you edit with Mentor is a consumer like any other asset. Mentor finds an element only when the producer's sharing rules let the open asset use it, and it needs no extra configuration. For more information, refer to [Control element reuse with sharing rules](../../manage-platform-app-lifecycle/sharing-rules/sharing-rules.md).

When you describe a goal, Mentor analyzes the current app model, plans the required changes, and generates modifications that build on existing elements. Mentor processes multi-step tasks and coordinates changes across different parts of the app. Mentor Studio works on the OutSystems app model rather than raw code, apart from elements that contain code, such as CSS or JavaScript. Mentor Studio reads the Enterprise Context Graph for a high-fidelity view of your apps, data, and dependencies. For this architecture, refer to [Architecture](../architecture.md).

<div class="info" markdown="1">

In a multi-portfolio organization, an asset you edit with Mentor can use elements from assets in its own portfolio and from libraries in any portfolio, when sharing rules allow it. For more information about roles, portfolio-scoped permissions, and development with multiple portfolios, refer to [User management with multiple portfolios](../../manage-platform-app-lifecycle/portfolios/portfolios-user-management.md) and [Development with multiple portfolios](../../manage-platform-app-lifecycle/portfolios/portfolios-develop.md).

</div>

Use Mentor Studio to add features, fix issues, or refine logic in apps you're developing. To create a new app from requirements, refer to [AI app generation in Mentor Web](../mentor-web/how-it-works.md). To make changes from an AI tool such as Claude Code or Cursor instead, refer to [OutSystems MCP](../outsystems-mcp/outsystems-mcp-overview.md).

![ODC Studio with the Mentor panel creating a ValidateCreditCardNumber client action from a natural language prompt, showing the generated validation flow and the new action in the elements tree.](images/mentor-sample-prompt-resulting-code-odcs.png "Mentor generating a ValidateCreditCardNumber action from a natural language prompt")

The image shows a Mentor interaction in ODC Studio. (A) **Mentor panel**. The prompt describes a credit card validation requirement, specifying the expected format, character limits, and Luhn algorithm check. (B) **Generated action flow**. Mentor creates the ValidateCreditCardNumber action with the complete logic, including input validation, format checks, and the checksum calculation, (C) **Element tree**. Mentor adds the elements to the app structure, including the new action and its input/output parameters.

## Interacting with Mentor Studio {#interacting-mentor-studio}

Mentor is available in ODC Studio through the Mentor panel. Select the Mentor icon in the toolbar to open the panel. The panel remains open while you work and lets you describe requirements, review changes, and send follow-up prompts. Continue working on the app or switch to another app while Mentor processes a request. Use Mentor across multiple tabs at the same time, with each app maintaining its own conversation.

The Mentor panel includes several interaction options:

* **Dock or undock.** Toggle the panel between docked in ODC Studio and a separate window. Use the dock icon in the panel header.
* **Thumbs up or thumbs down.** Rate each response to help improve Mentor. Select thumbs up for helpful responses or thumbs down when the outcome doesn't meet expectations.
* **View changes.** Open the **Review changes** dialog to compare your app before and after Mentor Studio applies changes. Refer to [Review changes](#review-changes).
* **Feedback icon.** Share detailed feedback about your experience. Describe the action, expected result, and actual outcome. This feedback helps the development team understand your usage patterns and prioritize improvements.

![ODC Studio workspace with the Mentor Studio chat panel open on the left and an app screen editor on the right, illustrating side-by-side development and conversation.](images/mentor-studio-ui-odcs.png "Mentor Studio panel in ODC Studio")

### Use the current selection as context {#current-selection}

Mentor reads what you select and what you have open in ODC Studio, so you can refer to your work directly. Select an element or open a view, then prompt Mentor with a direct reference to it.

Mentor reads two kinds of context from ODC Studio:

* **The selected element.** The element you select in the current view, such as a button on a screen or an If element in a logic flow.
* **The open view.** The screen, action, or flow you have open, even when your focus is on an element inside it.

To scope a request to your work, select the element first, then prompt Mentor with a direct reference. For example, open a logic flow and ask "Explain this logic," or select an element that shows an error and ask "Fix this error."

You don't have to rely on the selection. To act on a different element, name it in your prompt, and Mentor uses the element you name.

### Attach a file as context {#attach-file}

Mentor Web already supports [uploading a requirement document](../mentor-web/requirements-doc.md) to generate a whole app. Attach a file to a Mentor Studio prompt for the same document-grounded approach, scoped to the app you have open. Mentor processes both the text and the images in the file and uses them, together with your selection and open view, to generate screens with data bindings, entities and attributes that reuse your existing data model, and the actions that connect them.

Attach a file in one of the following formats:

* **Documents:** `.pdf`, `.docx`, `.rtf`, `.txt`, `.md`
* **Data and configuration:** `.json`, `.csv`, `.tsv`, `.xml`, `.yaml`, `.yml`
* **Logs:** `.log`
* **Source code and scripts:** `.py`, `.sql`, `.java`, `.js`, `.jsx`, `.sh`, `.bash`
* **Web files:** `.htm`, `.html`, `.css`
* **Images:** `.png`, `.jpg`, `.jpeg`

Attach up to 3 files in the same prompt. Mentor rejects images larger than 3.75 MB and other files larger than 4.5 MB.

Attach a file for tasks such as the following:

* Extend an existing app from a written feature specification.
* Build a data model from an ERD or table definition.
* Generate a screen from a Figma export or mockup, with a matching layout, containers, and widgets.
* Debug an issue from a pasted error log.
* Build an integration from an API response sample or an OpenAPI, YAML, or XML definition.
* Build a data model from a SQL schema.
* Recreate legacy logic from a Java, Python, or JavaScript source file as a server action.
* Generate or restyle a screen from HTML or CSS.

Attach the file from the Mentor panel, then describe what you want Mentor to do with it, for example "Using the attached OrderRequirements.docx, create the OrderIntake screen and the data model it describes."

Review the generated proposal against the source document before you accept it. Check that Mentor bound fields to the correct data, reused existing entities and attributes instead of creating duplicates, and matched the screen layout you described. For how to review a proposal, refer to [Review and accept the plan](#accept-plan).

<div class="warning" markdown="1">

Mentor doesn't always reuse an existing entity or attribute when the name in your document doesn't closely match, or when Mentor doesn't have enough context to be confident. Check your tenant's existing data model first, and name the element you want Mentor to reuse directly in your prompt.

</div>

Mentor also can't reuse an element referenced in your document when the open asset can't use it, for example because the element isn't shareable or the sharing rules of its producer don't let the asset use it. For more information, refer to [Reuse shareable elements](capabilities.md#reuse-shareable-elements).

The attached file content becomes part of the prompt, so it's subject to the same data-handling guidance as the rest of your prompt. For how ODC logs prompts, including attached file content, refer to [Prompt logging](../security-safeguards.md#prompt-logging).

## The workflow {#workflow}

Mentor Studio follows an iterative workflow. Describe a goal in natural language, review the changes Mentor generates, and refine through additional prompts until the result meets requirements.

The workflow has four steps:

1. **Describe the goal.** State your requirement in plain language, such as "add a comments feature to the Ticket entity" in a web app or "add a reusable date-formatting action" in a library.
1. **Review the plan.** For complex requests, Mentor Studio proposes the changes it intends to make and waits for your decision before applying anything. For how to read a proposal and proceed, review the changes first, or discard it, refer to [Review and accept the plan](#accept-plan).
1. **Verify the changes.** After Mentor Studio applies the changes, review what changed and confirm the outcome. Refer to [Review changes](#review-changes).
1. **Iterate.** Refine the result through follow-up prompts, or start a new conversation for a different requirement.

This iterative approach supports both small adjustments and multi-step development tasks.

<div class="warning" markdown="1">

Don't include personally identifiable information (PII) in prompts. Use placeholder or fictional data instead of real names, email addresses, phone numbers, or other sensitive data.

</div>

For how agentic development handles your data, including encryption, data residency, and the policy against training third-party models on your prompts, refer to [Data privacy and isolation](../security-safeguards.md#data-privacy-and-isolation).

## Review and accept the plan {#accept-plan}

For complex requests, Mentor Studio proposes the changes it plans to make and waits for you to decide before applying anything. Mentor Studio generates the proposed changes as a candidate revision alongside your current app. Nothing changes in your app until you merge that revision, either in full or element by element. This step lets you review the intended work and its impact across the app before it modifies your app.

![Mentor Studio window displaying a proposed plan that lists steps to modify an employee app, with options to proceed, review the changes first, or discard the planned changes.](images/mentor-ai-review-changes-odcs.png "Review plan in Mentor Studio")

### When Mentor Studio proposes changes {#proposed-changes}

For complex requests, Mentor Studio proposes changes and waits for your review before applying them.

A high-level request that spans multiple elements, dependencies, or workflows produces a plan. Mentor Studio applies a simpler request that affects a single element directly.

### What the plan includes {#plan-includes}

The plan summarizes the work Mentor Studio intends to do before applying it.

* The steps Mentor Studio plans to take.
* Interactions with other parts of the app, including elements the change depends on or affects.
* UI adjustments and the implications for existing workflows.

Mentor Studio collapses long lists. Expand the list to review every step before you decide.

### Act on the plan {#act-on-plan}

After you review the plan, choose one of the following options:

* **Proceed** to merge every proposed change into your app.
* **Review changes first** to inspect the candidate revision element by element and choose what to merge, before anything changes in your app. This opens the same dialog described in [Review changes](#review-changes).
* **Discard** to drop the candidate revision and leave your app unchanged.

You can also refine your request through a follow-up prompt as an alternative, and Mentor Studio revises the proposal.

## Review changes {#review-changes}

Review what Mentor Studio changed, either from **Review changes first** during plan confirmation, before anything merges into your app, or after Mentor Studio applies changes. To review after applying, select **View changes** in the Mentor panel, or ask Mentor Studio what changed, for example "Show me what changed in the CreateOrder action." Both open the same **Review changes** dialog.

![Review changes dialog showing your revision and Mentor's revision side by side, with a checkbox for each element and Merge and Discard actions.](images/mentor-ai-select-changes-odcs.png "Review changes dialog in Mentor Studio")

The dialog shows **Your revision** on the left and **Mentor's revision** on the right. It highlights the elements Mentor added or modified and shows the details of each element you select. Select the checkbox next to an element to choose whether the result keeps your version or Mentor's version, then select **Merge** to apply your selection to your app, or **Discard** to drop the candidate revision entirely.

![Compact diff summary panel listing four AI changes made by Mentor Studio, including changed and added elements, with a button to view detailed changes.](images/mentor-ai-changes-verify-odcs.png "AI diff summary of Mentor Studio changes")

The Mentor panel shows this compact summary after Mentor Studio applies a change. Select **View changes** to open the dialog.

## Conversation history {#conversation-history}

Mentor Studio saves your past conversations for the app you have open. You search them, open one, and continue the work in a new prompt. Your conversations stay private to you. For more information, refer to [Find and resume past conversations in Mentor Studio](conversation-history.md).

## Capabilities {#capabilities}

Mentor edits the elements the open asset supports and analyzes existing code to explain logic, suggest implementation approaches, and identify areas for improvement. For the full list of supported tasks and asset coverage, refer to [Capabilities and patterns for Mentor Studio](capabilities.md).

<div class="info" markdown="1">

Mentor Studio edits web apps, libraries, and agentic apps. Build mobile apps manually in ODC Studio.

</div>

Apps edited with Mentor Studio are standard OutSystems apps. They follow the same compilation, deployment, and governance as apps built manually in ODC Studio.

For real-time suggestions while building logic flows manually, [AI logic suggestions](../../building-apps/logic/ai-logic-suggestions.md) complements Mentor Studio by predicting and suggesting next steps as you develop.

## Constraints {#constraints}

Mentor Studio edits web apps, libraries, and agentic apps through conversation. The elements available in each conversation depend on the asset type. For constraints and current limitations, refer to [Known limitations](../ai-limitations.md).

## Best practices {#best-practices}

Follow these guidelines to improve outcomes:

* **Be specific.** Provide detailed requirements instead of generic instructions so Mentor doesn't have to make assumptions.
* **Break down complex requests.** Send one requirement per prompt, review the result, then build on it. Smaller prompts produce more predictable outcomes and make it easier to spot what went wrong. For decomposition strategies and examples, refer to [Effective prompts for Mentor](../effective-prompts.md#decomposition).

## Related resources {#related-resources}

Mentor Studio is one of two AI development tools in ODC. The following resources cover prompt techniques, detailed capabilities, and how Mentor Studio connects to the broader agentic development workflow.

* For prompt patterns and examples specific to modifying apps in Mentor Studio, refer to [Prompts for Mentor Studio](prompts.md).
* For the full list of elements that Mentor Studio generates and modifies, refer to [Capabilities and patterns for Mentor Studio](capabilities.md).
* For prompting strategies that apply across all Mentor tools, refer to [Effective prompts for Mentor](../effective-prompts.md).
* For creating or iterating on apps in the browser editor, refer to [How AI app generation works](../mentor-web/how-it-works.md).
* For background on agentic development concepts, refer to [Thinking with AI](../thinking-with-ai.md).
* For how agentic development fits testing, deployment, and governance, refer to [Agentic development in the SDLC](../sdlc.md).
* For the architecture behind Mentor Studio, including the OutSystems app model and the Enterprise Context Graph, refer to [Architecture](../architecture.md).
* For how agentic development secures and handles your data, refer to [Security and safeguards](../security-safeguards.md).
* For error codes that Mentor Studio can return, refer to [Mentor Studio errors](../../../error/aisa/mentor-studio-errors.md).
* [Agentic development](https://www.outsystems.com/tk/redirect?g=eb9a16f2-f6b9-4903-9be8-122a0188f113) online course: a video walkthrough of the Mentor Studio workflow.

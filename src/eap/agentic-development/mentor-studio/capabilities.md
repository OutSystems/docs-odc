---
summary: Mentor Studio in OutSystems Developer Cloud (ODC) generates server actions, screens, entities, aggregates, and analyzes existing app code.
tags:
  - AI
  - Aggregates
  - Entities
  - Mentor
  - Mentor Studio
  - Screens
  - Technical Debt
guid: 5abbc7b0-dedb-49ec-9af5-41e3220bb071
locale: en-us
app_type: reactive web apps
platform-version: odc
figma: https://www.figma.com/design/6G4tyYswfWPn5uJPDlBpvp/Building-apps?node-id=9424-6
outsystems-tools:
  - odc studio
  - mentor studio
coverage-type:
  - remember
  - understand
audience:
  - Developer
topic:
  - creating-apps
isautopublish: true
---

# Capabilities and patterns for Mentor Studio

Mentor Studio modifies existing apps through conversation. You describe goals in natural language, and Mentor generates or modifies elements within the open asset. Mentor generates changes that build on existing elements and apply OutSystems patterns. You review the result before continuing.

This page describes what Mentor Studio edits and the types of tasks it supports. For capabilities available when creating new apps, refer to [Capabilities and patterns for Mentor Web](../mentor-web/capabilities.md).

## Element coverage {#element-coverage}

Mentor Studio edits the elements the open asset supports. Each asset type has its own architecture, which determines what's available in a Mentor conversation. Refer to the asset documentation for the complete element list:

* [Apps](../../app-architecture/intro.md) covers web apps.
* [Libraries](../../building-apps/libraries/libraries.md) covers general-purpose and mobile libraries.
* [Agentic apps in ODC](../../building-apps/build-ai-powered-apps/agentic-apps.md) covers agentic apps. Mentor Studio edits agents in Agent Workbench, the ODC capability for building and managing agents.

Mentor generates changes that follow OutSystems conventions and build on the existing app model. Build mobile apps manually in ODC Studio.

## Code analysis {#code-analysis}

Mentor Studio analyzes existing code and provides insights beyond generating new elements. Code analysis helps you understand unfamiliar logic, identify areas for improvement, and plan implementation approaches.

* **Explain existing code**. Describe what a specific action, aggregate, or screen does in plain language.
* **Suggest implementation approaches**. Recommend how to implement a requirement based on the existing app structure.
* **Identify technical debt**. Highlight areas that benefit from refactoring, such as duplicated logic or overly complex actions.
* **Review for bugs**. Check actions for inconsistencies, missing error handling, or unexpected behavior.

## Use cases {#use-cases}

Mentor Studio supports a range of development tasks. The following table describes common use cases with example prompts.

| Use case | Description | Example prompt |
| -------- | ----------- | -------------- |
| Add features | Create entities, screens, or logic for a requirement | "Create a Comment entity linked to the Ticket entity with a list screen." |
| Add documentation | Generate descriptions for elements and add comments to explain code | "Add descriptions to all server actions in the OrderManagement app." |
| Explain code | Understand unfamiliar logic or get an overview of app structure | "Explain what the GetActiveOrders aggregate does." |
| Compare changes | Compare the current state against the prior state | "Show me what changed in the CreateOrder action." |
| Fix errors and warnings | Resolve TrueChange errors and warnings | "Fix the errors in the CreateOrder action." |
| Find and fix bugs | Identify inconsistencies or unexpected behavior | "Check the ProcessPayment action for potential bugs." |
| Modernize legacy code | Redesign UI patterns or refactor outdated logic | "Update the CustomerList screen to use the card layout." |
| Manage technical debt | Identify areas that need improvement | "What technical debt exists in the OrderManagement app?" |
| Break down complex tasks | Decompose large requirements into smaller steps | "Break down adding user authentication into tasks." |
| Reuse existing assets | Reference shareable elements that other assets expose and that the sharing rules of their producers let your asset use | "Use the shareable Customer entity from the CRM app to build a contacts screen." |
| Build a data model from a document | Attach an ERD, table definition, or requirement spec, including descriptions and entity relationship diagrams, to generate entities and attributes that reuse your existing data model | "Use the attached DataModel.pdf and create the Order and OrderItem entities it describes, reusing the existing Customer entity." |
| Generate a screen from a design | Attach a Figma export or mockup to generate a screen with a matching layout, containers, and widgets | "Use the attached OrderDashboard.png and create the OrderDashboard screen it shows." |
| Debug from a pasted log | Attach an error log to identify the cause of a failure | "Use the attached error-log.txt and explain why the CreateOrder action is failing." |
| Create an integration from a document | Attach an API response sample to generate the structures and logic that consume it | "Use the attached ApiResponseSample.json and create a structure that matches the response it describes, then create a server action that calls the endpoint and maps the response to the new structure." |
| Build a data model from a SQL schema | Attach a `.sql` file with table definitions to generate entities, attributes, and relationships that reuse your existing data model | "Use the attached schema.sql and create the entities it defines, reusing the existing Customer entity." |
| Recreate legacy logic | Attach a Java, Python, or JavaScript source file to recreate its business rules as a server action | "Use the attached CalculateDiscount.java and create a server action that implements the same rules." |
| Generate or restyle a screen from web files | Attach an HTML or CSS file to generate a screen with a matching structure or to apply its styles | "Use the attached OrderForm.html and create the OrderForm screen it describes." |

## Reuse shareable elements {#reuse-shareable-elements}

Mentor Studio reuses the shareable elements that other assets expose, so you build on existing assets. Reusable shareable elements include entities, actions, and the actions that call agents from agentic apps, such as a `CallAgent01_Intake` action exposed by a loan origination app.

The reliable path is to add the element yourself, then reference it:

1. In ODC Studio, add the shareable element to your app through the **Add shared elements** window. For the steps, refer to [Use shared elements](../../building-apps/libraries/use-public-elements.md).
1. Reference the element by name in your prompt and ask Mentor to use it, for example "Call the `CallAgent01_Intake` action from a new intake screen."

Mentor can also add a shareable element for you as a convenience. When you reference an element that Mentor locates, Mentor surfaces the matching shareable elements, asks you to confirm, and adds the one you select. Confirm the producer when several elements share a name, so Mentor consumes the correct one.

Mentor and the **Add shared elements** window find an element only when the producer set its **Shareable** property to **Yes**, published it to the Development stage, and the producer's sharing rules let your asset use it. The asset you edit with Mentor is a consumer like any other asset, and Mentor needs no extra configuration. For more information, refer to [Control element reuse with sharing rules](../../manage-platform-app-lifecycle/sharing-rules/sharing-rules.md).

## Scope {#scope}

Mentor Studio edits web apps, libraries, and agentic apps. It handles tasks ranging from creating a single server action to coordinating changes across multiple elements in a single conversation. The available elements depend on the asset type.

For constraints that apply to Mentor Studio, refer to [Known limitations](../ai-limitations.md). For a breakdown of what Mentor supports and what requires manual development, refer to [Scope and limits](../coding-agents.md#scope-and-limits).

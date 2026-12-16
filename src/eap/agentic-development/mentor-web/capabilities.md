---
summary: Mentor Web in OutSystems Developer Cloud (ODC) generates data models, authorization rules, dashboards, and screens, then refines apps through natural language.
tags:
  - AI
  - Authorization
  - Data Model
  - Entities
  - Mentor
  - Mentor Web
  - Screens
guid: bd40bfc1-f77a-4604-80de-17f457d45603
locale: en-us
app_type: reactive web apps
platform-version: odc
figma: https://www.figma.com/design/6G4tyYswfWPn5uJPDlBpvp/Building-apps?node-id=9409-6
outsystems-tools:
  - portal
  - mentor web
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

# Capabilities and patterns for Mentor Web

Mentor Web creates and refines web apps through two phases: generation and refinement. During generation, Mentor builds an initial app from [prompts](prompts.md) or requirement documents. During refinement, you improve the app through additional prompts in the editor.

This page describes the components and patterns available in each phase for Mentor Web. The capabilities apply to web apps in OutSystems Developer Cloud (ODC). For capabilities available when modifying existing apps in the full development environment, refer to [Capabilities and patterns for Mentor Studio](../mentor-studio/capabilities.md).

## Generation capabilities

During generation, Mentor Web converts natural language prompts or requirement documents into functional apps. Mentor Web analyzes input to identify entities, relationships, user roles, and UI requirements. It then applies design patterns and generates screens, data models, and authorization rules. You review and adjust these in the blueprint before generation.

![Blueprint showing the generated data model with entities and attributes, screens, roles and permissions, and stateflows.](images/ai-capabilities-elements-pl.png "Generated App Blueprint")

### Data and entities

Mentor builds the data model by detecting entities, attributes, and relationships from input. You review and modify the proposed structure before generation, and Mentor handles validation rules automatically.

* **Data integration**. Reference entities from existing Data Fabric connections and shareable entities with read/write access. Mentor can reference the shareable entities that the sharing rules of their producers let the generated app use, so you can ask about them or reference them by name in prompts. Set up Data Fabric connections in ODC before using Mentor. For more information about sharing rules, refer to [Control element reuse with sharing rules](../../manage-platform-app-lifecycle/sharing-rules/sharing-rules.md).
* **Data manipulation**. Add, change, or remove entities and attributes before generation.
* **Static entity detection**. Recognize status and category fields as static entities with predefined records, displayed as tags in the UI.
* **Data management**. Download existing data or upload new data to replace sample data.
* **Data source swapping**. Switch entities between local and referenced (from other apps or external connections) directly in the blueprint, so you can iterate on whether to build custom data or reuse existing sources. Entities from other apps are available only when the sharing rules of their producers let the generated app use them.
* **Field-level validation**. Generate client-side validation rules including mandatory fields, date constraints, value ranges, and format validation for email and phone numbers.

<div class="info" markdown="1">

Mentor Web uses sample data in generated apps only when you access Mentor Web via the built-in OutSystems domain. Mentor Web can't populate sample data when you access it via a custom domain.

</div>

### Security

Mentor suggests roles based on app context and applies authorization rules at the entity level. You adjust role definitions and permissions before generation.

* **Predefined roles**. Receive role suggestions based on app context, then modify as needed.
* **Authorization rules**. Control entity-level read and edit access by role, including ownership-based permissions for records associated with the logged-in user, team, or department.
* **Login screen**. The generated app uses the pre-built ODC login screen for end-user sign-in. The login screen automatically lists any external identity providers (IdPs) assigned to the stage, so you usually don't need to change the app's login logic to use them. For details on configuring external IdPs and the supported login behavior, refer to [Configuring authentication with external identity providers](../../manage-platform-app-lifecycle/external-idps/intro.md).

### Screen generation

Mentor selects screen patterns based on entity structure and relationships, and converts a pattern automatically when an entity exceeds its limits.

* **Screen pattern selection**. Match patterns to entity structure and relationships. For the pattern options and their attribute limits, refer to [Select a pattern](prompts.md#select-a-pattern).
* **Context-aware layouts**. Generate layouts based on data context, such as list with map view for entities containing addresses or card layout for personal attributes.
* **Theme application**. Apply themes when specified in the prompt or requirement document. Mentor is aware of the themes available in your ODC tenant, so you can ask which themes you can pick from or reference one by name, for example, "Use the CorporateBrand theme". You can set or change the theme at any point during the blueprint phase, either through prompts or through the theme picker in the blueprint. After generation, theme changes require ODC Studio. If no theme is specified, Mentor applies the default OutSystems UI. For the picker workflow, refer to [Select a theme](blueprint.md#select-a-theme). For prompt examples, refer to [Theme prompts](prompts.md#theme-prompts).
* **UI styling**. Apply a curated default color palette when no theme is specified, selecting from a set of primary colors with adaptive backgrounds for a consistent look. Suggest styling elements such as primary color and icon based on app context.
* **Dark theme generation**. Generate a dark theme when the requirement document or prompt requests it, or when the requested primary color pairs better with a dark background. Mentor Web evaluates color luminance to select the theme that meets WCAG contrast standards.
* **AI-suggested icons**. Apply Font Awesome icons for menu items and the app logo.

### Dashboards

Mentor generates dashboards with configurable layouts and data visualizations. Dashboard lists display a maximum of five records without filters, pagination, or navigation to edit screens.

* **Column layouts**. Configure 2 to 6 equal columns or asymmetric ratios (2:1 or 3:1).
* **Counters and charts**. Use aggregation functions (Count, Sum, Average, Minimum, Maximum) with date and status filters.
* **Chart types**. Choose from Bar, Column, Line, Pie, Donut, and Area charts.

## Refinement capabilities

After generation, Mentor provides tools and AI-powered suggestions to refine and evolve the app in the editor. You describe changes in natural language, and Mentor updates the app accordingly. The following table summarizes what you can modify during refinement.

| Area | What you can do |
| --- | --- |
| **Entities** | Add, replace, or delete local entities. Add or delete external entity references from Data Fabric. Convert external entities to local. Add static entities for enumerations. |
| **Attributes** | Add, replace, delete, or change attribute data types. Screens and bindings update automatically. |
| **Screens** | Add, rename, or delete screens. Add or remove attributes from screens. Change screen permissions. Adding a screen creates the corresponding menu item. |
| **Screen patterns** | Add map view to lists. Add master-detail or popup layouts. Entities with more than five attributes cannot use popup pattern. |
| **Roles and authorization** | Add or delete user roles. Configure entity-level authorization rules (View, Edit, No Access) by role. Adjust logged-in user permissions. |
| **Static entity records** | Add or delete records. Deleting a record removes counters from screens that reference it and validates affected workflows. |
| **App actions** | Undo or redo the last action. Publish or preview the app. |

The editor displays generated screens alongside the data model and roles, giving you a complete view of the app while you refine it through prompts.

![The editor showing generated screens, data entities, and roles available for refinement.](images/ai-capabilities-refinement-pl.png "App Refinement Editor")

### Additional capabilities

Mentor Web offers the following additional capabilities for refining apps in the editor.

* **WYSIWYG refinement**. Preview screens and data models immediately with automatic validation. Applied suggestions appear with sample data.
* **App customization**. Customize the app name and icon. The app name follows ODC application naming rules; refer to [Application naming and URLs](../../building-apps/app-naming.md).

<div class="info" markdown="1">

**About stateflows:** Mentor generates stateflows for entity lifecycle management. A stateflow defines statuses (such as Draft, Submitted, and Approved) and the allowed transitions between them, with conditions for which roles perform each transition and which attributes must be provided. At runtime, records move only along the defined transitions. For multi-step processes that orchestrate actions across entities and systems, use ODC workflows.

![TicketStatus stateflow showing transitions from New to Assigned to In Progress to Resolved to Closed.](images/ai-capabilities-flow-pl.png "TicketStatus Stateflow")

</div>

For a breakdown of what Mentor supports and what requires ODC Studio, refer to [Scope and limits](../coding-agents.md#scope-and-limits).

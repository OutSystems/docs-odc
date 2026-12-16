---
summary: Mentor Web in OutSystems Developer Cloud (ODC) Portal generates apps from prompts; you review the blueprint, refine screens, and publish.
tags:
  - Agentic
  - AI
  - Data Model
  - Mentor
  - Mentor Web
  - Roles
  - Screens
guid: b66ada45-7ffd-473e-a085-e706da1fe0d1
locale: en-us
app_type: reactive web apps
platform-version: odc
figma: https://www.figma.com/design/6G4tyYswfWPn5uJPDlBpvp/Building-apps?node-id=9254-79
outsystems-tools:
  - portal
  - mentor web
coverage-type:
  - apply
audience:
  - Business analyst
  - Developer
topic:
  - creating-apps
isautopublish: true
---

# Create an app with AI in ODC Portal

This procedure walks through creating a basic Employee Onboarding app using Mentor Web in ODC Portal. The workflow covers entering a prompt, reviewing and iterating on the blueprint, generating the app, and refining it in the editor. By the end, the app is published to the development stage and ready for preview or further development in ODC Studio.

For a conceptual overview of phases and checkpoints, refer to [How AI app generation works](how-it-works.md).

## Before you start

Before creating an app, verify the following:

* Access to an ODC organization with agentic development enabled.
* Confirm your role includes the **Mentor** > **Use** and **Asset management** > **Create** permissions. Without **Mentor** > **Use**, Mentor shows a message that asks you to contact your administrator. For more information, refer to [Roles and permissions for members (IT-users)](../../user-management/roles.md).
* If your app references external data, set up Data Fabric connections in ODC before you start. Mentor can reference connected entities during generation but cannot create connections.
* Mentor references elements of other assets only when the sharing rules of their producers let the generated app use them. For more information, refer to [Control element reuse with sharing rules](../../manage-platform-app-lifecycle/sharing-rules/sharing-rules.md).

Agentic development uses generative AI, so results vary and you refine as you go. Keep these constraints in mind when creating apps:

* Closing or refreshing the browser loses the conversation and blueprint.
* Conversations support approximately 10 prompts before you need to start a new conversation.
* Generated app names follow ODC application naming rules. If the prompt produces a name without Latin letters, edit the name before publishing. For details, refer to [Application naming and URLs](../../building-apps/app-naming.md).

For all constraints, refer to [Known limitations](../ai-limitations.md).

## Generate an app with AI

The following procedure uses an Employee Onboarding app as an example to demonstrate the app generation workflow.

To create an Employee Onboarding app with AI in ODC Portal:

1. Go to **Portal** > **Apps**.

1. [Optional] In a multi-portfolio organization, select the portfolio where you want to create the app.

      For more information about portfolios, refer to [Asset portfolios](../../manage-platform-app-lifecycle/portfolios/portfolios-overview.md).

1. Go to **Create** > **Web app** > **Generate with Mentor**.

      The app creation screen opens with a prompt field and an option to upload a requirements file.

      ![Initial screen of Mentor Web to start creating an app with AI, showing a prompt field and an illustration of app generation steps.](images/generate-app-with-ai-odc-pl.png "Initial screen of Mentor Web to start creating an app with AI")

1. Enter the following prompt and press **Enter**:

      "Create an Employee Onboarding app that tracks employee details, onboarding steps, and status. It should have list and edit screens and roles for HR and Managers."

      Mentor generates a blueprint for the app.

1. Review the [blueprint](blueprint.md). To edit the blueprint, enter a prompt in the Mentor panel. For example, enter: "Add a DreamVacation attribute to the Employee entity."

      ![Mentor app blueprint screen showing data model, screens, roles, and permissions for an Employee Onboarding app.](images/verify-data-model-permissions-screens-ai-pl.png "Mentor app blueprint to verify app structure")

1. When the blueprint reflects the requirements, select **Generate**.

      Mentor generates and publishes the app to the development stage, then opens the editor. The app preview includes sample data immediately.

      At this stage, you can access your app in **Portal** > **Apps** or in ODC Studio. For the purposes of this tutorial, continue with the next step.

1. In the editor, refine the app through prompts. Then select **Publish** to publish the changes.

      ![The editor showing generated screens for an Employee Onboarding app, with options to edit and refine the app.](images/app-gen-preview-screen-pl.png "The editor after generating the app")

1. Select **Preview** to open the live app.

      If you're accessing the app for the first time, the sign-in screen opens with options to select a sample user.

      ![Live preview of the Employee Onboarding app showing a list of employees with details like job title, department, hire date, phone number, and profile picture.](images/live-app-preview-ai-generated-sa.png "Live preview of the generated app")

1. The app is ready. You can continue with one of these options:

      * **Refine in the editor** through additional prompts to adjust entities, screens, or roles.
      * **Preview** to review generated screens with sample data before moving to implementation work.
      * **Open in ODC Studio** for capabilities beyond Mentor Web, such as complex logic, external integrations, or advanced UI customization. For a breakdown of what Mentor supports and what requires ODC Studio, refer to [Scope and limits](../coding-agents.md#scope-and-limits).
      * **Deploy** through **Portal** > **DELIVER** > **Deployments** to move your app to the test and production stage.

## Next steps

You've created an app from requirements using Mentor Web. To improve results on future apps, explore prompt strategies and learn about the patterns Mentor Web recognizes.

* [How AI app generation works](how-it-works.md) - Understand the full workflow from input to publication, including the blueprint review step.
* [Prompts for Mentor Web](prompts.md) - Browse prompt examples for UI patterns, dashboards, and multi-pattern scenarios.
* [Use requirement documents](requirements-doc.md) - Provide structured specifications as an alternative to prompts for complex apps.
* [Effective prompts for Mentor](../effective-prompts.md) - Learn prompting strategies that apply across all Mentor tools.

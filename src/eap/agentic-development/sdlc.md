---
summary: Agentic development integrates into the ODC software development lifecycle across generation, testing, deployment, maintenance, and governance.
tags:
  - Agentic
  - AI
  - Deploy
  - Development lifecycle
  - Mentor
  - Mentor Studio
  - Testing
guid: 7c3b8a4f-2d1e-4b9a-9e7f-6a5d3c2b1f0e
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
  - understand
audience:
  - Architect
  - Developer
  - Platform administrator
topic:
  - creating-apps
isautopublish: true
---


# Agentic development in the SDLC

Apps created through agentic development follow the standard ODC software development lifecycle. Understanding how this paradigm integrates with your existing workflow helps you plan from initial concept through production deployment and ongoing maintenance.

## Integrate agentic development into ODC

Agentic development fits into OutSystems Developer Cloud as an accelerated entry point to the standard development lifecycle. Prompt-based development extends your existing workflow by providing a conversational interface for the initial phases of app creation.

### For ODC teams

If you already develop in ODC Studio, think of agentic development as an alternative starting point for new apps. You describe your requirements in natural language. ODC generates the app scaffolding, complete with data models, UI layouts, and security roles, which you then refine through prompts before transitioning to ODC Studio.

As your development needs grow beyond common patterns, you work in ODC Studio. There, Mentor Studio and manual development handle custom client or server actions, advanced aggregates with complex filtering, and external integrations.

### For O11 teams

If you develop in OutSystems 11, you'll recognize familiar concepts. ODC still relies on visual development and model-driven architecture, with the OutSystems compiler applying established standards to the generated model as it does to any app. What changes is the interface for initial app creation. You describe your requirements conversationally, and ODC generates the foundation.

One difference to note: ODC uses a cloud-native, stage-based deployment model. Apps deploy through development, QA, and production stages using ODC deployment in Portal, which differs from the LifeTime-based deployment in O11.

## Generate and transition to ODC Studio

The workflow follows the same generate-review-refine cycle described in [Thinking with AI](thinking-with-ai.md). You provide prompts or requirement documents, review the blueprint, generate the app, and refine through iteration. When your app needs capabilities beyond common patterns, such as custom actions, advanced aggregates, external integrations, or complex business logic, you build them in ODC Studio with Mentor Studio or manual development. With OutSystems MCP, the agent in your MCP host builds and changes the app through Mentor, and the same lifecycle controls apply. For more information, refer to [OutSystems MCP](outsystems-mcp/outsystems-mcp-overview.md).

## Test, deploy, and maintain

Apps created through agentic development are standard ODC apps and follow the same lifecycle processes.

* **Testing.** Test manually in the development stage, automate tests through ODC APIs, or conduct user acceptance testing before production deployment. No additional process is required.
* **Deployment.** Move your app through the standard ODC stages (development to QA to production) using the deployment pipeline. From the deployment system's perspective, there is no difference between an app created through agentic development and one built entirely in ODC Studio.
* **Maintenance.** Use ODC Studio for ongoing development work and bug fixes. Return to agentic development for structural changes like adding entities, modifying data models, or adjusting security roles. Version control and lifecycle management follow standard ODC processes regardless of which tool you use.

## Govern and collaborate

Because an app built through agentic development is a standard ODC app, administrators apply the same quality gates, code reviews, security reviews, and architecture governance policies as they do to any other app. For the platform guarantee behind this parity, refer to [Platform guarantees and AI interpretation](odc-ai-and-platform.md).

This consistency enables collaboration across teams. You can iterate on requirements using agentic development, describing changes conversationally while the AI handles implementation details. When implementation requires deeper technical work, you move to ODC Studio for complex logic. Architects review generated patterns and provide guidance just as they would for any app, ensuring the architecture aligns with organizational standards. Administrators manage deployment, monitoring, and governance through the same tools and processes they use for all ODC apps, maintaining consistency across your app portfolio.

### Control who can use Mentor

Beyond app-level governance, administrators control who can use the Mentor tools. Tenant administrators grant the **Mentor** > **Use** permission through organization roles in the ODC Portal. The built-in **Developer** role includes this permission by default. For custom roles, administrators add the permission explicitly.

ODC enforces the **Mentor** > **Use** permission in Mentor Studio, Mentor Web, and OutSystems MCP. Users without the permission see a message in Mentor that asks them to contact their administrator. In OutSystems MCP, the permission applies only to the tools that use Mentor to create or edit apps. Other tools, such as the tools that query tenant information, work without it.

The **Mentor** > **Use** permission grants access to Mentor. What Mentor can change depends on the user's other permissions. Creating an app requires **Asset management** > **Create**, and editing an app requires **Asset management** > **Open** and **Change**.

In an organization with multiple portfolios, **Mentor** > **Use** is a portfolio level permission. Administrators grant it for each portfolio in a role, which limits Mentor to the portfolios they choose. The built-in **Developer** role applies to the main portfolio only. For users who work in other portfolios, administrators assign a custom role that includes the permission for those portfolios, or assign the **Developer** role to those portfolios.

Role changes that grant or revoke the **Mentor** > **Use** permission appear in your organization's audit trail alongside other role changes.

For more information about the Mentor permission and how to assign it through roles, refer to [Roles and permissions for members (IT-users)](../user-management/roles.md). For more information about reviewing access changes, refer to [Audit trails](../monitor-and-troubleshoot/audit-trail/audit-trail.md).

For an unattended agent that connects to OutSystems MCP with an API client, administrators grant **Mentor** > **Use** in the permissions of the API client. For more information, refer to [Connect unattended agents to OutSystems MCP with an API client](outsystems-mcp/connect-unattended-agents.md).

## Related resources

Agentic development integrates into your existing testing and deployment processes, and introduces access controls for who can use Mentor. The following resources cover the tools and concepts that support each phase of the lifecycle.

* For the conceptual shift to prompt-based development and iteration strategies, refer to [Thinking with AI](thinking-with-ai.md).
* For an overview of the three paths and guidance on when to use each, refer to [Agentic development](intro.md).
* For technical details on how Mentor interacts with the OutSystems compiler and app model, refer to [Architecture](architecture.md).

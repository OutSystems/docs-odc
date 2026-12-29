---
summary: "Mentor in OutSystems Developer Cloud (ODC) applies layered safeguards: data isolation, safe output, user approvals, and access governance."
tags:
  - Agentic
  - AI
  - Data
  - Logging
  - Mentor
  - Mentor Studio
  - Security
guid: 8ec0312c-41cd-4c37-8059-50d385cad7ef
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
  - Tech lead
  - Platform administrator
  - Developer
topic:
  - creating-apps
isautopublish: true
---

# Security and safeguards

Mentor reads and changes your apps. OutSystems applies safeguards across that interaction: data privacy and isolation, prompt logging, guardrails and content filtering, output safety, human oversight, and access governance.

## Data privacy and isolation {#data-privacy}

OutSystems processes the data you send to Mentor under enterprise agreements and platform controls that enforce privacy and isolation.

* **Model training.** Enterprise agreements with the AI providers prohibit training third-party AI models on your prompts and requirement documents.
* **Tenant isolation and encryption.** OutSystems encrypts your data in transit and at rest with tenant-specific keys, and processes it in isolation from other tenants.
* **Mentor reads your app's model.** Mentor reads the OutSystems Model, including your app's structure, logic, and UI, at design time. Mentor sends text in your app, such as static values, to the model as context. Mentor also sends the text and images in any file you attach to a prompt. Avoid putting personal and sensitive data in prompts, attached files, and app content.

For where OutSystems processes this data, refer to [Data platform](../manage-platform-app-lifecycle/platform-architecture/intro.md#data-platform).

<div class="warning" markdown="1">

Don't include personally identifiable information (PII) such as real names, email addresses, phone numbers, or government IDs in prompts, requirement documents, or attached files. Use placeholder or fictional data instead.

</div>

## Prompt logging {#prompt-logging}

OutSystems logs the prompts you submit to Mentor to audit agentic development activity and improve the service. Organization administrators can retrieve and export the logged prompts of their organization through an API, for example to answer an audit.

* **Scope.** Prompt logging applies at the tenant level and is on by default. The tenant setting governs every portfolio and stage.
* **Logged data.** Mentor records each prompt you submit, in every product surface where you use Mentor, such as Mentor Studio. Each record includes the prompt text, the text and images in any file you attach to the prompt, a timestamp, the source surface, and the affected asset when the prompt changes one. For what to avoid in your prompts and attached files, refer to [Data privacy and isolation](#data-privacy).
* **OutSystems access.** OutSystems may access prompt logs internally for auditing and service improvement.
* **Organization access.** A user or API client that holds the **Access chat history** permission reads the logged prompts of every developer in the organization through the Mentor chat history API, including the files attached to them. The permission applies to the whole organization, and the API is read-only.
* **Retrieved data.** The API lists the Mentor sessions of the organization with the developer and the status of each session. It returns the prompts of a session in order, and it downloads the files attached to them. A session that a developer archives stays in the results with an archived status.
* **Audit of access.** The platform records each read of a session's prompts and each file download in the audit trail before the API returns the content. The platform also records a failed or denied attempt to read prompts or download a file. If the platform can't record a request, the API returns no content.

Prompt logs persist for auditing even when the Mentor interface discards your conversation. For example, if you close your browser during a Mentor Web session, Mentor discards the conversation and blueprint, and the prompts you submitted remain logged.

To export the Mentor prompt history of your organization, refer to [Export Mentor prompt history](../reference/apis/public-rest-apis/export-mentor-chat-history.md). To call the API, refer to [Getting started with the ODC REST APIs](../reference/apis/public-rest-apis/getting-started.md). For the audit events, refer to [Audit trail](../monitor-and-troubleshoot/audit-trail/audit-trail.md). For the errors the API returns, refer to [Context Service errors](../../error/ctxs/context-service-errors.md).

## Guardrails and content filtering {#guardrails-filtering}

Guardrails screen the prompts you submit to Mentor and the responses Mentor returns. Content filtering implements those guardrails, at the AI provider level and at the OutSystems level.

* **Provider guardrails.** The AI models Mentor runs on, hosted by providers such as AWS Bedrock, apply built-in content filters that screen for violations of the providers' safety policies.
* **OutSystems guardrails.** Mentor adds filtering of its own. For example, Mentor scopes its responses to your app, withholds internal implementation details, and masks personal data it identifies in your prompts. Masking depends on successful identification, so avoid putting personal data in your prompts.

<div class="info" markdown="1">

For the guardrails that inspect the prompts and AI model responses of the AI agents you build and run in your apps, refer to [Agent guardrails](../building-apps/build-ai-powered-apps/guardrails.md).

</div>

## Output safety {#output-safety}

Mentor's output takes the form of structured model changes. Mentor turns your prompts into changes to the OutSystems Model, expressed as standard OutSystems Markup Language (OML), so the compiler processes them like any other model change. For the standards the platform enforces on every app regardless of origin, refer to [Platform guarantees and AI interpretation](odc-ai-and-platform.md).

## Human oversight and control {#human-oversight}

Human approval is a safeguard against unintended changes. Mentor proposes complex changes for you to accept before it applies them, and you review the result of every change. For how planning and review work, refer to [Your control over changes](coding-agents.md#your-control-over-changes) and [Review and accept the plan](mentor-studio/how-it-works.md#accept-plan).

## Access and governance {#access-governance}

Agentic development inherits your existing ODC governance. Access follows your ODC roles and permissions. Administrators grant the **Mentor** > **Use** permission to control who can use Mentor. Apps created or modified through agentic development follow the same governance, deployment, and review processes as any other ODC app. For how administrators govern who can use Mentor and how agentic development fits the software development lifecycle (SDLC), refer to [Agentic development in the SDLC](sdlc.md).

## Work from an MCP host {#mcp-host}

When you work from an MCP host through OutSystems MCP, two AI systems take part: the agent in your MCP host and Mentor. The safeguards on this page apply to Mentor. The agent, and the large language model (LLM) it runs on, are part of the MCP host that you choose and configure.

* **Data boundary.** The OutSystems MCP server receives the tool calls that the agent sends, including the prompts the agent writes for Mentor. The LLM behind the agent receives your requests and the context that the agent sends it, such as tool results that describe your apps. In a security review, treat the context the agent sends to its LLM as the data that leaves OutSystems.
* **Identity.** Each tool call runs under the identity that signs in to OutSystems MCP, which is your ODC user, or an ODC API client for an unattended agent. OutSystems authorizes each call against the roles of that identity, as it does in ODC Portal.
* **Confirmation.** OutSystems enforces your roles on every operation. Confirmation before an operation that changes your tenant is an instruction that the agent follows, and your MCP host can also ask you to approve a tool call.

For more information about identity, confirmation, and data residency, refer to [Governance in OutSystems MCP](outsystems-mcp/governance.md).

## Compliance {#compliance}

OutSystems operates Mentor under its enterprise security and compliance framework. For certifications, attestations, AI providers, and data residency, visit the [OutSystems Trust Center](https://security.outsystems.com/).

## Continuous testing and improvement {#continuous-testing}

OutSystems tests Mentor continuously, including independent security reviews, to match current security best practices. Feedback you give on responses, together with anonymized usage patterns, informs improvements to Mentor.

## Related resources {#related-resources}

The safeguards described here extend platform-wide security and the broader agentic development docs. The following resources add detail.

* For the data platform features that log Mentor prompts, refer to [Features that send data to the data platform](../manage-platform-app-lifecycle/platform-architecture/intro.md#data-platform-features).
* For how Mentor works, refer to [Mentor](coding-agents.md).
* For the architecture behind agentic development, refer to [Architecture](architecture.md).
* For safeguards on the AI agents you build and run, refer to [Agent guardrails](../building-apps/build-ai-powered-apps/guardrails.md).
* For platform-wide security, refer to [Security of OutSystems Developer Cloud](../security/security.md).
* For certifications and policies, visit the [OutSystems Trust Center](https://security.outsystems.com/).

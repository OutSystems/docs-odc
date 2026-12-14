---
guid: 8f9e2d45-a1c7-4b62-9854-12e7f9b8c3a6
locale: en-us
summary: Learn how to build consumer apps that interact with AI agents, managing user sessions and processing user input through the agent workflow.
figma: https://www.figma.com/design/6G4tyYswfWPn5uJPDlBpvp/Building-apps?node-id=7613-159&p=f&t=JTOV8cE34sR9mPPz-0
coverage-type:
  - apply
topic:
  - consume-ai-agent
  - consumer-app-workflow
app_type: mobile apps, reactive web apps
platform-version: odc
audience:
  - Developer
  - Front-end developer
  - Tech lead
tags:
  - Agentic
  - AI
  - End-users
  - Front-End
  - Logic
  - Mobile app
  - UI
outsystems-tools:
  - odc studio
helpids:
isautopublish: true
---

# Consuming AI agents in apps

Consumer apps are the user-facing applications that interact with AI agents to provide intelligent experiences to end users. These apps manage user sessions, process user input, and orchestrate communication with AI agents to deliver contextual, conversation-driven functionality.

<div class="info" markdown="1">

Relationships between agentic, web, mobile apps, and libraries are governed by specific dependency rules to ensure that those apps are loosely coupled. Before adding references, review the architectural guidelines in [Reuse elements across apps](../../app-architecture/reuse-elements.md)

Which elements of other assets an app can reference also depends on sharing rules. For more information, refer to [Control element reuse with sharing rules](../../manage-platform-app-lifecycle/sharing-rules/sharing-rules.md).

</div>

When making calls to the AI agent, the consumer app must pass the `UserInput` and `SessionId` parameters. The `UserInput` contains the user's message, query, or request that the agent processes. The `SessionId` [maintains conversation context across multiple interactions](agentic-apps.md#state-persistence), ensuring the agentic app can reference previous exchanges and provide contextually relevant responses. Generate a unique `SessionId` using the `GenerateGuid` Server action in ODC Studio, though you can use any method that produces a unique identifier.

<div class="warning" markdown="1">

Before deploying an app or workflow that consumes an agent to a new stage (like Quality or Production), ensure the agentic app is deployed to that stage first. For more details on the agent lifecycle, refer to [Deploying assets](../../deploying-apps/deploy-apps.md#deployment-considerations-for-agentic-apps--deploy-agentic)

</div>

## High-level process overview

A consumer app handles user interactions through a simple workflow that leverages [state persistence](agentic-apps.md#state-persistence):

1. **Session setup**: Generate a unique `SessionId` using `GenerateGuid`
1. **User interaction**: Capture `UserInput` from the UI components  
1. **Agent call**: Invoke the agent's service action with `UserInput` and `SessionId`
1. **Response handling**: Process and display the `Response` output parameter from the Service action
1. **Session continuity**: Persist the `SessionId` for subsequent interactions

The following screenshot shows a consumer app's logic flow. The sample logic generates a unique session identifier using the built-in `GenerateGuid` Server action. This action creates a globally unique identifier (GUID) that serves as the `SessionId` for maintaining conversation context, though any unique identifier generation method works. Add the `GenerateGuid` action to your logic by dragging it from the toolbox or typing its name in the action flow.

![Consumer app workflow diagram showing the interaction between user input, session management, and AI agent communication](images/consumer-app-ai-odcs.png "Consumer App Workflow")

<div class="info" markdown="1">

This example shows multiple Server calls from Client actions for demonstration purposes. In production apps, [minimize Server action calls from Client actions](../logic/best-practices-logic.md#avoid-multiple-server-calls-in-a-client-action-flow) by consolidating logic into fewer server-side operations to improve performance and user experience.

</div>

### Agentic app logic

On the agentic app side, the Service action receives `UserInput` and `SessionId` as input parameters and processes the request. The agent uses the `SessionId` to retrieve conversation context and track interaction history, while the `UserInput` contains the specific message or query to process. The agent then orchestrates the [necessary actions](create-agent.md)- such as retrieving grounding data, building messages for the AI model, and generating a contextually relevant response- before returning the result through the `Response` output parameter to the consumer app.

![Agent app workflow](images/agent-app-logic-odcs.png "Agentic app sample logic")

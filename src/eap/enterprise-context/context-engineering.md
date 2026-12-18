---
summary: Context engineering selects the instructions, tools, knowledge, and history that an AI model receives at each step, and context management sets what an agent's context window holds. ODC applies both to Mentor, to the agent in an MCP host, and to the AI agents in your apps.
tags:
  - AI
  - Agentic
guid: 5e6b1fc4-bfc6-4cc1-b919-449f4bd3a5d4
locale: en-us
app_type: reactive web apps
platform-version: odc
figma:
outsystems-tools:
  - odc portal
  - odc studio
  - mentor studio
coverage-type:
  - understand
content-type:
  - conceptual
audience:
  - Developer
  - Architect
  - Tech lead
topic:
  - context-engineering
  - context-for-ai-models
  - context-management
isautopublish: true
---

# Context engineering and context management for AI agents

An AI agent bases each answer on its training data and on the context that it receives at each step. When the context lacks a fact, holds a wrong fact, or places the right fact among irrelevant content, the agent returns a wrong answer, even with clear instructions. Context engineering and context management set what the context contains. In ODC, the platform assembles the context of Mentor, and you assemble the context of the AI agents that you build in your apps.

## Context for an AI model

Context is the set of tokens that an AI model receives with a request. The model keeps no state between requests, so each request carries everything that the model uses besides its training data.

An agent runs as a sequence of steps. At each step, the harness, which is the software that runs the agent and calls the model, builds the context and sends it in a new request. The context of each step includes the following parts:

* System instructions, which set the role, the rules, and the output format of the agent.
* Tool definitions, which give the name, the description, and the input parameters of each tool that the agent can call.
* Examples, which show the expected input and output.
* Retrieved knowledge, such as search results, records, and document passages, which the harness adds for the current step.
* History, which holds the earlier turns of the conversation and the results of earlier tool calls.

The parts differ in how often they change. System instructions, tool definitions, and examples stay the same across the steps of a task. Retrieved knowledge and history change at every step, and history grows with each tool call.

When the context lacks a fact that the task needs, the model answers from its training data, which can be out of date or unrelated to your organization. To find what an answer is based on, inspect the context of the step that produced the answer.

### Context parts of an AI agent in ODC

When you build an AI agent in an ODC app, you define each part of its context in the logic of the agentic app. The following table maps each part of the context to the ODC capability that supplies it.

| Context part | ODC capability |
| ------------ | -------------- |
| System instructions | The system prompt of the agent |
| Tool definitions | The names, descriptions, and input parameters of the agent actions, including the tools from MCP servers and prebuilt connectors |
| Examples | The messages that the agent sends to the AI model, such as examples that you write in the system prompt |
| Retrieved knowledge | The grounding data, from sources such as knowledge bases, semantic search, and the data of your apps |
| History | The earlier turns of the conversation and the agent memory that persists across the calls of a session |

Mentor and the agent in an MCP host receive their context from other sources. The platform retrieves the context of Mentor. The agent in an MCP host reads the OutSystems skills as instructions and the descriptions of the OutSystems MCP tools as tool definitions. It receives the results of app lookups and context lookups as retrieved knowledge.

## Context engineering and prompt engineering

Context engineering is the practice of selecting and arranging all the context that a model receives at each step of an agent's task. The context must fit within the token limit of the model. Prompt engineering, the wording of the instructions, is one part of context engineering.

Context engineering aims for the smallest set of tokens that contains what the step needs. Each token that the step doesn't use adds cost, and a longer input lowers the accuracy of the model.

Clear instructions remain necessary, and they're a fixed part of the context. In a multi-step task, retrieved knowledge and history change at every step, and the accuracy of each step depends on that changing content.

Context engineering is iterative. You change one part of the context, run the same tasks again, and compare the results.

### Context engineering of AI agents in ODC

In ODC, you engineer the context of an AI agent in the logic of the agentic app. You select the grounding data, write the system prompt, choose the history that each call includes, and describe the agent actions.

ODC provides the following capabilities to measure the effect of a change to the context:

* **Message testing**: Sends a system message and a user message to the AI model that you select in ODC Studio, and shows the response and the number of input and output tokens.
* **Agent evaluations**: Run the agent on a fixed dataset of test cases and score the results. After you change the system prompt, the agent actions, or the grounding data, run the same evaluation and compare the scores.
* **Detailed execution traces**: Record the prompt of each call to the AI model, including the grounding data, together with the response, the tool calls, and the token usage. You enable the traces for each agent in the ODC Portal.

## Meanings of context management

Context management has a narrow meaning in agent engineering and a broad meaning in knowledge management:

* **Agent engineering**: The techniques that set what enters an agent's context window, what stays in it, what leaves it, and what persists outside it, during a run and across runs.
* **Knowledge management**: The curation, governance, and maintenance of the information that an organization's agents read.

The pages in this section use the agent engineering meaning, unless a sentence names the knowledge management meaning.

In ODC, the agent engineering meaning applies to the logic that builds the messages of an AI agent, and to the conversations and sessions of Mentor. The knowledge management meaning applies to tasks such as curating the files of a knowledge base in each stage.

## Limits of the context window

The context window is the maximum number of tokens that a model accepts in one request. Retrieval stays necessary as context windows grow larger, because the following limits apply to long inputs:

* **Context rot**: Model accuracy declines as the input grows, before the input reaches the size limit of the window. Content that resembles the relevant fact without answering the question lowers accuracy further.
* **Lost in the middle**: Models use a fact at the start or the end of a long input more accurately than a fact in the middle.
* **Cost across steps**: An agent sends its context with each step, so the input tokens of a task grow with the number of steps. For example, an agent that runs 50 steps with 20,000 tokens of context in each step sends 1,000,000 input tokens for one task.
* **Access and sources**: Retrieval can filter content by the permissions of the user, and it returns the source of each passage, so the agent can cite what it used. A long input that holds every document also holds the documents that the user can't access.

Loading every available tool and document into the context has the same effect as a long input. Tools and documents that the step doesn't use add tokens and distractors, which lower accuracy and raise cost. Retrieval selects the facts and the tools that a step needs, which keeps the input short and places the relevant facts in the context.

### Context window limits in ODC

ODC provides settings that limit the size of the context and the length of an agent's loop of action calls:

* **Search results**: Knowledge base search and semantic search accept a maximum number of results, a minimum relevance score, and filters that limit the search to specific records or documents.
* **Action-calling limits**: You set limits on the tokens, the reasoning loops, or the action calls of an agent. When the agent reaches a limit, it stops calling actions and raises an error.
* **Response length**: A maximum number of output tokens limits the length of the response. A response that reaches the limit ends early and returns without an error.
* **Mentor conversations**: In Mentor Studio, long iterations can reach the maximum conversation length. When responses become inconsistent, start a new conversation. Each conversation starts without the context of your earlier conversations.

<div class="warning" markdown="1">

The Semantic Search node returns results without checking whether the end user can access a record or a file. Set filters that return only the records that the user can access.

</div>

## Operations on agent context

An agent, or the harness that runs it, applies the following operations to keep its context within the limits of the window. Each operation has a trade-off:

* **Write**: Store context outside the window, such as a plan, notes, or files for later steps, or long-term memory for later sessions. Memory that persists across sessions needs a record of its author, time, and source, so that you can find and delete a wrong entry.
* **Select**: Retrieve the context that the current step needs, such as relevant documents, memories, or tool definitions. The agent keeps identifiers, such as file paths, URLs, or object keys, and retrieves the full content when a step needs it. Selection depends on the quality of the retrieval, and a fact that the search misses is absent from the step.
* **Compress**: Reduce context that grows too long. Clearing removes the raw results of tool calls that the agent already used. Masking removes older tool results and keeps the record of the actions that the agent took. Summarization replaces earlier history with a summary, which loses detail. Each change to earlier tokens invalidates the prompt cache of the model provider, which raises the cost of the next request.
* **Isolate**: Run a subtask in a separate context window, such as a subagent, and return only its result to the main agent. Isolation keeps the failed attempts of the subtask out of the main context. The subagents use more tokens in total, and the handoff of the result can lose detail.

### Context operations in ODC

Each agent that works with ODC applies the write, select, compress, and isolate operations. These agents are the AI agents that you build in your apps, Mentor, and the agent in an MCP host that works through OutSystems MCP. The following table lists the ODC capability that performs each operation for each agent.

| Operation | ODC capability | Agent |
| --------- | -------------- | ----- |
| Write | Agent memory stores conversation turns or generated data for later calls, and a session identifier continues a conversation. | AI agent in an app |
| Write | A Mentor session holds the app models and the conversation history between turns. Publishing writes the changes to the app. | Mentor, which the agent in an MCP host starts |
| Select | Grounding data supplies the content for each call, retrieved with search filters, a maximum number of results, and a minimum score. | AI agent in an app |
| Select | Context lookups return the objects that a query matches, and the app model stays on the server. | Agent in an MCP host |
| Select | Mentor Studio reads the element that you select and the view that you have open in ODC Studio. | Mentor |
| Compress | The agent logic sets which earlier turns and which grounding data each call includes. | AI agent in an app |
| Isolate | In multi-agent patterns, such as the sequential and parallel patterns, each agent receives the input of its subtask, and the next agent receives its output. | AI agents in an app |
| Isolate | The agent in an MCP host delegates app changes to Mentor, which edits the app model on the server and returns the result. | Agent in an MCP host, and Mentor |

## Context failure modes

Context fails when it holds stale, conflicting, irrelevant, or incorrect content. The agent then returns a wrong answer or takes a wrong action. The following table lists failure modes and a countermeasure for each. The failure modes are examples, not a complete list.

| Failure mode | Effect on the agent | Countermeasure |
| ------------ | ------------------- | -------------- |
| Stale context | The context describes an earlier state of the source, such as a document that changed after the agent read it. | Compare the result with the source before you act on it. |
| Context poisoning | An incorrect fact, such as a hallucination, enters the context, and later steps reuse it. | Remove the fact from the history and the memory, or start again with a new context. |
| Context distraction | A long history has more effect on the output than the instructions, and the agent repeats earlier actions. | Compress the history, and limit the number of steps. |
| Context confusion | Irrelevant documents or extra tool definitions affect the output. | Select fewer documents and tools for each step, and keep the ones that the step uses. |
| Context clash | Parts of the context contradict each other, such as two instruction files with conflicting rules. | Remove the outdated rule when you add a new one, and review combined instruction files for contradictions. |

Stale context often becomes context clash. When you add a rule to an instruction file and keep the rule that it replaces, the context holds both.

### Context failure diagnosis in ODC

To diagnose a wrong answer from an AI agent in your app, enable detailed execution traces and read the prompt of the call that produced the answer. The prompt includes the grounding data, so you can tell whether the fact was missing, wrong, or present. ODC provides the following countermeasures for each failure mode:

* **Stale context**: Context lookups return the objects of the published revision of each app. To work with changes that you haven't published, publish the app first, or use Mentor Studio, which reads the OutSystems Model of the open asset. Knowledge base files and semantic search content appear in results after the platform indexes them.
* **Context poisoning**: When a Mentor session returns wrong or empty results, or references an object that doesn't exist, cancel the turn, close the session, and start a new session. The new session starts from the most recent published revision of each app. In Mentor Studio, start a new conversation.
* **Context distraction**: Set an action-calling limit on the reasoning loops or the action calls to stop an agent that repeats action calls.
* **Context confusion**: Add only the agent actions that the agent uses, and describe each action and each parameter precisely. Set filters and a minimum score on each search that supplies grounding data.
* **Context clash**: Review the system prompt and the action descriptions together, because the model reads both when it selects an action.

## Related resources

The following pages describe the ODC capabilities on this page in more detail, including how to implement them:

* [Context that agents read in ODC](context-agents-read.md)
* [Capabilities of a platform context layer](platform-context-layer.md)
* [Agentic apps in ODC](../building-apps/build-ai-powered-apps/agentic-apps.md)
* [Creating an agent in ODC Studio](../building-apps/build-ai-powered-apps/create-agent.md)
* [AI agent actions](../building-apps/build-ai-powered-apps/function-calling.md)
* [Semantic search inputs and results](../building-apps/build-ai-powered-apps/semantic-search/search-inputs-results.md)
* [Agent evaluations](../building-apps/build-ai-powered-apps/about-agent-evaluations.md)
* [Enable detailed execution traces for an agent](../monitor-and-troubleshoot/agent-monitoring/detailed-execution-traces.md)
* [Delegation to Mentor](../agentic-development/outsystems-mcp/mentor-delegation.md)
* [Find and resume past conversations in Mentor Studio](../agentic-development/mentor-studio/conversation-history.md)

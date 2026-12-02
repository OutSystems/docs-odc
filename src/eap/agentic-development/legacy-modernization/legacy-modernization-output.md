---
summary: Legacy modernization produces a running ODC app, a design, specification and report documents, and a test suite. Some work, such as real data and integrations, remains for your team.
tags:
  - Agentic
  - AI
  - Development lifecycle
  - Domains
  - Mentor
  - Quality Assurance
  - Testing
guid: 18889fd8-74fd-49b8-b832-9c2fd456275d
locale: en-us
app_type: reactive web apps
platform-version: odc
figma:
coverage-type:
  - understand
  - evaluate
content-type:
  - conceptual
audience:
  - Business analyst
  - Developer
  - Product owner
  - Tech lead
topic:
  - decide-legacy-go-live-work
  - compare-legacy-data-models
  - enable-legacy-app-sign-in
  - implement-legacy-integrations
isautopublish: true
---

# Output of legacy modernization

Legacy modernization produces a published and working ODC app in the development stage, documents that describe it, and a test suite that checks it. The generated app is a starting point, and your team continues to evolve the app before go-live. This article describes each output and the tasks that remain after generation.

## Output of legacy modernization {#modernization-output}

The process produces a running app and the documents and checks that describe it. The following table lists the output and who uses it.

| Output | What it is | Who uses it |
| --- | --- | --- |
| ODC app | A working app deployed in the development stage of your ODC tenant, which you open through its URL. | Developers, business analysts, and business stakeholders who review the app. |
| Design | The approved design of the app, either in Figma or as HTML mockups. | Business stakeholders and designers who check that the screens match the design. |
| Business Spec | A document that describes the requirements of the legacy app. | Business stakeholders who confirm that the requirements are complete and correct. |
| Domain documents | PDF documents that describe each business area of the app in more detail, and list open questions for the application owners. | Business stakeholders and application owners. |
| Implementation Report | A summary of what the process built from the specifications, which requirements passed testing, and what remains. | Developers, tech leads, and product owners who plan the remaining work. |
| Test suite | A set of browser tests that go through the user journeys of the app and check them against the Business Spec. | Developers who validate the app and check later changes. |

### Business specification {#business-spec}

The **Business Spec** documents the requirements that the new app must meet to keep the behavior of the legacy app. It describes the tasks that users complete in the app, the business rules that the app applies, and the data that the app stores.

Mentor generates the new app from these requirements, so an error in the **Business Spec** appears in the generated app. Business stakeholders, business analysts, and application owners review the Business Spec to confirm that the requirements are complete and correct. Developers and tech leads use it to understand the scope of the app.

The **Business Spec** is derived from the legacy source. Application owners confirm the business rules, processes, and user groups before app generation. The specification describes what the app must do and not how it's built.

### Domain documents {#domain-documents}

The **Business Spec** points to a set of domain documents. Each domain document describes one business area of the app in more detail and lists the open questions for that area. Share the PDF versions of the Business Spec and the domain documents with business stakeholders. The Markdown versions contain the same information, and developers can read them or give them to an agent.

The process also produces technical files that the agent uses during generation. These files aren't intended for stakeholder review.

### Implementation report {#implementation-report}

The **Implementation Report** is the main summary of the generation. It describes the following at a high level:

* What the process built from the specifications.
* Which user journeys passed testing.
* Which requirements are not implemented or not tested.
* The next steps for your team.

Use the report to decide what to complete before go-live. If your stakeholders need a non-technical summary, ask the agent for a business brief.  A business brief is a short document that describes the migrated app in business terms, such as what it does and why it matters. It leaves out the technical detail.

### Test suite {#test-suite}

The test suite verifies the user journeys of the generated app against the Business Spec. Run the test suite to confirm that the app behaves as the Business Spec describes. After you add a feature or close a gap, run it again to confirm that the existing behavior still works.

The agent can run the tests when you continue to develop the app in the same session. Running the tests after each change isn't automatic, so include it in your own process.

## Work that remains after generation {#remaining-work}

The generated app is a starting point for your project and not a finished product. The process uses sample data and leaves some items for your team. The following table describes the work that remains.

| Work | Description |
| --- | --- |
| Gaps in the Implementation Report | Review each requirement that the report lists as not implemented or not tested. Turn these into a backlog and complete them. |
| Open questions | Answer the open questions in the domain documents with people who know the legacy app. Accept an answer or record it as a known gap. |
| Access control | Before you load real data or switch on sign-in, configure and test end-user roles for screen, server-side, and data access. Verify the roles in server-side logic, not only on the client. For more information, refer to [Broken access control](../../security/owasp-a01-broken-access-control.md#end-user-roles) and [Secure your app with end-user roles](../../user-management/secure-app-with-roles.md). |
| Real data | The generated app contains sample data. After the access control work is done and tested, connect the app to your real data and prepare that data for use. |
| Integrations and libraries | Build the integrations with other systems that the app needs. Create libraries for logic and UI elements that several apps reuse, such as a wrapper around an external system, a shared theme, or custom code that the generated app doesn't include. |
| Sign-in | Sign-in is built but switched off. Configure and test end-user roles first, then switch on sign-in, test it with a real user from your tenant, and deploy the app. |
| Further changes | Changes to the design, data model, or behavior that your team wants beyond the specifications. |
| Testing and approval | Run the test suite, test the app with business users, and get the approval that your organization requires before go-live. |

<div class="info" markdown="1">

Generation doesn't cover full data cleansing, license procurement, infrastructure provisioning, or support after handoff. Plan these items with your OutSystems contact before you start the project.

</div>

## Related resources {#related-resources}

For more information about legacy modernization, refer to the following pages:

* [Legacy modernization with OutSystems MCP](legacy-modernization-overview.md)
* [Converting a legacy app to an ODC app](modernizing-legacy-apps.md)
* [Testing and reporting skills](prove-app-skills.md)
* [Libraries](../../building-apps/libraries/libraries.md)

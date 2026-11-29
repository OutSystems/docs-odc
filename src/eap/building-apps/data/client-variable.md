---
locale: en-us
guid: 7796373E-E82D-4E12-8A46-A55CCCFA2C96
app_type: mobile apps, reactive web apps
platform-version: odc
figma: https://www.figma.com/design/eFzsh8ZIP5AIbRUyjeTV26/Reference?node-id=4694-103&t=TQ4YYayibcTAKIxa-1
summary: OutSystems ODC supports Client Variables in Mobile and Reactive Web apps for client-side data storage in a key-value format.
tags:
  - Client Variables
  - Mobile app
audience:
  - Developer
  - Front-end developer
outsystems-tools:
  - odc studio
  - mentor studio
coverage-type:
  - remember
  - apply
  - evaluate
topic:
  - client-variables
isautopublish: true
---

# Client Variable

In Mobile and Reactive Web apps, use Client Variables to store data client-side in a key-value format. For example, use these variables to store configurations and app context data.

Client Variables can only store [basic data types](../data/data-types.md) and [entity identifiers](../data/modeling/entity.md#primary-key). The one exception is **Binary** data, which is a basic data type, but can't be stored in client variables.
The amount of data you have available for all Client Variables across an environment depends on the browser.

Client Variables reset to their default values when the user signs out of the app or when the platform signs out the user automatically. However, don't use Client Variables to store sensitive or confidential information.

## Add a Client Variable with Mentor Studio

Create a Client Variable by describing it and the elements that use it in Mentor Studio, and validate the variable and its usages before you publish.

In your prompt, include the following:

* The Client Variable
* Its data type
* The widget or logic that uses it

For example, the following sentences form one prompt:

* "Create a Client Variable named SearchKeyword of type Text."
* "Bind it to the Search input on the Employees screen, and filter the Employee aggregate by FirstName using the variable."

### Validate the Client Variable

The platform guarantees that the model is valid, and you decide whether the Client Variable is correct for your requirement. In the **Data** tab of ODC Studio, check the following:

* The Client Variable has a basic data type or an entity identifier. A **Binary** variable isn't valid.
* The default value is a literal.
* The variable doesn't hold sensitive or confidential information, because Client Variables are stored client-side.
* The widget that sets the value, such as the Input widget, has the **Variable** property set to `Client.` followed by the variable name, for example `Client.SearchKeyword`.
* The logic that reads the value, such as the aggregate filter, references the same variable.
* After you publish the app, the value stays when you change screens or close the browser, and the variable returns to its default value when the user signs out.

## Add a Client Variable manually in ODC Studio {#how-to-use}

This example shows how to use a Client Variable to keep the value of a Search widget. The value of the Client Variable is then used to filter an Aggregate. This value is kept if you change to another screen or close the browser.

1. On the **Data** tab, right-click **Client Variables** and select **Add Client Variable**.

1. Enter a name for the variable, for example `SearchKeyword`.

    ![Screenshot showing the process of adding a new Client Variable in the Data tab](images/client-variable-new-odcs.png "Adding a New Client Variable")

1. Select the Input widget.

1. On the **Properties** tab, in the **Variable** field, enter `Client.SearchKeyword`.

    ![Screenshot demonstrating how to set a Client Variable for an Input widget in the Properties tab](images/client-variable-input-odcs.png "Setting Client Variable for Input Widget")

1. Double-click the aggregate on the Elements tree.

1. On the **Filter** tab, click **Add filter**.

1. Insert the filter condition.

    ```
    Employee.FirstName like "%" + Client.SearchKeyword + "%"
    ```

1. To save the filter, click **Close**.

    ![Screenshot of a filtered aggregate with a condition using the Client Variable in the Filter tab](images/client-var-filtered-aggregate-odcs.png "Client Variable in Filtered Aggregate")

After you follow these steps and publish your application, you can test the functionality of the filter in your browser. The text inserted in the Input of the Search widget is stored in the defined Client Variable and is then used to filter the aggregate. When you change to another screen or close your browser, the value is kept and the filter still applies according to that value.

## Properties

<table markdown="1">
<thead>
<tr>
<th>Name</th>
<th>Description</th>
<th>Mandatory</th>
<th>Default value</th>
<th>Observations</th>
</tr>
</thead>
<tbody>
<tr>
<td title="Name">Name</td>
<td>Identifies an element in the scope where it is defined, like a screen or action.</td>
<td>Yes</td>
<td></td>
<td></td>
</tr>
<tr>
<td title="Description">Description</td>
<td>Text that documents the element.</td>
<td></td>
<td></td>
<td>Useful for documentation purpose.<br/>The maximum size of this property is 2000 characters.</td>
</tr>
<tr>
<td title="Data Type">Data Type</td>
<td>The variable data type.</td>
<td>Yes</td>
<td></td>
<td></td>
</tr>
<tr>
<td title="Default Value">Default Value</td>
<td>Initial value of this element. If undefined, the default value of the data type is used.</td>
<td></td>
<td></td>
<td>The default value of a client variable must be a literal.</td>
</tr>
</tbody>
</table>

## Related resources

The following resources describe prompt examples, the steps to prompt Mentor Studio, and what the platform guarantees.

* For more prompt examples, refer to [Prompts for Mentor Studio](../../agentic-development/mentor-studio/prompts.md#ui).
* For the requirements and the steps to prompt Mentor Studio and review the change, refer to [Modify an app with AI in ODC Studio](../../agentic-development/mentor-studio/modify-app.md) and [Review and accept the plan](../../agentic-development/mentor-studio/how-it-works.md#accept-plan).
* For what the platform guarantees and what you validate, refer to [Platform guarantees and AI interpretation](../../agentic-development/odc-ai-and-platform.md).

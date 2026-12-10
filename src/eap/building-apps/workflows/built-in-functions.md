---
summary: The ODC workflow function reference lists supported function groups, unavailable functions, and partial data conversion support.
tags:
  - Logic
  - Workflows
guid: 2370adfe-ecfc-4e6a-ab9e-0f94b74ac148
locale: en-us
app_type: mobile apps, reactive web apps
platform-version: odc
figma:
audience:
  - Developer
  - Front-end developer
outsystems-tools:
  - odc studio
coverage-type:
  - remember
topic:
  - workflow-built-in-functions
isautopublish: true
---

# Using built-in functions in workflows

As in app development, you can use [built-in functions](../../reference/built-in-functions/intro.md) when creating workflows. During workflow implementation, you can apply expressions in various scenarios, including decision conditions, inputs for service actions, and parameters or messages for human activities.

The following table details the built-in functions available in ODC Studio for workflows.

| | |
| --- | --- |
| **Built-in function group** | **Available for workflows** |
| Math | Yes |
| Numeric | Yes |
| Text | Yes |
| Date and Time | Yes |
| Data Conversion | Partially<p>**NullObject()** and **ToObject()** are not available.</p> <p> The **object** data type is not supported for workflows. </p> |
| Format | Yes |
| Email | Yes |
| Organization | No |
| URL | No |
| Miscellaneous | Yes |
| Roles | Yes |
| Security | No |

## Related resources

* [Implement workflows](using-workflows.md)

* [Troubleshooting workflows](troubleshooting-workflows.md)

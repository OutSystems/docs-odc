---
summary: "REST API versioning in ODC: publish a major version next to the current one, deprecate the old one, and sunset it without breaking consumers."
tags:
  - Architecture
  - Best Practices
  - Lifecycle
  - REST
  - Web services
locale: en-us
guid: 6327323b-d1f5-4715-a32e-aaadc1727c94
app_type: mobile apps, reactive web apps
platform-version: odc
figma:
audience:
  - Architect
  - Developer
  - Tech lead
outsystems-tools:
  - odc studio
coverage-type:
  - understand
  - apply
  - evaluate
topic:
  - new-api-version
isautopublish: true
---

# API versioning strategy for exposed REST APIs

An exposed REST API is a contract between a producer and its consumers. As a producer, you don't control when consumers are deployed, but each change to the API reaches them as soon as you publish it. A change that existing consumers don't expect might break their integrations, and nothing on the producer side reports the failure.

The standard approach to changing an exposed REST API without breaking consumers has two parts. First, evolve the API with compatible changes, so that you don't need a second version.

Second, when a breaking change is unavoidable, publish the changed API as a separate major version that runs next to the current one. Then deprecate the current version, and sunset it after consumers migrate.

## Breaking and compatible changes {#breaking-changes}

A change is compatible when existing consumers keep working without modification. A change is breaking when a request or response that worked before stops working for an existing consumer.

The following table classifies common changes to an exposed REST API:

| Change | Type | Reason |
| --- | --- | --- |
| Add a method | Compatible | Existing consumers don't call it. |
| Add an optional input parameter | Compatible | Consumers that don't send the parameter get the default behavior. |
| Add a field to a response | Compatible | Consumers that ignore fields they don't recognize keep working. |
| Change the URL path of a method | Breaking | Consumers call the original path, which no longer exists. |
| Rename a method | Breaking | Consumers call the method by its original name or path, which no longer exists. |
| Add a mandatory input parameter, or make an optional one mandatory | Breaking | Existing requests don't send the parameter and fail validation. |
| Remove or rename an input parameter or a response field | Breaking | Consumers still send or read the original name. |
| Change the data type of a field | Breaking | Consumers parse the field as the original type, which causes parsing failures or silently wrong values. |
| Change the format of a value, such as a date format | Breaking | Consumers parse the value in the original format. |
| Change the default value of a parameter or field | Breaking | Consumers that rely on the default get different behavior without an error. |
| Change the authentication requirements | Breaking | Existing credentials or tokens no longer authorize the call. |

Adding a response field is compatible only when consumers tolerate fields that they don't recognize. This practice is known as the tolerant reader pattern, and API guidelines recommend it for clients. Before you rely on it, check how your known consumers parse responses.

## Prefer compatible changes {#prefer-compatible}

Every version is a separate contract that you document, secure, test, and maintain, and every consumer must plan a migration. Prefer a compatible change whenever one achieves your goal.

The following techniques avoid a breaking change:

* Add an optional parameter or a response field instead of changing an existing one.
* Add a method for the changed behavior, and leave the existing method unchanged.
* Keep a field that you replace, and add its replacement next to it. For example, keep `Name` and add `FirstName` and `LastName`.

Publish a separate major version only when no compatible change achieves your goal. Examples are removing a field, changing the type of a field, and changing the authentication requirements.

## Publish a major version {#major-version}

When a breaking change is unavoidable, publish it as the next major version of the API. This follows semantic versioning, where the major version number increases when a change is incompatible with the previous one. Compatible changes stay in the current major version.

The workflow has the following phases:

1. Release: publish the next major version, for example `v2`, with the breaking change. Keep the current version, `v1`, unchanged, so that its consumers aren't affected. Both versions run side by side.
1. Deprecate and migrate: announce the deprecation and the sunset date of `v1` to consumers, and record the deprecation in the API documentation. Consumers adopt `v2` when they're ready. Monitor how much traffic `v1` still receives, and help the consumers that haven't moved.
1. Sunset: consumers confirm that they migrated. Remove `v1` once the agreed sunset date has passed.

The following diagram shows which party performs each task in each phase of the workflow. The notes mark the phases, and each arrow between the parties is a handoff.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#FFFFFF","primaryTextColor": "#0A141E","primaryBorderColor": "#686E76","lineColor": "#686E76","messageFontSize": "14px","labelBoxBkgColor": "#686E76","labelTextColor": "#FFFFFF","noteBkgColor": "#F5F6FA","noteBorderColor": "#686E76","noteTextColor": "#0A141E"}, "themeCSS": "circle.sequenceNumber, rect.labelBox { fill: #686E76 !important; stroke: #686E76 !important; } text.sequenceNumber, text.labelText { fill: #FFFFFF !important; } g.note rect, rect.note { fill: #F5F6FA !important; stroke: #686E76 !important; } g.note text { fill: #0A141E !important; }"}}%%
sequenceDiagram
    autonumber
    participant P as API producer
    participant C as API consumers

    Note over P,C: Phase 1. Release
    P->>P: Publish v2 next to v1
    Note over C: Consumers keep calling v1

    Note over P,C: Phase 2. Deprecate and migrate
    P->>C: Announce the deprecation and sunset date of v1
    C->>C: Migrate to v2 on their own schedule
    P->>P: Monitor the usage of v1

    Note over P,C: Phase 3. Sunset
    C->>P: Confirm that they migrated
    P->>P: Sunset v1
```

### Name versions in the URL {#version-naming}

Include the major version in the URL path, for example `/v1/` and `/v2/`. A version in the path is visible in every request, log entry, and bookmark, and consumers select a version by changing the URL.

Other common mechanisms are a query parameter and a media type in a request header. Path versioning fits ODC, because the name of an exposed REST API is part of its URL. Put the major version in the name of the REST API, such as `ContactsV1` and `ContactsV2`, so that the URL contains it, as in `.../rest/ContactsV1/GetContact`.

Each REST API in an app needs its own name, so a name such as `v1` works only when the app exposes a single REST API. When an app exposes more than one, start each name with the resource that it covers, for example `ContactsV1` and `OrdersV1`.

In this article, `v1` and `v2` stand for the current and next major versions of an API, whatever you name its REST API.

Use only the major version, such as `v1` and not `v1.1`. Compatible changes ship inside the current major version, so the version in the URL changes only when the contract breaks.

### Share logic between versions {#share-logic}

Keep the business logic in one place and let each version map it to its own contract. For example, `v1` and `v2` call the same server action, and each version only converts the output to its own response structure. A bug fix in that action applies to both versions.

The following diagram shows how consumers of `v1` and `v2` reach the same server action through the REST API version that they use.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#FFFFFF","primaryTextColor": "#0A141E","primaryBorderColor": "#686E76","lineColor": "#686E76","secondaryColor": "#F5F6FA","clusterBkg": "#F5F6FA","clusterBorder": "#686E76"}, "flowchart": {"subGraphTitleMargin": {"top": 16, "bottom": 16}}}}%%
flowchart LR
    C1@{ icon: "mdi:account-group", label: "Consumers on v1" }
    C2@{ icon: "mdi:account-group", label: "Consumers on v2" }
    R1@{ icon: "mdi:web", label: "REST API v1" }
    R2@{ icon: "mdi:web", label: "REST API v2" }
    SA@{ icon: "mdi:server", label: "Shared server action" }

    C1 --> R1
    C2 --> R2
    R1 --> SA
    R2 --> SA
```

### Deprecate and sunset a version {#deprecate-sunset}

Sunsetting `v1` before consumers migrate recreates the breakage that a major version avoids. Keeping `v1` indefinitely means that you maintain two contracts. Agree on a sunset date with your consumers, and choose a period that fits their release cycles.

During the deprecation period, do the following:

* Announce the deprecation and the sunset date through the channels that your consumers use.
* Mark `v1` as deprecated in its API documentation, with the sunset date and a pointer to `v2`.
* Signal the deprecation in the responses of `v1` with the `Deprecation` and `Sunset` HTTP response headers, so that consumer tooling can detect it.
* Monitor the usage of `v1`, and contact the consumers that still call it before the sunset date.

The `Deprecation` header, defined in RFC 9745, carries the date when the version is or becomes deprecated. The `Sunset` header, defined in RFC 8594, carries the date when the version is likely to stop responding. The sunset date can't be earlier than the deprecation date. For example, the following response headers announce that `v1` is deprecated on June 30, 2027, and sunsets on December 31, 2027:

```http
Deprecation: @1814399999
Sunset: Fri, 31 Dec 2027 23:59:59 GMT
```

To add these headers to the responses of an exposed REST API in ODC, use the [Response_AddHeader](../../reference/libraries/http.md#response_addheader) action of the HTTP library. Refer to [Deprecate the previous version in ODC](#deprecate-odc) for the steps.

## Example: remove a field from a response {#example}

In this example, the `ContactsAPI` app exposes the REST API `ContactsV1`, with a `GetContact` method that returns a contact with its `BirthDate`. You decide to stop exposing birth dates, to reduce the personal data that the API shares. Removing a field is a breaking change, and no compatible change achieves the goal. Consumers that read `BirthDate` stop working if you change `ContactsV1`.

The `GetContact` method of `ContactsV1` returns the following response:

```json
{
    "Id": 5,
    "Name": "Ana Silva",
    "BirthDate": "1990-04-12"
}
```

The `GetContact` method of `ContactsV2` returns the following response:

```json
{
    "Id": 5,
    "Name": "Ana Silva"
}
```

Both versions are available at the same time:

| Version | Endpoint |
| --- | --- |
| `v1` | `GET https://example.com/ContactsAPI/rest/ContactsV1/GetContact?Id=5` |
| `v2` | `GET https://example.com/ContactsAPI/rest/ContactsV2/GetContact?Id=5` |

### Publish a major version in ODC {#version-odc}

To publish the `ContactsV2` REST API from the `ContactsAPI` app in ODC Studio, do the following:

1. In the **Logic** tab, open the **Integrations** folder, right-click **REST**, and select **Expose REST API...**.
1. Set the name of the REST API to `ContactsV2`.
1. Right-click the `ContactsV2` REST API and select **Add REST API Method**.
1. Name the method `GetContact`, and set **HTTP Method** to `GET`.
1. Add an input parameter named `Id`, with the same data type as the `Id` input parameter of the `GetContact` method of `ContactsV1`, and set its **Receive In** property to `URL`.
1. Create an output structure that has the `Id` and `Name` attributes, and use it as the output of the method.
1. In the method flow, call the same server action that `ContactsV1` calls to get the contact, and map the result to the output structure of `ContactsV2`. Don't map `BirthDate`.
1. Publish the app.

`ContactsV1` keeps returning `BirthDate`, and `ContactsV2` doesn't. Each consumer moves to `ContactsV2`, adjusts its logic, and publishes when it's ready.

### Deprecate the previous version in ODC {#deprecate-odc}

To deprecate `ContactsV1` after you publish `ContactsV2`, do the following:

1. In ODC Studio, open each method of the `ContactsV1` REST API.
1. In the **Description** property, add a deprecation notice that gives the sunset date and points to `ContactsV2`.
1. In **Manage Dependencies...**, add the `Response_AddHeader` action of the HTTP library.
1. In the flow of each `ContactsV1` method, before the end node, call `Response_AddHeader`. Set `Name` to `"Deprecation"` and `Value` to `"@1814399999"`.
1. Below that call, call `Response_AddHeader` again. Set `Name` to `"Sunset"` and `Value` to `"Fri, 31 Dec 2027 23:59:59 GMT"`.
1. Publish the app.

Replace the example dates with the dates of your own deprecation and sunset. ODC adds the description to the generated documentation of the `ContactsV1` REST API, and each response of `ContactsV1` carries the deprecation headers. When no consumer calls `ContactsV1` and the sunset date has passed, remove the `ContactsV1` REST API from the app and publish the app.

## Exceptions {#exceptions}

<div class="info" markdown="1">

A major version is the default for a breaking change that reaches consumers that you don't control. If you control every consumer, you can change them together with the API in a coordinated release, without a second version.

Choose the coordinated release only when you know every consumer of the API and you can release them at the same time as the API.

</div>

## Related resources {#related-resources}

For more information about the tasks in the example, refer to the following pages:

* [Expose a REST API](expose-a-rest-api.md)
* [Document an exposed REST API](document-an-exposed-rest-api.md)
* [Consume a REST API](../consume_rest/consume-a-rest-api.md)

For more information about adding headers to a response, refer to [HTTP](../../reference/libraries/http.md).

For more information about changes to reused elements, such as service actions, refer to [Handle changes in exposed functionality](../../building-apps/reuse/handle-changes.md).

---
summary: OutSystems Developer Cloud (ODC) Knowledge base API v1 reference for creating knowledge bases and managing the files in their data sources.
locale: en-us
guid: 824c54be-5a72-4cdd-852c-a65f71993401
app_type: mobile apps, reactive web apps
platform-version: odc
content-type:
  - reference
audience:
  - Developer
  - Platform administrator
coverage-type:
  - remember
topic:
  - kb-stage-isolation
  - manage-kb-with-api
figma:
api-render: true
tags:
  - AI
  - Asynchronous Processes
  - Authentication
  - Authorization
  - Indexes
  - Pagination
  - REST
outsystems-tools:
  - odc portal
isautopublish: true
---

# Knowledge base API

Use the Knowledge base API to create, update, and delete knowledge bases, and to upload, retrieve, and delete the files that each knowledge base indexes.

A knowledge base is a curated set of documents that agents and apps search to ground their answers. The API automates tasks that you also perform in the ODC Portal, such as creating a knowledge base and uploading files. The API accepts REST requests from any client, including scripts, CI/CD pipelines, ODC apps, and agents.

The API manages knowledge bases and their files. To search the indexed content, apps and agents use the `SearchKB<KnowledgeBaseName>` server action that the platform generates for each knowledge base. For more information, refer to [Knowledge bases in ODC](../../building-apps/build-ai-powered-apps/knowledge-base/knowledge-bases-overview.md).

## Resources and stages

The API works with three resources, and each resource has an identifier in the request path. The following table shows what each resource is and whether its content is shared by all stages or separate in each stage.

| Resource | Description | Scope |
| --- | --- | --- |
| Knowledge base | A named collection of documents, with a description. | Shared by all stages |
| Data source | The definition of how the platform ingests files into a knowledge base, including its type and its chunking configuration. | Shared by all stages |
| File | A document that you upload to a data source. The platform splits the file into chunks and indexes them for search. | Separate in each stage |

The chunking configuration applies to all stages, and you can't change it after you create the knowledge base. For the available chunk methods, refer to [Chunk methods in ODC](../../building-apps/build-ai-powered-apps/semantic-search/chunk-methods.md).

A stage in ODC is an environment in the API. Operations on files take an `environmentKey` parameter, which accepts the stage label, the environment ID, or the environment key. Each stage holds its own files, so upload a document to every stage where apps or agents search it.

## Authentication and permissions

Every request needs an access token from an API client. To get a token, refer to [Get access token](public-rest-apis/authentication/get-access-token.md).

The base URL of the API is `https://ODC_PORTAL_DOMAIN/api/knowledge-base/v1`. Replace `ODC_PORTAL_DOMAIN` with the domain of your organization.

Add the header `Authorization: Bearer ACCESS_TOKEN` to every request. Replace `ACCESS_TOKEN` with the access token.

Assign the API client the permission that matches the operations that you call:

* **Configuration management > View configurations**: Required by the `GET` operations.
* **Configuration management > Edit asset configurations**: Required by the `POST`, `PATCH`, and `DELETE` operations.

For more information about assigning permissions, refer to [Edit permissions of API client](public-rest-apis/authentication/create-api-client.md#edit-permissions-of-api-client).

## Workflow for adding documents to a knowledge base

To make documents available for search, call the API in the following order:

1. Create the knowledge base with `POST /knowledge-bases`. The request body has a name, a description, and at least one data source with its type and chunking configuration. The response returns the knowledge base ID and the ID of each data source.
1. Check the knowledge base with `GET /knowledge-bases/{knowledgeBaseId}` until its status is `Ready`.
1. Upload each file with `POST /knowledge-bases/{knowledgeBaseId}/data-sources/{dataSourceId}/environments/{environmentKey}/file/upload`, once for each stage where you search the knowledge base. Send the raw file bytes as the request body, and describe the file with `filename`, `sizeBytes`, and `contentType` in the `X-File-Metadata` header, in separate headers, or in query parameters.
1. Poll the file with `GET /knowledge-bases/{knowledgeBaseId}/data-sources/{dataSourceId}/files/{fileId}` and the same `environmentKey` until its status is `Indexed`. If indexing fails, the response includes `failureCode` and `failureMessage`.

## Asynchronous operations and file statuses

The following operations return before the platform finishes the work. The platform completes the work in the background, and you poll the resource to follow its progress:

* **Upload a file**: Returns `201` with the file ID and the status `Indexing`. The `Location` header holds the URL to poll.
* **Retry indexing of a file**: Moves a file whose indexing failed back to `Indexing`. A file whose upload failed must be uploaded again.
* **Delete a file**: Removes the file and its indexed content. Poll the file until it returns `404`.
* **Delete a knowledge base**: Removes the knowledge base. Poll the URL in the `Location` header while the deletion is in progress. The operation returns `409` while an app still uses the knowledge base.

A file has one of the following statuses: `Uploading`, `Uploaded`, `Indexing`, `Indexed`, `UploadError`, `IndexingError`, or `Deleting`. A file is searchable when its status is `Indexed`.

## Paging and filtering list results

List knowledge bases and list files return one page of results in a `results` array and a `page` object. The default page size is 20. Use `limit` and `offset` to move through the pages, and read `nextPageOffset` in the `page` object for the offset of the next page.

List knowledge bases filters by `name`, an exact and case-insensitive match, or by `nameContains`, and sorts by `name` or `updatedOn`. List files filters by `name` and `fileStatus`, and sorts by `filename`, `sizeBytes`, or `uploadedOn`.

## Limits and error responses

The API enforces request-rate and content limits, and every error response has the same structure:

* **Request rate**: Read requests and write requests have separate limits for each tenant. A request over the limit returns `429`. For the values, refer to [Rate limits for the APIs](public-rest-apis/rate-limiting.md).
* **Content**: An upload returns `413` when the file is larger than the upload limit, `400` when the file format isn't supported, and `429` when the data source file limit or the tenant document or storage limit is reached. Creating a knowledge base returns `429` when the tenant reaches its knowledge base limit. For the limits, refer to [Semantic search and knowledge bases in OutSystems system requirements for ODC](../../getting-started/system-requirements.md#semantic-search-and-knowledge-bases).
* **Access**: `401` means that the access token is missing or rejected. `403` means that the API client lacks the permission or that the tenant isn't entitled to knowledge bases. Creating a knowledge base also returns `403` with the error code `OS-AIAP-40304` when the region doesn't support knowledge bases.
* **Error body**: Error responses use the problem details structure. The `errorCode` and `traceId` fields identify the error for OutSystems Support, so include both when you report an error.

## Endpoint reference

The following reference lists the endpoints of the Knowledge base API, with the parameters, request bodies, and responses of each endpoint.

<style>
#b3-b4-b1-InjectHTMLWrapper {height: auto!important}
.image-zoom div div{height: auto!important}
rapi-doc::part(section-overview-title) {display: none}
</style>

<rapi-doc spec-url = 'resources/knowledge-base-api-v1.json'  theme = 'light' nav-bg-color = '#fff' show-header = 'false'  show-info = 'true'  allow-authentication ='false'  allow-server-selection = 'true' default-api-server = 'https://{odc-portal-domain}/api/knowledge-base/v1'  allow-api-list-style-selection ='false' render-style = 'view' layout = 'column' show-method-in-nav-bar = 'as-plain-text' use-path-in-nav-bar = 'true' allow-spec-file-download = 'true' show-side-nav = 'true' allow-try='false' regular-font = 'NotoSans' primary-color = '#242320' bg-color = '#fff' text-color = '#4D4D49' mono-font = 'monospace' allow-schema-description-expand-toggle = 'false' schema-style = 'tree' schema-description-expanded = 'true' default-schema-tab = 'schema'>
</rapi-doc>

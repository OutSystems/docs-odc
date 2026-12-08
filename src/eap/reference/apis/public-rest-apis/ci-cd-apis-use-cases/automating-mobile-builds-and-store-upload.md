---
guid: 4dae4042-c9fe-4c2f-af4f-9939ca189df8
locale: en-us
summary: "OutSystems Developer Cloud (ODC) native mobile builds API starts iOS and Android builds, tracks progress, and uploads packages through CI/CD."
figma:
coverage-type:
  - apply
topic:
  - native-mobile-build-api
  - upload-to-stores-api
app_type: mobile apps
platform-version: odc
audience:
  - Architect
  - Developer
  - Platform administrator
  - Tech lead
tags:
  - Android
  - Asynchronous Processes
  - CI/CD
  - iOS
  - Mobile app
  - Monitoring
  - REST
outsystems-tools:
  - odc portal
helpids:
isautopublish: true
---

# Automating mobile builds and uploading to app stores

This article explains how to use OutSystems APIs to automate these steps in a CI/CD pipeline:

* Start iOS and Android mobile app package builds in ODC.

* Monitor the builds until they finish, then download the mobile app packages and build logs.

* Configure the App Store Connect and Google Play credentials for your app.

* Upload the mobile app packages to App Store Connect and Google Play, and monitor each upload until it finishes.

A **mobile app package** is the iOS IPA or Android AAB/APK file that you upload to an app store. The API refers to the operation that generates it as a **native build**.

<div class="info" markdown="1">

This article automates the mobile app package creation and store upload processes through CI/CD workflows. For an overview of how to manually create a package from the ODC Portal with its platform-specific configuration requirements, refer to [Create a mobile app package](../../../../building-apps/mobile/creating-mobile-package.md). To upload a package from the ODC Portal, refer to [Upload a mobile package to a store](../../../../building-apps/mobile/app-store-submission/submit-mobile-package-to-store.md).

</div>

<div class="info" markdown="1">

This article uses endpoints under `/api/native-mobile-builds/v1/`.

ODC also provides a different **Build Operations** API under `/api/builds/v1/build-operations`, which creates asset builds for deployment. This article uses that API only to obtain the `buildKey` and `revision` required to start native mobile builds.

</div>

## Prerequisites

Before you start, ensure that you have:

* [Generated an access token](../authentication/get-access-token.md) from an API client with one or more of these [permissions](../authentication/create-api-client.md#edit-permissions-of-api-client), depending on the endpoints you call:

    * [Configuration management > View configurations](../../native-mobile-builds-api-v1.md#get-/environments/-environmentKey-/applications/-applicationKey-/configurations/ios) to call the `GET` configuration endpoints.

    * [Configuration management > Edit asset configurations](../../native-mobile-builds-api-v1.md#patch-/environments/-environmentKey-/applications/-applicationKey-/configurations/ios) to call the `PATCH` configuration endpoints, including the store credentials endpoints.

    * [Release management > Deploy assets](../../native-mobile-builds-api-v1.md#post-/build-operations) to call the `POST /build-operations` endpoint.

    * [Release management > Upload to stores](../../native-mobile-builds-api-v1.md#post-/store-operations) to call the `POST /store-operations` endpoint.

    * [Stage > View stage](../../native-mobile-builds-api-v1.md#get-/build-operations/-operationKey-) to list and monitor build operations and store operations.

    Include the access token in the `Authorization` header as `Bearer ACCESS_TOKEN`.

* The `environmentKey` and `applicationKey` for the app you want to build.

* The `buildKey` and `revision` for the app revision you want to package.

    For more information about retrieving the build key and revision, refer to [Selecting the revision and build of your asset](select-revision-build.md).

* A finished build operation that produced a signed mobile app package. For the build type that each store requires, refer to the prerequisites in [Upload a mobile package to iOS App Store Connect](../../../../building-apps/mobile/app-store-submission/submit-package-to-app-store-connect.md#prerequisites) and [Upload a mobile package to Google Play](../../../../building-apps/mobile/app-store-submission/submit-package-to-google-play.md#prerequisites).

* The credentials for each store you upload to:

    * For App Store Connect, an API key (`.p8` file), its key ID, and its issuer ID.

    * For Google Play, the JSON key of a Google Cloud service account that has access to the Google Play Developer API.

    For the account setup that Apple and Google require before you upload, refer to the [prerequisites for uploading a mobile package to a store](../../../../building-apps/mobile/app-store-submission/submit-mobile-package-to-store.md#prerequisites).

## Configure mobile app package settings

Mobile app package builds depend on platform-specific configurations, such as the app identifier and signing assets.

To review or update mobile build configurations, use these endpoints:

* iOS configuration:

    * `GET /api/native-mobile-builds/v1/environments/{environmentKey}/applications/{applicationKey}/configurations/ios`

    * `PATCH /api/native-mobile-builds/v1/environments/{environmentKey}/applications/{applicationKey}/configurations/ios`

* Android configuration:

    * `GET /api/native-mobile-builds/v1/environments/{environmentKey}/applications/{applicationKey}/configurations/android`

    * `PATCH /api/native-mobile-builds/v1/environments/{environmentKey}/applications/{applicationKey}/configurations/android`

Review available native builder versions (MABS versions) by calling `GET /api/native-mobile-builds/v1/native-builder-versions`.

To upload signing assets, encode the signing files as base64 and set them in the PATCH request body:

* For iOS, base64-encode the certificate file and provisioning profile file, then set them as `certificate.value` and `provisioningProfile.value`.

* For Android, base64-encode the keystore file, then set it as `keystore.value`.

For example, to update iOS signing assets, build type, app identifier, native builder version, and mobile framework:

```json
{
  "certificate": { "value": "CERTIFICATE_BASE64" },
  "certificateName": { "value": "my-certificate.p12" },
  "certificatePassword": { "value": "CERTIFICATE_PASSWORD" },
  "provisioningProfile": { "value": "PROVISIONING_PROFILE_BASE64" },
  "provisioningProfileName": { "value": "my-profile.mobileprovision" },
  "appIdentifier": { "value": "com.example.myapp" },
  "buildType": { "value": "Development" },
  "mabsVersion": { "value": "12.0" },
  "mobileFramework": { "value": "Capacitor" }
}
```

For example, to update Android signing assets, build type, app identifier, native builder version, and mobile framework:

```json
{
  "keystore": { "value": "KEYSTORE_BASE64" },
  "keystoreName": { "value": "my-keystore.jks" },
  "keystorePassword": { "value": "KEYSTORE_PASSWORD" },
  "alias": { "value": "KEY_ALIAS" },
  "aliasPassword": { "value": "ALIAS_PASSWORD" },
  "appIdentifier": { "value": "com.example.myapp" },
  "buildType": { "value": "Bundle" },
  "mabsVersion": { "value": "12.0" },
  "mobileFramework": { "value": "Capacitor" }
}
```

<div class="info" markdown="1">

Signing assets (such as iOS certificates and provisioning profiles, or Android keystores) are secrets. Treat them as sensitive data and store them in a secure secret store in your CI/CD system.

Not all build types require you to upload signing assets. For example, iOS **Simulator** builds don’t require a certificate or provisioning profile. For more information, refer to [Mobile app build types](../../../../building-apps/mobile/mobile-build-types.md).

</div>

## Start mobile app package builds for iOS and Android

Mobile app package builds run as asynchronous operations.

To select version values for the next build, use:

`POST /api/native-mobile-builds/v1/build-operations/version-suggestions`

This endpoint returns a suggested `mobileVersionNumber` and `mobileVersionCode` for iOS, Android, or both platforms.

To validate whether a new mobile app package build is needed for a given platform, use:

`POST /api/native-mobile-builds/v1/build-operations/native-build-validation`

The response includes a `platformResults` object. Check `platformResults.Android` and `platformResults.iOS` for the platforms you want to build. For example:

```json
{
  "platformResults": {
    "Android": "NativeBuildNeeded",
    "iOS": "NativeBuildNotNeeded"
  }
}
```

* `NativeBuildNeeded`: Start a build for that platform.

* `NativeBuildNotNeeded`: Skip starting a build for that platform.

* `MissingConfiguration`: Update the platform configuration, then run the validation again.

To start a mobile app package build, use:

`POST /api/native-mobile-builds/v1/build-operations`

The request body includes the app revision (`buildKey` and `revision`), the target platform, and the stage context (`environmentKey` and `applicationKey`).

Example request body for iOS:

```json
{
  "buildKey": "b111b111-1bb1-1bb1-111b-b1111b1b1b11",
  "revision": 12,
  "mobileVersionNumber": "1.2.0",
  "mobileVersionCode": 120,
  "mobilePlatform": "iOS",
  "environmentKey": "1ee11e11-1111-1111-e1ee-1e111e11eee1",
  "applicationKey": "a111a111-1aa1-1aa1-111a-a1111a1a1a11"
}
```

Example request body for Android:

```json
{
  "buildKey": "b111b111-1bb1-1bb1-111b-b1111b1b1b11",
  "revision": 12,
  "mobileVersionNumber": "1.2.0",
  "mobileVersionCode": 120,
  "mobilePlatform": "Android",
  "environmentKey": "1ee11e11-1111-1111-e1ee-1e111e11eee1",
  "applicationKey": "a111a111-1aa1-1aa1-111a-a1111a1a1a11"
}
```

When the request succeeds, the response returns `key`. Use that value as the `{operationKey}` in the monitor endpoints to track the build and retrieve download URLs.

## Monitor the build and retrieve downloads

To monitor a build operation, use the `operationKey` returned as `key` when you start the build:

`GET /api/native-mobile-builds/v1/build-operations/{operationKey}?environmentKey={environmentKey}&applicationKey={applicationKey}`

The `status` field shows the current state. When the status is `Finished`, the response includes download URLs such as:

* `appBinaryDownloadUrl` (the mobile app package file, such as IPA or AAB).

* `mobileBuildLogUrl` (build logs).

* `appSourceDownloadUrl` (source bundle, when available).

* `appDeploymentFileDownloadUrl` (deployment file for installing the iOS app package on a device).

To retrieve progress messages during the build, use:

`GET /api/native-mobile-builds/v1/build-operations/{operationKey}/log-messages?environmentKey={environmentKey}&applicationKey={applicationKey}&limit={limit}&offset={offset}`

<div class="info" markdown="1">

The build operation endpoints have a rate limit of 100 requests per minute. Use a polling interval that stays under this limit.

</div>

If the operation finishes with an error, retrieve the build logs and progress messages. Fix the underlying issue (often a missing or invalid configuration) and start a new build.

## Configure store credentials {#store-credentials}

To upload mobile app packages for an app, configure the credentials of each store once. ODC reuses them for every upload of that app.

To set the App Store Connect credentials, use:

`PATCH /api/native-mobile-builds/v1/environments/{environmentKey}/applications/{applicationKey}/configurations/app-store`

Example request body:

```json
{
  "ascPrivateKey": {
    "value": "ASC_PRIVATE_KEY_BASE64",
    "metadata": [{ "key": "name", "value": "ASC_PRIVATE_KEY_FILE_NAME" }]
  },
  "ascKeyId": { "value": "ASC_KEY_ID" },
  "ascIssuerId": { "value": "ASC_ISSUER_ID" }
}
```

Replace the following:

* `ASC_PRIVATE_KEY_BASE64`: The Base64-encoded content of the App Store Connect API private key file (`.p8`).

* `ASC_PRIVATE_KEY_FILE_NAME`: The name of the private key file, such as `AuthKey_ABC123.p8`.

* `ASC_KEY_ID`: The key ID that Apple generated for the API key.

* `ASC_ISSUER_ID`: The issuer ID of your App Store Connect account.

To set the Google Play credentials, use:

`PATCH /api/native-mobile-builds/v1/environments/{environmentKey}/applications/{applicationKey}/configurations/play-store`

Example request body:

```json
{
  "playServiceAccountJson": {
    "value": "SERVICE_ACCOUNT_JSON_BASE64",
    "metadata": [{ "key": "name", "value": "SERVICE_ACCOUNT_FILE_NAME" }]
  }
}
```

Replace the following:

* `SERVICE_ACCOUNT_JSON_BASE64`: The Base64-encoded content of the JSON key file of the Google Cloud service account that has access to the Google Play Developer API.

* `SERVICE_ACCOUNT_FILE_NAME`: The name of the JSON key file, such as `service-account.json`.

When you upload a file, the field must include a `metadata` entry with the key `name` and the file name as the value. Without it, the request fails with status code `400`. The `ascKeyId` and `ascIssuerId` fields don't need `metadata`, and neither does removing a credential.

Fields that you omit stay unchanged. To remove a credential, set its field to `null`.

To check which credentials are configured, call `GET` on the same endpoints. The responses never include secret values.

<div class="info" markdown="1">

Store credentials are secrets. Store them in a secure secret store in your CI/CD system.

</div>

## Upload the mobile app packages to the app stores

After a build operation finishes, start a store operation to upload its mobile app package to App Store Connect or Google Play. Store operations run asynchronously.

To start a store operation, use:

`POST /api/native-mobile-builds/v1/store-operations`

The request body identifies the build to upload and the stage context. Use the `key` that the build operation returned as the `buildOperationKey`.

Example request body:

```json
{
  "buildOperationKey": "c222c222-2cc2-2cc2-222c-c2222c2c2c22",
  "environmentKey": "1ee11e11-1111-1111-e1ee-1e111e11eee1",
  "applicationKey": "a111a111-1aa1-1aa1-111a-a1111a1a1a11"
}
```

The request doesn't include a platform. The response reports the `platform` of the build.

When the request succeeds, the response has the status code `202` and includes `storeOperationKey`. Use that value as the `{storeOperationKey}` in the monitor endpoints.

The request fails with status code `409` in any of these cases:

* The build has no signed mobile app package yet, or ODC already deleted the package.

* No store configuration exists for the platform of the build.

* An upload of the same build is already in progress.

The request fails with status code `403` if the API client doesn't have the **Upload to stores** permission.

<div class="warning" markdown="1">

Upload only mobile app packages built in your production environment to the app stores.

</div>

## Monitor the store upload {#monitor-upload}

To track an upload, use the `storeOperationKey` that the request returned:

`GET /api/native-mobile-builds/v1/store-operations/{storeOperationKey}`

The `status` field is one of `Pending`, `Validating`, `Uploading`, `Uploaded`, or `Failed`. Poll the endpoint until the status is `Uploaded` or `Failed`. The response also includes the following fields:

* `startedDateTime`, `finishedDateTime`, and `estimatedFinishDateTime`.

* `appIdentifier`, `mobileVersionNumber`, and `mobileVersionCode` of the uploaded build.

* `storeUploadLogUrl`, a time-limited URL to download the full upload log. The value is `null` until the upload job writes its log.

To retrieve the progress messages of an upload, oldest first, use:

`GET /api/native-mobile-builds/v1/store-operations/{storeOperationKey}/log-messages?limit={limit}&offset={offset}`

To list store operations, newest first, use `GET /api/native-mobile-builds/v1/store-operations`. You can filter the list by `applicationKey`, `environmentKey`, `buildOperationKey`, `platform`, and `status`.

If the status is `Failed`, download the log from `storeUploadLogUrl`, fix the issue, and start a new store operation for the same build. Each attempt keeps its own progress messages.

When the status is `Uploaded`, App Store Connect makes the build available in TestFlight, and Google Play makes it available in the **Internal testing** track. Store listing details, review submission, and release stay in the store console.

## Related resources

Use these resources to learn more about authentication, CI/CD prerequisites, and uploading mobile app packages to the app stores:

### OutSystems APIs

* [Configure API access using an API client](../authentication/create-api-client.md)

* [Get access token](../authentication/get-access-token.md)

* [Selecting the revision and build of your asset](select-revision-build.md)

* [Deploying your asset to the target stage](deploy-asset.md)

* [Native mobile build API](../../native-mobile-builds-api-v1.md)

### Upload tools from the app stores

* [Upload builds to App Store Connect](https://developer.apple.com/help/app-store-connect/manage-builds/upload-builds/)

* [Google Play Developer API](https://developers.google.com/android-publisher)

* [Fastlane pilot action](https://docs.fastlane.tools/actions/pilot/)

* [Fastlane supply action](https://docs.fastlane.tools/actions/supply/)

### Mobile app packages

* [Create a mobile app package](../../../../building-apps/mobile/creating-mobile-package.md) - Learn about package creation requirements, signing assets, and build types

* [Upload a mobile package to a store](../../../../building-apps/mobile/app-store-submission/submit-mobile-package-to-store.md) - Learn about the store prerequisites and how to upload from the ODC Portal

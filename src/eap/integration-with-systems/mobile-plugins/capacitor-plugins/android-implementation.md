---
guid: 4e24c9ec-1d93-42e6-9655-4609a585b73e
locale: en-us
summary: Implement Android-specific functionality for Capacitor plugins in ODC mobile apps, including methods written in Kotlin or Java, such as barcode scanning.
figma:
coverage-type:
  - apply
  - understand
topic:
  - android-plugin-implementation
app_type: mobile apps
platform-version: odc
audience:
  - Developer
tags:
  - Android
  - Capacitor
  - Java
  - Mobile app
  - Native App
  - Plugins
outsystems-tools:
  - none
helpids:
isautopublish: true
---
# Android native implementation

This article covers the Android native implementation for Capacitor plugins in ODC mobile apps. It is intended for mobile plugin developers who want to implement Android-specific functionality when [building Capacitor plugins](build-capacitor-plugin.md) from scratch. For an overview of the Capacitor plugin structure, refer to [Capacitor plugin architecture](capacitor-plugin-architecture.md).

For detailed information about how to build the Android layer of your Capacitor plugin, refer to the [Capacitor Android Plugin Guide](https://capacitorjs.com/docs/plugins/android).

## Prerequisites

To implement Android native functionality for your Capacitor plugin, ensure you have:

* Node.js 24 and npm 11 installed
* Basic knowledge of TypeScript/JavaScript for the web layer
* Native Android development experience:  Kotlin, Java
* Understanding of Capacitor plugin development

## Capacitor 9 and MABS 13 {#capacitor-9-mabs-13}

MABS 13 builds Capacitor apps with Capacitor 9. For the Android changes that affect plugins, refer to the [breaking changes in the MABS 13 release notes](https://success.outsystems.com/support/release_notes/mobile_apps_build_service_versions/mabs_13_release_notes/#breaking-changes). For the APIs that Capacitor 9 removed, refer to [Updating plugins to 9.0](https://capacitorjs.com/docs/updating/plugins/9-0) in the Capacitor documentation.

MABS 13 also optimizes Android release builds with R8 by default. If native code in your plugin is reached by name, add keep rules to your plugin with `consumerProguardFiles`. For more information, refer to [When you need keep rules](../../../building-apps/mobile/optimize-android-code-r8.md#keep-rules-needed).

## Implement the Android plugin

The `android` directory contains the Android native code as an Android project with its own `build.gradle` and `AndroidManifest.xml` files. This directory includes the Android "bridge" - Kotlin or Java source files where plugin methods are implemented.

For the [Barcode Plugin](https://github.com/ionic-team/capacitor-barcode-scanner/tree/main/plugin), the main file is `OSBarcodePlugin.kt` with the `scanBarcode` method. Plugin methods called from the web layer are marked with the `@PluginMethod` annotation and receive a `PluginCall` parameter.

```kotlin
   @PluginMethod
    fun scanBarcode(call: PluginCall) {
        val hint = call.getInt("hint")
        val scanInstructions = call.getString("scanInstructions")
   // omitting other fields

        val parameters = OSBARCScanParameters(
                scanInstructions = scanInstructions,
                ... // omitting other fields
        )

        val scanIntent = Intent(activity, OSBARCScannerActivity::class.java)
                .putExtra("SCAN_PARAMETERS", parameters)

        startActivityForResult(call, scanIntent, "handleScanResult")
    }
```

For detailed information about troubleshooting, refer to [Troubleshooting Android issues](https://capacitorjs.com/docs/android/troubleshooting).

## Next steps

After building the Android native implementation, follow these steps:

1. [Develop the TypeScript interface layer](setup-and-implementation.md#develop-the-typescript-interface-layer-typescript-layer)
  
1. [Publish the plugin](https://capacitorjs.com/docs/plugins/workflow#publishing)
  
1. [Integrate the plugin into an ODC app](integrate-plugin-in-app.md)

## Related resources

For background on the plugin structure, refer to:

* [Capacitor plugin architecture](capacitor-plugin-architecture.md)

Explore these resources from the official Capacitor documentation to learn more about plugin development:

* [Capacitor Android Plugin Guide](https://capacitorjs.com/docs/plugins/android)

* [Plugin tutorial](https://capacitorjs.com/docs/plugins/tutorial/introduction)

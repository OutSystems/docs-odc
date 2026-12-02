---
summary: ODC extensibility configurations universal JSON schema supports Capacitor and Cordova, with MABS version requirements for mobile app customization.
tags:
  - Capacitor
  - Cordova
  - Extensions
  - Libraries
  - Mobile app
  - Native App
  - Plugins
locale: en-us
guid: 941e56cf-aacf-43bf-9d1c-f131565036e6
app_type: mobile apps
figma: https://www.figma.com/design/6G4tyYswfWPn5uJPDlBpvp/Building-apps?node-id=8221-2
platform-version: odc
audience:
  - Developer
  - Front-end developer
outsystems-tools:
  - odc studio
  - odc portal
coverage-type:
  - apply
  - remember
  - understand
topic:
  - customize-mobile-apps
helpids: 30664
isautopublish: true
---

# Universal extensibility configurations JSON schema

With the introduction of the modern [Capacitor](https://capacitorjs.com/docs) framework the extensibility configurations support both Capacitor and Cordova frameworks and are managed through two distinct JSON files.

* [App extensibility configurations JSON file](extensibility-configurations/extensibility-app-reference.md)

* [Library extensibility configurations JSON file](extensibility-configurations/extensibility-lib-reference.md)

OutSystems recommends adopting the universal schema because of the following benefits:

* Provides better modularity and maintainability by separating app and library configurations

* Enables structured and repeatable modifications/customizations using [build actions](build-actions.md) that are available within the app and library extensibility schema.

* Supports auto-complete and syntactical validation for preferences and values.

This screenshot illustrates auto-complete support for JSON while configuring your apps through **Extensibility**.

![Screenshot showing auto-complete support for JSON configuration in OutSystems Developer Cloud.](images/extensibility-auto-complete-odcs.png "Auto-complete Support for JSON Configuration")

The [Cordova-based extensibility configuration schema](legacy-extensibility-configuration.md) doesn't have separate app and library contexts and doesn't support build actions.

<div class="warning" markdown="1">

The Cordova-based schema is supported but deprecated. OutSystems recommends [migrating to the universal schema](migrate-cordova-schema.md).

</div>

## Schema requirements by MABS version {#schema-mabs-versions}

OutSystems recommends the universal schema for both Cordova and Capacitor apps. The schema that you can use depends on your MABS version and on the mobile framework of your app:

* **MABS 12 or later:** For Capacitor apps, you must use the universal schema. For Cordova apps, you can use either the universal schema or the Cordova-based schema. If the Cordova app includes both schemas, the universal schema takes precedence and the Cordova-based schema is ignored.

* **MABS 11.2 to 11.x:** For Cordova apps, you can use either the universal schema or the Cordova-based schema, but you can only use one of them in your app. If the app includes both schemas, the universal schema takes precedence and the Cordova-based schema is ignored.

* **MABS 11.1 or earlier:** You must use only the Cordova-based schema. The universal schema isn't supported in these versions.

If a Capacitor app or any of its libraries uses only the Cordova-based schema, the build fails with an error. For detailed information, refer to [Troubleshooting errors](extensibility-configurations/troubleshooting-errors.md).

## App extensibility configurations JSON schema

[App configuration](extensibility-configurations/extensibility-app-reference.md) is defined at the mobile app level. You use it to customize the final mobile app package, setting properties like the display name, orientation, app-wide permissions, and splash screen. This is the primary configuration you edit when building your app.

For detailed information about app configurations use cases, refer to [Using extensibility configuration JSON schema](extensibility-configurations-use-cases.md).

## Library extensibility configurations JSON schema

[Library (or plugin) configuration](extensibility-configurations/extensibility-lib-reference.md) is defined within a library module. You use it to define the native plugin that the library wraps. In library configuration, you can specify the plugin source, such as npm, its required variables, and the specific permissions the plugin needs to function. You edit this configuration file when creating or wrapping a mobile plugin.

For detailed information about library configurations use cases, refer to [Using extensibility configuration JSON schema](extensibility-configurations-use-cases.md).

## Related resources

Explore these resources to learn more about configuring your app using universal extensibility configurations:

* [App extensibility configuration JSON schema](extensibility-configurations/extensibility-app-reference.md)

* [Library (plugin) extensibility configuration JSON schema](extensibility-configurations/extensibility-lib-reference.md)

* [Using extensibility configurations](extensibility-configurations-use-cases.md)

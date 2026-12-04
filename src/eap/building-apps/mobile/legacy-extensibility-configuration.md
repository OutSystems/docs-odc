---
guid: b48cee0f-0009-4515-9e87-673ba40db110
locale: en-us
summary: Cordova-based extensibility configuration JSON schema for OutSystems Developer Cloud (ODC) mobile apps, covering plugins, preferences, and resources.
figma:
coverage-type:
  - remember
  - understand
  - apply
topic:
  - app-extensibility-use-cases
app_type: mobile apps
platform-version: odc
audience:
  - Developer
tags:
  - Android
  - Cordova
  - Extensions
  - iOS
  - Mobile app
  - Native App
  - Plugins
outsystems-tools:
  - odc studio
helpids:
isautopublish: true
---
# Cordova-based extensibility configuration JSON schema

<div class="info" markdown="1">

Applies only to Cordova apps.

</div>

This article describes the Cordova-based extensibility configuration JSON schema that is used to customize mobile apps using only Apache Cordova framework.

To configure both Capacitor and Cordova apps. You must use the [Universal extensibility configurations JSON schema](extensibility-configurations-json-schema.md). OutSystems recommends that you [migrate your existing Cordova-based schema to the universal schema](migrate-cordova-schema.md) for modern Capacitor cross-platform native runtime support, enhanced development experience, and better structure and maintainability of your configurations.

## Property schema

The value of the **Extensibility Configurations** property of a mobile app module is a JSON object. What follows is the JSON schema outlining the most common options. There may be other options applicable in your use case, if the feature you're using provides them.

```javascript
{
    "plugin": {
        // Use only one the following ways to reference a plugin
        "url": "<The url to a public git repository containing your plugin>",
        // or
        "identifier": "<The identifier for your plugin>",
        // If the plugin requires additional settings
        "variables": [
            {
                "name": "<The attribute name for your plugin variable>",
                "value": "<The attribute value for your plugin variable>"
            },
            /* ...more variables, if needed... */
        ]
    },
    "preferences": {
        // Common preferences for iOS and Android, like status bar customization settings
        "global": [
            {
                "name": "<The preference name for your Android/iOS application>",
                "value": "<The preference value for your Android/iOS application>"
            },
            /* ...more global preferences... */
        ],
        // Just for Android
        "android": [
            {
                "name": "<The preference name for your Android application>",
                "value": "<The preference value for your Android application>"
            },
            /* ...more Android preferences... */
        ],
        // Just for iOS
        "ios": [
            {
                "name": "<The preference name for your iOS application>",
                "value": "<The preference value for your iOS application>"
            },
            /* ...more iOS preferences... */
        ]
    },
    "resources": {
        // Common resources for iOS and Android
         "global": {
            "<The key of the resource>": {
                "src": $extensibilitySettings.<any-binary-setting>,
                "target": "<The path to where the resource will be copied within the Android/iOS project>"
            },
            /* ...more global resources... */
        },
        // Just for Android
        "android": {
            "<The key of the resource>": {
                "src": $extensibilitySettings.<any-binary-setting>,
                "target": "<The path to where the resource will be copied within the Android project>"
            },
            /* ...more Android resources... */
        },
        // Just for iOS
        "ios": {
            "<The key of the resource>": {
                "src": $extensibilitySettings.<any-binary-setting>,
                "target": "<The path to where the resource will be copied within the iOS project>"
            },
            /* ...more iOS resources... */
        }
    },
    "icons": {
        // Just for Android
        "android": [
            {
                "resource": "<The reference to the icon image>",
                "density": "<The screen density of the icon image>"
            },
            /* ...one item for each density... */
        ],
        // Just for iOS
        "ios": [
            {
                "resource": "<The reference to the icon image>",
                "height": "<The size in pixels of the icon image>"
            },
            /* ...one item for each size... */
        ]
    },
    "splashscreens": {
        // Just for Android
        "android": [
            {
                "resource": "<The reference to the splash screen image>",
                "density": "<The orientation and screen density of the splash screen image>"
            },
            /* ...one item for each orientation and density... */
        ],
        // Just for iOS
        "ios": [
            {
                "resource": "<The reference to the splash screen image>",
                "defaultName": "<The identifier of the splash screen image>"
            },
            /* ...one item for each identifier... */
        ]
    }
}
```

## Preferences

The following section provides more details about the options you can use in the `preferences` top-level property. For a comprehensive list of the available settings, refer to [preferences in Config.xml](https://cordova.apache.org/docs/en/dev/config_ref/index.html#preference) by Apache Cordova.

| Property | Platform | Default | Description |
| --------------------------------- | -------- | ------- | ----------- |
| (iOS_FEATURE)UsageDescription | iOS | NA | Adds preferences that match the pattern of UsageDescription to the Info.plist file. For the full list, refer to [Cocoa Keys](https://developer.apple.com/library/archive/documentation/General/Reference/InfoPlistKeyReference/Articles/CocoaKeys.html#//apple_ref/doc/uid/TP40009251-SW1) and filter by UsageDescription. For an example, refer to information about [iOS usage descriptions](https://success.outsystems.com/Support/Release_Notes/Mobile_Apps_Build_Service_Versions/MABS_7_Release_notes#ios-usage-descriptions) in the release notes. |
| AddUploadWidgetPermissions | Android, iOS | false | Set as false to skip adding permissions required by the upload widget to AndroidManifest.xml and/or Info.plist. For an example, refer to information about [Upload widget permissions](https://success.outsystems.com/Support/Release_Notes/Mobile_Apps_Build_Service_Versions/MABS_7_Release_notes#upload-widget-permissions) in the release notes. |
| EnableRefererHeaderCustomScheme | iOS | false | Set to true to inject the `Referer: URL` in the requests of the native app, where `URL` is the app domain. |
| InitLoggerSyncDelay | Android | 0 | Seconds to delay the logger synchronization after the initialization. |
| RemoveUserCertificates | Android | true | Set to true to remove user certificates from the trust anchors in network_security_config.xml. |
| FilterTouchesWhenObscured | Android | true | Defines the value of the filterTouchesWhenObscured property of WebView on Android. Set to true to prevent the app from handling touches while obscured by other apps. For detailed information about filterTouchesWhenObscured, refer to [Android documentation](https://developer.android.com/reference/android/view/View#security). |
| DisableInspectorNotification | iOS | false | Set to true to remove the notification from the [Network inspector](https://www.outsystems.com/tk/redirect?g=2bea2ff9-7655-4952-a00c-2a3f1e3316e9) plugin in iOS debug builds. |
| DeepLinksHandlerType | Android, iOS | default | Defines how the mobile app [handles deeplinks](cordova-extensibility-configurations-use-cases.md#customize-deeplink-behavior) in apps built with MABS 12 or earlier. This can have 4 possible values: `default`, `event`, `function` or `legacy`. Has no effect in apps built with MABS 13 or later. |
| OSAndroidMinifyEnabled | Android | true in MABS 13, false in MABS 12.1 | Turns R8 code optimization on or off for Android release builds. R8 optimization reduces the app's DEX code size and makes the code harder to reverse engineer. Debug builds ignore this preference. The value must be a JSON boolean. For more information, refer to [Optimize Android code with R8](optimize-android-code-r8.md). |
| OSAndroidProguardRules | Android | NA | Keep rules for R8, encoded in Base64 as a single line, with the standard alphabet, `=` padding, and no line breaks. It applies only when R8 code optimization is on. MABS combines these rules with the rules that plugins and libraries provide, with the app rules first. For more information, refer to [Add keep rules to your app](optimize-android-code-r8.md#app-keep-rules). |
| NSAllowsArbitraryLoads | iOS | NA | Boolean value to set or remove NSAllowsArbitraryLoads value in Apple App Transport Security. |
| NSAllowsArbitraryLoadsForMedia | iOS | NA | Boolean value to set or remove NSAllowsArbitraryLoadsForMedia value in Apple App Transport Security. |
| NSAllowsArbitraryLoadsInWebContent | iOS | NA | Boolean value to set or remove NSAllowsArbitraryLoadsInWebContent value in Apple App Transport Security. |
| NSAllowsLocalNetworking | iOS | NA | Boolean value to set or remove NSAllowsLocalNetworking value in Apple App Transport Security. |

## Resources

The following section provides  details on the `resources` top-level property. The feature translates into the `resource-file` feature on [Cordova](https://cordova.apache.org/docs/en/12.x/config_ref/#resource-file). These resources are included in the folder `www`, available for use within the project compilation. Use **OutSystems Resources** with **Deploy Action** set to **Deploy to Target Directory** in the app project.  

The `src` property specifies the origin of the resource. It can be one of the following:

* **Extensibility setting reference**: A reference to a binary setting, typically used for files like configuration binaries.
Example: `$extensibilitySettings.GoogleServicesJsonBinary`

* **Extensibility resource reference**: A reference to a resource deployed to the target directory.
Example: `$resources.MyAppResource`

* **OutSystems app image**: A reference to an image stored in the ODC app.
Example: `$images.MyAppLogo`

* **File path**: A string representing a file path relative to the root folder of the generated project.
Example: **path/to/resource.ext**

The `target` property specifies the destination path within the mobile project. It determines where the resource will be copied.

* For Android, the path is relative to **{project_root}/platforms/android**.

* For iOS, the path is relative to **{project_root}/platforms/ios/{app_name}/Resources**

```json
{
  "buildConfigurations": {
    "resources": {
      "ios": [
        {
          "source": "$extensibilitySettings.GoogleServiceInfoPlist",
          "target": "GoogleService-Info.plist"
        },
        {
          "source": "$images.MyAppLogo",
          "target": "AppIcon.png"
        }
      ],
      "android": [
        {
          "source": "$extensibilitySettings.GoogleServicesJsonBinary",
          "target": "google-services.json"
        },
        {
          "source": "path/to/local/resource.ext",
          "target": "resource.ext"
        }
      ]
    }
  }
} 
```

As an example of the usage of this feature on an OutSystems-supported plugin, see the [Firebase supported plugins documentation](../../integration-with-systems/mobile-plugins/firebase-plugin/intro.md#adding-google-services-configuration-file).

## Icons and splash screens {#icons-splashscreens}

The `icons` and `splashscreens` top-level properties set image catalogs with your own image for each app icon size and splash screen. ODC uses these images in place of the images it creates from the **Icon** and the **Primary color** in the app properties.

Each property has an `android` list and an `ios` list. Each item has a `resource` property that points to the image, using `$images` for an OutSystems app image or `$resources` for an OutSystems app resource. Each item also has a property that identifies the image, such as `density`.

The following example shows the start of each image catalog:

```json
{
    "icons": {
        "android": [
            { "resource": "$images.IconLdpi", "density": "ldpi" },
            { "resource": "$images.IconMdpi", "density": "mdpi" },
            ...
        ],
        "ios": [
            { "resource": "$images.Icon20", "height": "20" },
            { "resource": "$images.Icon29", "height": "29" },
            ...
        ]
    },
    "splashscreens": {
        "android": [
            { "resource": "$images.SplashLandLdpi", "density": "land-ldpi" },
            { "resource": "$images.SplashLandMdpi", "density": "land-mdpi" },
            ...
        ],
        "ios": [
            { "resource": "$images.Splash2xUniversalAnyAny", "defaultName": "Default@2x~universal~anyany" },
            { "resource": "$images.Splash2xUniversalComAny", "defaultName": "Default@2x~universal~comany" },
            ...
        ]
    }
}
```

Each catalog must include an image for every value, at the size that the value requires. For more information about the values and image sizes of each catalog, refer to [App icon and splash screen image catalogs](extensibility-configurations/image-catalogs.md).

## Related resources

* [Universal extensibility configuration JSON schema](extensibility-configurations.md)

* [App icon and splash screen image catalogs](extensibility-configurations/image-catalogs.md)

* [Troubleshooting errors](extensibility-configurations/troubleshooting-errors.md)

<div class="info" markdown="1">

Extensibility configurations may be processed by OutSystems for the purposes of service improvement and troubleshooting. These configurations should not include or permit access by OutSystems to personal data or confidential or sensitive information. Customers are responsible for ensuring that no personal data or confidential or sensitive information is accessible to OutSystems through any Extensibility configurations. Where such information is included in those configurations, customers should use secret settings to prevent personal data or confidential or sensitive information from being collected by OutSystems.

</div>

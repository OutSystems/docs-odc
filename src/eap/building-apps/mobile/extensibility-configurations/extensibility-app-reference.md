---
guid: fc8b0661-525c-4f75-8217-4d9aec2cd312
locale: en-us
summary: "OutSystems Developer Cloud (ODC) app extensibility configuration JSON schema, covering appConfigurations and buildConfigurations properties."
figma:
coverage-type:
  - remember
topic:
  - customize-mobile-apps
app_type: mobile apps
platform-version: odc
audience:
  - Developer
  - Front-end developer
tags:
  - Android
  - Capacitor
  - Cordova
  - Extensions
  - iOS
  - Mobile app
  - Native App
outsystems-tools:
  - odc studio
helpids:
isautopublish: true
---

# App extensibility configuration JSON schema

<div class="info" markdown="1">

The schema may change with every new MABS version.

</div>

The extensibility configuration for the application defines a set of configurations that pertain to a specific application. At the top level, it is composed by the following properties:

| Property | Type | Required |
| :---- | :---- | :---- |
| [appConfigurations](#appconfigurations) | `object` | Optional |
| [buildConfigurations](#buildconfigurations) | `object` | Optional |

Example:

```json
{
  "appConfigurations": {
    // ...
  },
  "buildConfigurations": {
    // ...
  }
}
```

## `appConfigurations`

App configurations are a set of configurations that modify multiple runtime aspects and behaviors of the mobile app, from background color to how long the splash screen is visible on app launch.

`appConfigurations`

* Optional  
* Type: `object`

### Properties

| Property | Type | Required | Per platform override |
| :---- | :---- | :---- | :---- |
| [cordova](#cordova) | `object` | Optional | false |
| [permissions](#permissions) | `object` | Optional | false |
| [displayName](#displayname) | `string` | Optional | true |
| [orientation](#orientation) | `string` | Optional | true |
| [targetDevice](#targetdevice) | `string` | Optional | true |
| [backgroundColor](#backgroundcolor) | `string` | Optional | true |
| [deeplinksHandler](#deeplinkshandler) | `string` | Optional | true |
| [network](#network) | `object` | Optional | true |
| [systemBars](#systembars) | `object` | Optional | true |
| [appendUserAgent](#appenduseragent) | `string` | Optional | true |
| [splashscreen](#splashscreen) | `object` | Optional | true |
| [webViewUpdate](#webviewupdate) | `object` | Optional | false |

Overriding property values per platform is achieved by referencing those properties inside `ios` and/or `android` property. Example:

```json
{
  "appConfigurations": {
    "android": {
      "displayName": "Travel Memories"
    },
    "displayName": "Travel Fragments"
  }
}
```

Where `displayName` value is overridden specifically for Android.

### `cordova`

Sets Cordova preferences for the application. Preference values can be set globally for both platforms or overridden per platform.

#### Example

```json
{
  "appConfigurations": {
    "cordova": {
      "preferences": {
        "SomePreference": 1337,
        "android": {
          "SomePreference": 0
        }
      }
    }
  }
}
```

Here, the Cordova preference `SomePreference` is being set globally with a value of `1337` but overridden with a value of `0` for Android specifically.

`cordova`

* Optional  
* Type: `object`

#### Properties

| Property | Type | Required |
| :---- | :---- | :---- |
| [preferences](#cordova-preferences) | `object` | Optional |

#### `preferences` {#cordova-preferences}

Key-value pair of [Cordova preferences](https://cordova.apache.org/docs/en/12.x/config_ref/index.html#preference) to be set.

`preferences`

* Optional  
* Type: `object`
* Placeholders: `extensibility settings`

##### Properties

| Property | Type | Required |
| :---- | :---- | :---- |
| `android` | `object` | Optional |
| `ios` | `object` | Optional |
| Additional properties | any of the following: `string` or `boolean` or `number` or `integer` | Optional |

### `permissions`

Define Android permissions or iOS usage descriptions in the app.

<div class="info" markdown="1">

Permissions/usage descriptions values set at the app level take precedence over the values defined on library extensibility configuration.

</div>

#### Example

```
{
  "appConfigurations": {
    "permissions": {
      "ios": {
        "NSCameraUsageDescription": "This app wants to help you take a selfie."
      },
      "android": ["android.permission.CAMERA"]
    }
  }
}
```

`permissions`

* Optional  
* Type: `object`
* Placeholders: `extensibility settings`

| Property | Type | Required |
| :---- | :---- | :---- |
| android | `array` of `string` | Optional |
| ios | `object` | Optional |

### `displayName`

Override the user-visible name for the application

`displayName`

* Optional  
* Type: `string`
* Placeholders: _none_
* Defaults to the OutSystems application name

### `orientation`

The orientation of the app's user interface

`orientation`

* Optional  
* Type: `string`
* Placeholders: _none_

#### `orientation` Constraints

**enum**: the value of this property must be equal to one of the following values:

| Value |
| :---- |
| `"portrait"` |
| `"landscape"` |
| `"all"` |

### `targetDevice`

<div class="info" markdown="1">

iOS only

</div>

The device family being targeted by application.

`targetDevice`

* Optional  
* Type: `string`
* Placeholders: _none_

#### `targetDevice` Constraints

**enum**: the value of this property must be equal to one of the following values:

| Value |
| :---- |
| `"phone"` |
| `"tablet"` |
| `"all"` |

### `backgroundColor`

The WebView and splash screen background color

`backgroundColor`

* Optional  
* Type: `string`
* Placeholders: _none_
* Defaults to the primary color of the OutSystems application

#### `backgroundColor` Constraints

**pattern**: the string must match the following regular expression:

```
^#[0-9a-fA-F]{6}$
```

### `deeplinksHandler`

<div class="info" markdown="1">

Applies only to Cordova apps.

</div>

Defines how the mobile app handles deeplinks. It can be the default handler, an event handler defined in the app, or a function defined at the window object

`deeplinksHandler` has no effect in Cordova apps built with MABS 13 or later. To customize deeplink behavior in those apps, define the `window.handleOpenURL` function. For more information, refer to [Customize deeplink behavior](../extensibility-configurations-use-cases.md#customize-deeplink-behavior).

`deeplinksHandler`

* Optional  
* Type: `string`
* Placeholders: _none_
* Default value: `default`

#### `deeplinksHandler` Constraints

<div class="info" markdown="1">

Applies only to Cordova apps.

</div>

**enum**: the value of this property must be equal to one of the following values:`

| Value |
| :---- |
| `"default"` |
| `"event"` |
| `"function"` |

### `network`

Defines the supported network protocol for the app: HTTPS or both HTTPS and HTTP

`network`

* Optional  
* Type: `object`

| Property | Type | Required |
| :---- | :---- | :---- |
| [connections](#connections) | `string` | Optional |
| [trustedCA](#trustedca) | `string` | Optional |
| [allowNavigation](#allow-navigation) | `array` | Optional |

### `connections`

Defines the supported network protocol for the app: HTTPS or both HTTPS and HTTP

`connections`

* Optional  
* Type: `string`
* Placeholders: _none_

#### `connections` Constraints

**enum**: the value of this property must be equal to one of the following values:

| Value |
| :---- |
| `"https"` |
| `"https_http"` |

### `trustedCA`

<div class="info" markdown="1">

Android only

</div>

Sets the type of trusted certificate authorities for the app: `system`, `custom` or `both`.

`trustedCA`

* Optional  
* Type: `string`
* Placeholders: _none_

#### `trustedCA` Constraints

**enum**: the value of this property must be equal to one of the following values:

| Value |
| :---- |
| `"system"` |
| `"user"` |
| `"both"` |

### `allowNavigation` {#allow-navigation}

<div class="info" markdown="1">

Applies to Capacitor apps and to Cordova apps built with MABS 13 or later.

</div>

Lists the hosts, other than the app's own, that the main WebView loads. When a user navigates to a host that isn't listed, for example through a **RedirectToURL** destination or a link, the device's default browser opens the page instead. In Cordova apps built with MABS 13 or later, the main WebView loads only pages from the app's own host, so add every other host that the app must display in the WebView.

In Cordova apps on iOS, an iframe that points to a host that isn't listed stays blank. To display embedded content, such as a video player, add the host of that content to the list. Capacitor apps don't filter iframes, so embedded content loads without an entry.

Each entry is a URL that uses `http` or `https` and names a host, for example `https://player.vimeo.com/*`. Use a wildcard to match subdomains, as in `https://*.example.com/*`. Entries that don't follow this format, such as the wildcard host `https://*/*`, fail the validation of the extensibility configurations. Capacitor apps match by host only, so they ignore the scheme and path of each entry.

Like other app configurations, a list under `android` or `ios` replaces the global list for that platform.

#### Example

```json
{
  "appConfigurations": {
    "network": {
      "allowNavigation": ["https://player.vimeo.com/*", "https://player.example.com/*"]
    },
    "android": {
      "network": {
        "allowNavigation": ["https://maps.example.com/*"]
      }
    }
  }
}
```

Here, iOS can load the Vimeo player and player.example.com, and Android can load the maps host only. Pages loaded in the main WebView have access to the plugins of the app, so only add hosts whose content you control. To show other content, use the [InAppBrowser plugin](../../../integration-with-systems/mobile-plugins/inapp-browser/inapp-browser.md).

`allowNavigation`

* Optional
* Type: `array` of `string`
* Placeholders: _none_

### `systemBars`

System bars configurations. The system bars are the status bar and the navigation bar. Set `systemBars` in `appConfigurations` for both platforms, and in `appConfigurations.android` or `appConfigurations.ios` to override the value for one platform.

For more information, refer to [Customize system bars with edge-to-edge display](customize-system-bars-edge-to-edge.md).

#### Example

```json
{
  "appConfigurations": {
    "systemBars": {
      "style": "light"
    },
    "android": {
      "systemBars": {
        "style": "default"
      }
    }
  }
}
```

`systemBars`

* Optional  
* Type: `object`

| Property | Type | Required |
| :---- | :---- | :---- |
| [style](#style) | `string` | Optional |
| [statusBarBackgroundColor](#statusbarbackgroundcolor) | `string` | Optional |

### `style`

Sets the color of the icons and text in the system bars of Capacitor apps. Each value is named after the app background behind the system bars, not after the icon color. On Android, the style applies to the status bar and the navigation bar. On iOS, the style applies to the status bar.

If you don't set `style`, Capacitor apps built with MABS 13 or later use `light` when [`backgroundColor`](#backgroundcolor) is a light color, and `dark` when it's a dark color. `backgroundColor` defaults to the app's primary color. For more information, refer to [Default system bar icon color in Capacitor apps](customize-system-bars-edge-to-edge.md#capacitor-default-style).

`style` has no effect in Cordova apps built with MABS 12 or later. To set the icon color in those apps, use the `EdgeToEdgeGlyphTheme` preference. For more information, refer to the [Cordova configuration reference](customize-system-bars-edge-to-edge.md#cordova-reference).

`style`

* Optional  
* Type: `string`
* Placeholders: _none_

#### `style` Constraints

**enum**: the value of this property must be equal to one of the following values:

| Value | Description |
| :---- | :---- |
| `"default"` | Follows the device appearance. Dark icons in light mode, and light icons in dark mode. |
| `"dark"` | Light icons, for a dark app background behind the system bars. |
| `"light"` | Dark icons, for a light app background behind the system bars. |

### `statusBarBackgroundColor`

Sets the status bar color in Cordova apps. If you don't set it, the app uses [`backgroundColor`](#backgroundcolor), which defaults to the app's primary color.

On Android, the effect depends on the `AndroidEdgeToEdge` preference:

* When `AndroidEdgeToEdge` is `false`, the status bar background uses this color.
* When `AndroidEdgeToEdge` is `true`, the status bar is transparent. The color only sets the icon color, unless the `EdgeToEdgeGlyphTheme` preference is set. For more information, refer to the [Cordova configuration reference](customize-system-bars-edge-to-edge.md#cordova-reference).

`statusBarBackgroundColor` has no effect in Capacitor apps built with MABS 13 or later.

`statusBarBackgroundColor`

* Optional  
* Type: `string`
* Placeholders: _none_

#### `statusBarBackgroundColor` Constraints

**pattern**: the string must match the following regular expression:

```
^#[0-9a-fA-F]{6}$
```

### `appendUserAgent`

String to append to the original user agent of the app's main WebView

`appendUserAgent`

* Optional  
* Type: `string`
* Placeholders: _none_

### `splashscreen`

Splash screen configurations.

<div class="info" markdown="1">

These extensibility configurations are overridden if you configure the splash screen through App settings. For more information, refer to [Configure splash screen](../configure-splash-screen.md).

</div>

#### Example

```json
{
  "appConfigurations": {
    "splashscreen": {
      "duration": 2000,
      "autoHide": true
    },
    "ios": {
      "splashscreen": {
        "duration": 0,
        "autoHide": false
      }
    }
  }
}
```

`splashscreen`

* Optional  
* Type: `object`

| Property | Type | Required |
| :---- | :---- | :---- |
| [duration](#duration) | `number` | Optional |
| [autoHide](#autohide) | `boolean` | Optional |

### `duration`

Control the duration, in milliseconds, that the launch splash screen is visible when `autoHide` is enabled.

<div class="info" markdown="1">

This value does not affect Capacitor apps built with MABS 12.1 or later. It applies only to Cordova apps.

</div>

`duration`

* Optional  
* Type: `number`
* Placeholders: _none_

### `autoHide`

Whether to auto-hide the splash after `duration`.

<div class="info" markdown="1">

This value does not affect Capacitor apps built with MABS 12.1 or later. It applies only to Cordova apps.

</div>

`autoHide`

* Optional  
* Type: `boolean`
* Placeholders: _none_

### `webViewUpdate`

Displays an alert prompting the user to update the Android System WebView via the Google Play Store. Only applies to OutSystems Capacitor Android apps, which require a minimum WebView version of 102.

#### Example

```json
{
  "appConfigurations": {
    "webViewUpdate": {
      "enabled": true,
      "title": "WebView Update Required",
      "message": "Please update to continue.",
      "updateButtonLabel": "Update"
    }
  }
}
```

`webViewUpdate`

* Optional
* Type: `object`

| Property | Type | Required |
| :---- | :---- | :---- |
| [enabled](#enabled) | `boolean` | Optional |
| [title](#title) | `string` | Optional |
| [message](#message) | `string` | Optional |
| [updateButtonLabel](#updatebuttonlabel) | `string` | Optional |

### `enabled`

Determines whether the alert is shown when the device’s WebView version is below the minimum required

`enabled`

* Optional
* Type: `boolean`
* Placeholders: _none_
* Defaults to true

### `title`

Title text displayed in the update alert dialog

`title`

* Optional
* Type: `string`
* Placeholders: _none_

### `message`

Message text displayed in the update alert dialog

`message`

* Optional
* Type: `string`
* Placeholders: _none_

### `updateButtonLabel`

Label for the button that takes the user to the Google Play Store to update WebView

`updateButtonLabel`

* Optional
* Type: `string`
* Placeholders: _none_

## `buildConfigurations`

Build configurations are a set of configurations used at build time such as adding build resources or configuring the assets for the splash screen.

### Properties

| Property | Type | Required | Per platform override |
| :---- | :---- | :---- | :---- |
| [resources](#resources) | `object` | Optional | false |
| [splashscreens](#splash-screen) | `object` | Optional | false |
| [buildAction](#buildaction) | `object` | Optional | false |
| [optimizations](#optimizations) | `object` | Optional | false |
| [iosPackageManager](#ios-package-manager) | `string` | Optional | false |
| [spmPreview](#spm-preview) | `boolean` | Optional | false |

### `resources`

Set of resources that can be copied from a specific source to a target location within the generated mobile project

#### Example

```json
{
  "buildConfigurations": {
    "resources": {
      "ios": [
        {
          "source": "$extensibilitySettings.GoogleServiceInfoPlist",
          "target": "GoogleService-Info.plist"
        }
      ],
      "android": [
        {
          "source": "$extensibilitySettings.GoogleServicesJsonBinary",
          "target": "android/app/src/main/res/google-services.json"
        }
      ]
    }
  }
}
```

`resources`

* Optional  
* Type: `object`

| Property | Type | Required |
| :---- | :---- | :---- |
| [android](#resource-item) | `array` of `object` | Optional |
| [ios](#resource-item) | `array` of `object` | Optional |

#### `android`

A list resources to be added to the generated Android project.

`android`

* Optional  
* Type: `array` of [resource](#resource-item) items

#### `ios`

A list resources to be added to the generated iOS project.

`ios`

* Optional  
* Type: `array` of [resource](#resource-item) items

#### `resource` Item

##### Properties

| Property | Type | Required |
| :---- | :---- | :---- |
| source | `string` | Required |
| target | `string` | Required |

`source`

The source for the resource. Can be one of the following:

* `string` representing a file path relative to the root folder of the generated project  
* Reference to a Setting that holds a `string` value representing a path relative to the root folder of the generated project. E.g. `$extensibilitySettings.SomeTextSetting`
* Reference to a Binary Setting via `$extensibilitySettings`
* Reference to an OutSystems application image via `$images`
* Reference to an OutSystems application resource via `$resources`

Use one of the above.

* Required
* Type: `string`
* Placeholders: `extensibility settings`, `extensibility binary settings`, `images`, `resources`

`target`

<div class="info" markdown="1">

* For Android, the target location is relative to the android project located under `android/` For iOS, the target location is relative to the App folder inside `ios/App/App/`
* Note that `resources` copying occurs before `cap sync` is executed. If a target location is affected by the result of `cap sync`, the resources might be missing.

</div>

The target location for the resource in the form of a file path

* Required
* Type: `string`
* Placeholders: `extensibility settings`

### `icons` {#icons}

<div class="info" markdown="1">

The `imageCatalog` properties apply only to **Cordova apps**. The `adaptiveIcon` and `layeredIcon` properties apply only to **Capacitor apps built with MABS 13 or later**. For more information about setting the app icon for Capacitor and Cordova apps, refer to [Modify the app icon](../modify-the-app-icon.md).

</div>

Customizes the app icon beyond the single **Icon** image in the app properties. The available properties depend on the app type:

* **Cordova apps**: Image catalogs with your own image for each app icon size, in place of the app icon images ODC creates from the **Icon** in the app properties. For more information about the sizes and densities that each catalog must include, refer to [App icon and splash screen image catalogs](image-catalogs.md).
* **Capacitor apps**: An Android adaptive icon built from separate layers, and an iOS layered icon created in Apple's Icon Composer.

#### Example for Capacitor apps {#icons-example-capacitor}

```json
{
  "buildConfigurations": {
    "icons": {
      "android": {
        "adaptiveIcon": {
          "foregroundImage": "$images.AdaptiveIconForeground",
          "backgroundColor": "#F2F4F7",
          "monochromeImage": "$images.AdaptiveIconMonochrome"
        }
      },
      "ios": {
        "layeredIcon": "$resources.AppIcon.zip"
      }
    }
  }
}
```

#### Example for Cordova apps {#icons-example}

```json
{
  "buildConfigurations": {
    "icons": {
      "android": {
        "imageCatalog": [
          { "source": "$images.IconLdpi", "density": "ldpi" },
          { "source": "$images.IconMdpi", "density": "mdpi" },
          ...
        ]
      },
      "ios": {
        "imageCatalog": [
          { "source": "$images.Icon20", "size": "20" },
          { "source": "$images.Icon29", "size": "29" },
          ...
        ]
      }
    }
  }
}
```

`icons`

* Optional
* Type: `object`

The `icons` object has the following properties:

| Property | Type | Required |
| :---- | :---- | :---- |
| [android](#icons-android) | `object` | Optional |
| [ios](#icons-ios) | `object` | Optional |

#### `android` {#icons-android}

Android-specific configurations for the app icon.

`android`

* Optional
* Type: `object`

The `android` object has the following properties:

| Property | Type | Required |
| :---- | :---- | :---- |
| [imageCatalog](#icons-image-catalog) | `array` of `object` | Optional |
| [adaptiveIcon](#icons-adaptive-icon) | `object` | Optional |

#### `ios` {#icons-ios}

iOS-specific configurations for the app icon.

`ios`

* Optional
* Type: `object`

The `ios` object has the following properties:

| Property | Type | Required |
| :---- | :---- | :---- |
| [imageCatalog](#icons-image-catalog) | `array` of `object` | Optional |
| [layeredIcon](#icons-layered-icon) | `string` | Optional |

#### `imageCatalog` {#icons-image-catalog}

A list of app icon images. In the `android` object, each item sets the image for one screen density. In the `ios` object, each item sets the image for one app icon size.

`imageCatalog`

* Optional
* Type: `array` of `object`

Each item in the `android` list has the following properties:

| Property | Type | Required |
| :---- | :---- | :---- |
| source | `string` | Required |
| density | `string` | Required |

Each item in the `ios` list has the following properties:

| Property | Type | Required |
| :---- | :---- | :---- |
| source | `string` | Required |
| size | `string` | Required |

`source`

A reference to the image for the item. Use `$images` for an OutSystems app image, or `$resources` for an OutSystems app resource.

* Required
* Type: `string`
* Placeholders: `images`, `resources`

`density`

The screen density that the image is for, such as `mdpi`. Applies only to items in the `android` list.

* Required
* Type: `string`
* Placeholders: _none_

`size`

The app icon size in pixels that the image is for, such as `"180"`. Applies only to items in the `ios` list.

* Required
* Type: `string`
* Placeholders: _none_

#### `adaptiveIcon` {#icons-adaptive-icon}

<div class="info" markdown="1">

Applies only to Capacitor apps built with MABS 13 or later.

</div>

Sets the layers of the Android adaptive icon, which all Android versions that MABS 13 supports display. The launcher applies its own mask to the layers, such as a circle or a rounded square. ODC still requires the **Icon** in the app properties to build the app.

When you set at least one of `foregroundImage`, `backgroundImage`, or `backgroundColor`, the adaptive icon contains only the layers you set. ODC doesn't fill a missing layer from the **Icon** in the app properties. When you set none of those three properties, ODC uses the **Icon** in the app properties as the foreground.

Each layer image can be a PNG, an SVG, or another common image format, and ODC converts it to PNG during the build. Each layer image must be square. A raster image, such as a PNG, must also be at least 432 x 432 px. An SVG image can have any size. Design each layer on the full 108 x 108 dp adaptive icon canvas and keep the important content inside the central 66 x 66 dp safe zone. ODC doesn't pad the layer images or fit them into the safe zone. For more information about designing the layers, refer to [Adaptive icons](https://developer.android.com/develop/ui/views/launch/icon_design_adaptive) in the Android documentation.

`adaptiveIcon`

* Optional
* Type: `object`

The `adaptiveIcon` object has the following properties:

| Property | Type | Required |
| :---- | :---- | :---- |
| foregroundImage | `string` | Optional |
| backgroundImage | `string` | Optional |
| backgroundColor | `string` | Optional |
| monochromeImage | `string` | Optional |

`foregroundImage`

The image for the foreground layer, typically your logo on a transparent background. The value can be one of the following:

* A file path relative to the `resources` folder of the generated project
* A reference to an OutSystems app image via `$images`
* A reference to an OutSystems app resource via `$resources`

Use one of the above.

* Optional
* Type: `string`
* Placeholders: `images`, `resources`

`backgroundImage`

The image for the background layer. Accepts the same values as `foregroundImage`. If you set both `backgroundImage` and `backgroundColor`, ODC uses `backgroundImage`.

* Optional
* Type: `string`
* Placeholders: `images`, `resources`

`backgroundColor`

A solid color for the background layer.

* Optional
* Type: `string`
* Placeholders: _none_

**pattern**: the string must match the following regular expression:

```
^#[0-9a-fA-F]{6}$
```

`monochromeImage`

The image for the monochrome layer. On Android 13 (API level 33) or later, the launcher tints this layer to match the device wallpaper and theme when the user turns on themed icons. Accepts the same values as `foregroundImage`. If you don't set `monochromeImage`, the app doesn't have a themed icon.

* Optional
* Type: `string`
* Placeholders: `images`, `resources`

#### `layeredIcon` {#icons-layered-icon}

<div class="info" markdown="1">

Applies only to Capacitor apps built with MABS 13 or later.

</div>

Sets an iOS app icon that you create in Apple's Icon Composer. Devices running iOS 26 or later render the icon layers with the Liquid Glass material and in the **Default**, **Dark**, and **Mono** appearances. Xcode generates the icons that earlier iOS versions require from the same file. When you set `layeredIcon`, ODC doesn't use the **Icon** in the app properties for iOS. For more information about creating the icon, refer to [Icon Composer](https://developer.apple.com/icon-composer/) in the Apple documentation.

Icon Composer saves the icon as an `.icon` folder. To add the icon to your app, compress the folder into a `.zip`, `.tar`, or `.tgz` file. ODC uses the file extension to decide how to extract the file. The compressed file must contain exactly one `.icon` folder, or the contents of one `.icon` folder.

The value can be one of the following:

* A file path relative to the `resources` folder of the generated project
* A reference to an OutSystems app resource via `$resources`. Set the resource **Deploy Action** to **Deploy to Target Directory**.

Use one of the above.

`layeredIcon`

* Optional
* Type: `string`
* Placeholders: `resources`

### `splashscreens` {#splash-screen}

<div class="info" markdown="1">

For Capacitor apps, these extensibility configurations are overridden if you configure the splash screen through app properties. For more information, refer to [Configure splash screen](../configure-splash-screen.md).

</div>

Assets to customize the splash screen experience. By default, MABS 12 applications have a splash screen composed of a solid background color. Using `splashscreens` build configurations, the splash screen can be configured to have an image in the center of the screen.

#### Example

```json
{
  "buildConfigurations": {
    "splashscreens": {
      "android": {
        "logo": "$images.MyAppLogoFromAnotherDepartment"
      },
      "ios": {
        "logo": "appIcon"
      }
    }
  }
}
```

`splashscreens`

* Optional  
* Type: `object`

#### Properties

| Property | Type | Required |
| :---- | :---- | :---- |
| [android](#android-1) | `object` | Optional |
| [ios](#ios-1) | `object` | Optional |

#### `android` {#android-1}

Android specific configurations for the splash screen

`android`

* Optional  
* Type: `object`

Properties:

| Property | Type | Required |
| :---- | :---- | :---- |
| [logo](#logo) | `string` | Optional |
| [imageCatalog](#splash-image-catalog) | `array` of `object` | Optional |

#### `ios` {#ios-1}

iOS specific configurations for the splash screen

`ios`

* Optional  
* Type: `object`

Properties:

| Property | Type | Required |
| :---- | :---- | :---- |
| [logo](#logo) | `string` | Optional |
| [imageCatalog](#splash-image-catalog) | `array` of `object` | Optional |

#### `logo`

<div class="info" markdown="1">

Applies only to Capacitor apps.

</div>

Customize the logo based splash screen experience. When using `appIcon`, the application icon will be used in the center of the splash screen. Otherwise a path or reference to an image can be provided

`logo`

The value of this property can be one of the following:

* `string` representing a file path relative to the root folder of the generated project  
* Reference to an OutSystems application image via `$images`
* Reference to an OutSystems application resource via `$resources`
* Literal value `appIcon`

Use one of the above.

* Optional  
* Type: `string`
* Placeholders: `images`, `resources`

#### `imageCatalog` {#splash-image-catalog}

<div class="info" markdown="1">

Applies only to Cordova apps.

</div>

A list of splash screen images that ODC uses in place of the splash screens it creates from the **Primary color** in the app properties. In the `android` object, each item sets the image for one orientation and screen density. In the `ios` object, each item sets the image for one image identifier. For more information about the identifiers and densities that each catalog must include, refer to [App icon and splash screen image catalogs](image-catalogs.md).

##### Example {#splash-image-catalog-example}

```json
{
  "buildConfigurations": {
    "splashscreens": {
      "android": {
        "imageCatalog": [
          { "source": "$images.SplashLandLdpi", "density": "land-ldpi" },
          { "source": "$images.SplashLandMdpi", "density": "land-mdpi" },
          ...
        ]
      },
      "ios": {
        "imageCatalog": [
          { "source": "$images.Splash2xUniversalAnyAny", "identifier": "Default@2x~universal~anyany" },
          { "source": "$images.Splash2xUniversalComAny", "identifier": "Default@2x~universal~comany" },
          ...
        ]
      }
    }
  }
}
```

`imageCatalog`

* Optional
* Type: `array` of `object`

Each item in the `android` list has the following properties:

| Property | Type | Required |
| :---- | :---- | :---- |
| source | `string` | Required |
| density | `string` | Required |

Each item in the `ios` list has the following properties:

| Property | Type | Required |
| :---- | :---- | :---- |
| source | `string` | Required |
| identifier | `string` | Required |

`source`

A reference to the image for the item. Use `$images` for an OutSystems app image, or `$resources` for an OutSystems app resource.

* Required
* Type: `string`
* Placeholders: `images`, `resources`

`density`

The orientation and screen density that the image is for, such as `port-xhdpi`. Applies only to items in the `android` list.

* Required
* Type: `string`
* Placeholders: _none_

`identifier`

The identifier of the splash screen image, such as `Default@2x~universal~anyany`. Applies only to items in the `ios` list.

* Required
* Type: `string`
* Placeholders: _none_

### `buildAction`

Build actions enable developers to customize their mobile projects. It is available for MABS 12 and uses JSON files to define which customization is to be done on the mobile project. For more information about the JSON definition for each build action, refer to [Build actions](../build-actions.md).

To run multiple changes, you need to add all to the JSON file, and MABS will run each action following the order of the JSON file, top to bottom.

If you have build configurations defined at the plugin and app level, the plugin runs first.

| Property | Type | Required |
| :---- | :---- | :---- |
| [config](#config) | `Object` | Required |
| [parameters](#parameters) | `object` | Optional |

#### Example

```json
{
  "buildConfigurations": {
    "buildAction": {
        "config": "$resources.buildAction.json",
        "parameters": {
        "parameter1" : "parameterValue1",
        "parameter2" : "parameterValue2"
      }
    }
  }
}
```

#### `config`

Reference to the resource uploaded on IDE, under resources. The file must have _Deploy Action_ as _Deploy to Target Directory._ An extensibility setting can also be used to reference a file path.

<div class="info" markdown="1">

The extensibility binary settings is not supported.

</div>

`config`

* Required  
* Type: `object`
* Placeholders: `extensibility settings`, `resources`

#### `parameters`

The parameters to pass values to the variables defined on the json.

`parameters`

* Optional  
* Type: `object`
* Placeholders: `extensibility settings`

### `iosPackageManager` {#ios-package-manager}

<div class="info" markdown="1">

Applies only to iOS builds of Capacitor apps in MABS 13 and later.

</div>

Selects the dependency manager for the iOS build: Swift Package Manager (SPM) or CocoaPods. If you omit this setting, MABS uses `auto`.

#### Example

```json
{
  "buildConfigurations": {
    "iosPackageManager": "spm"
  }
}
```

`iosPackageManager`

* Optional
* Type: `string`
* Placeholders: _none_
* Default value: `auto`

#### Allowed values

**enum**: the value of this property must be equal to one of the following values:

| Value | Description |
| :---- | :---- |
| `"auto"` | MABS checks the Capacitor and Cordova plugins in the app and selects SPM or CocoaPods. |
| `"spm"` | MABS builds with SPM. The build fails if any plugin supports only CocoaPods. |
| `"cocoapods"` | MABS builds with CocoaPods. The build fails if any plugin supports only SPM. |

### `spmPreview`  {#spm-preview}

<div class="info" markdown="1">

Applies only to iOS builds in MABS 12.1. MABS 13 and later ignore `spmPreview`. To select the iOS package manager in MABS 13 and later, use [`iosPackageManager`](#ios-package-manager).

</div>

Enables the Swift Package Manager (SPM) build toolchain for iOS Capacitor builds. When set to `true`, the iOS build uses SPM instead of CocoaPods for dependency management.

<div class="info" markdown="1">

The `spmPreview` setting is a preview feature. When you omit this setting or set it to `false`, the iOS build uses CocoaPods.

</div>

<div class="warning" markdown="1">

Test your app thoroughly before distributing production builds with `spmPreview` enabled.

</div>

#### Example

```json
{
  "buildConfigurations": {
    "spmPreview": true
  }
}
```

`spmPreview`

* Optional
* Type: `boolean`
* Placeholders: _none_

### `optimizations` {#optimizations}

Controls the code optimization that MABS applies to Android release builds with R8. R8 removes unused code, optimizes the remaining code, and obfuscates it by renaming classes, methods, and fields. This reduces the app's DEX code size and makes the code harder to reverse engineer. For more information, refer to [Optimize Android code with R8](../optimize-android-code-r8.md).

| Property | Type | Required |
| :---- | :---- | :---- |
| [android](#optimizations-android) | `object` | Optional |

#### Example

```json
{
  "buildConfigurations": {
    "optimizations": {
      "android": {
        "minifyEnabled": true,
        "proguardRules": "LWtlZXAgY2xhc3MgY29tLmV4YW1wbGUubXlwbHVnaW4uKiogeyAqOyB9Cg=="
      }
    }
  }
}
```

#### `android` {#optimizations-android}

Code optimization settings for Android builds. Debug builds ignore these settings.

| Property | Type | Required |
| :---- | :---- | :---- |
| [minifyEnabled](#minifyenabled) | `boolean` | Optional |
| [proguardRules](#proguardrules) | `string` | Optional |

`android`

* Optional
* Type: `object`

##### `minifyEnabled` {#minifyenabled}

Turns code optimization on or off for Android release builds. In MABS 13, the default is `true`. In MABS 12.1, the default is `false`, so builds aren't optimized unless you set this property to `true`. The value must be a JSON boolean, not a string. Only the app can set this property. If a library sets it, the build fails with the error `OS-MCO-40004`.

`minifyEnabled`

* Optional
* Type: `boolean`
* Placeholders: _none_

##### `proguardRules` {#proguardrules}

Keep rules that tell R8 to leave classes, methods, or fields unchanged, with their original names. The value is the content of a ProGuard rules file, encoded in Base64 as a single line, using the standard alphabet with `=` padding and no line breaks. MABS combines these rules with the rules that plugins and libraries provide. The rules apply only when code optimization is on. For more information, refer to [Add keep rules to your app](../optimize-android-code-r8.md#app-keep-rules).

`proguardRules`

* Optional
* Type: `string`
* Placeholders: _none_

<div class="info" markdown="1">

Extensibility configurations may be processed by OutSystems for the purposes of service improvement and troubleshooting. These configurations should not include or permit access by OutSystems to personal data or confidential or sensitive information. Customers are responsible for ensuring that no personal data or confidential or sensitive information is accessible to OutSystems through any Extensibility configurations. Where such information is included in those configurations, customers should use secret settings to prevent personal data or confidential or sensitive information from being collected by OutSystems.

</div>

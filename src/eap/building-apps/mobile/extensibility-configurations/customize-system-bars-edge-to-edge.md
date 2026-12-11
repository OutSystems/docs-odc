---
summary: Customize the system bars of Capacitor and Cordova mobile apps in ODC, including Android edge-to-edge display in MABS 13, system bar icon colors, and safe area insets.
tags:
  - Android
  - Capacitor
  - Cordova
  - CSS
  - Mobile app
  - Troubleshooting
locale: en-us
guid: 4d346434-3ac0-50e0-82c6-03f62006b8d5
app_type: mobile apps
figma:
platform-version: odc
audience:
  - Developer
  - Front-end developer
coverage-type:
  - understand
  - apply
  - unblock
topic:
  - capacitor-system-bars
  - cordova-system-bars
  - safe-area-insets
outsystems-tools:
  - none
isautopublish: true
---
# Customize system bars with edge-to-edge display

<div class="info" markdown="1">

Applies to mobile apps only.

</div>

On Android, edge-to-edge display draws your app's screens behind the status bar and the navigation bar. In MABS 13 and later, Android apps use edge-to-edge display by default, for both Capacitor and Cordova apps. Your screens must keep their content clear of the system bars, and the system bar icons must stay readable over your app's content. This document explains how edge-to-edge display works in each mobile framework, how to set the system bar icon colors, and how to use the safe area insets in your CSS.

## Edge-to-edge display in Capacitor and Cordova apps

Capacitor and Cordova apps handle the system bars differently. The following table compares the two frameworks in apps built with MABS 13:

| Behavior | Capacitor apps | Cordova apps |
| --- | --- | --- |
| Edge-to-edge display on Android | On, with no opt-out. Requires Android System WebView 140 or later. With an earlier version, the content stays between the system bars. | On by default. You can opt out with the `AndroidEdgeToEdge` preference. |
| System bar background on Android | Transparent | Transparent in edge-to-edge display. A solid color when you opt out. |
| System bar icon color | Set with `systemBars.style`, or follows the app's background color | Set with the `EdgeToEdgeGlyphTheme` preference, or follows the status bar color |
| `--safe-area-inset-*` CSS variables on Android | Size of the system bars and display cutouts. `0` with Android System WebView earlier than 140. | Size of the system bars and display cutouts in edge-to-edge display. `0` when you opt out. |
| `--safe-area-inset-*` CSS variables on iOS | Not set | Not set |

To keep content clear of the system bars on Android and iOS, use the safe area insets in your CSS. For more information, refer to [Safe area inset support](#safe-area-insets).

## Capacitor apps

This section covers the system bars of Capacitor apps.

### Changes in MABS 13 for Capacitor apps

Capacitor apps built with MABS 13 have the following changes:

* On Android, apps always use edge-to-edge display. No setting opts out of edge-to-edge display.
* The system bars have no background color on Android and iOS. The `systemBars.statusBarBackgroundColor` app configuration and the `StatusBarBackgroundColor` preference have no effect.
* If you don't set `systemBars.style`, the system bar icon color follows the brightness of your app's background color. In MABS 12, the icons are light in that case. For more information, refer to [Default system bar icon color in Capacitor apps](#capacitor-default-style).

The `StatusBarStyle`, `StatusBarDefaultScrollToTop`, and `StatusBarOverlaysWebView` preferences have no effect in Capacitor apps. To set the icon color of the system bars, use `systemBars.style`.

### Edge-to-edge display on Android in Capacitor apps

Capacitor apps draw their content behind the system bars when the device runs Android System WebView version 140 or later. With an earlier WebView version, the app keeps the content between the system bars, and the `--safe-area-inset-*` CSS variables return `0`.

### Set the system bar icon color in Capacitor apps

To set the color of the icons and text in the system bars of your Capacitor app, follow these steps:

1. In ODC Studio, open your mobile app.

1. Select **App** > **Edit app properties**.

1. Select **Extensibility**.

1. Add `systemBars.style` to `appConfigurations`, according to the [Capacitor configuration reference](#capacitor-reference). If the module already has extensibility configurations, merge the new properties with the existing ones.

1. Publish your app and generate a new build of the mobile package.

### Capacitor configuration reference {#capacitor-reference}

The `systemBars.style` app configuration sets the color of the icons and text in the system bars. On Android, the style applies to the status bar and the navigation bar. On iOS, the style applies to the status bar.

The following table describes the values of `systemBars.style`:

| Value | Icon color |
| --- | --- |
| `dark` | Light icons, for dark app content behind the system bars. |
| `light` | Dark icons, for light app content behind the system bars. |
| `default` | Follows the device appearance. Dark icons in light mode, and light icons in dark mode. |

You can set a global style in `appConfigurations.systemBars` and override it for one platform in `appConfigurations.android.systemBars` or `appConfigurations.ios.systemBars`.

While the launch screen or the loading screen is visible, the icon color follows the brightness of the screen's background color. After the loading screen closes, the app applies `systemBars.style`.

### Default system bar icon color in Capacitor apps {#capacitor-default-style}

If you don't set `systemBars.style`, MABS 13 and later pick the style at build time from the brightness of your app's background color. The background color is your app's primary color, unless you set `backgroundColor` in `appConfigurations`. MABS picks the style as follows:

* If the background color is light, the app uses `light`, which shows dark icons.
* If the background color is dark, the app uses `dark`, which shows light icons.

The default style doesn't account for any content inside the WebView. When the content behind the system bars, such as a header, contrasts with the background color, the icons are hard to read. The following apps keep the primary color as the background color and show the problem:

* An app with a dark primary color and a white header shows light icons over the white header.
* An app with a light primary color and a dark header, for example in a dark theme, shows dark icons over the dark header.

To make the icons readable, use one of the following options:

* To set one style for the whole app, set `systemBars.style` in the extensibility configuration.
* To set a style for specific screens, call `SystemBars.setStyle` at runtime. For more information, refer to [Capacitor JavaScript API](#capacitor-javascript-api).

### Capacitor configuration examples

The following examples set the system bar icon color in Capacitor apps.

To show dark icons on all platforms, use the following configuration. Use it when your app's content behind the system bars is light, for example a white header:

```json
{
    "appConfigurations": {
        "systemBars": {
            "style": "light"
        }
    }
}
```

To show dark icons on iOS, and icons that follow the device appearance on Android, use the following configuration:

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

### Capacitor JavaScript API {#capacitor-javascript-api}

To change the system bar icon color while your app runs, use the `SystemBars.setStyle` function of the Capacitor SystemBars API in `@capacitor/core`. For example, use it on a screen whose header color differs from the rest of the app. In a JavaScript element, call the function through `window.Capacitor.Plugins.SystemBars`:

```javascript
if (window.Capacitor && window.Capacitor.Plugins.SystemBars) {
    window.Capacitor.Plugins.SystemBars.setStyle({ style: "LIGHT" });
}
```

The `if` statement skips the call when Capacitor isn't available, for example when the app runs in a browser.

The `style` option takes `DARK`, `LIGHT`, or `DEFAULT`. The values are uppercase and have the same meaning as the values of `systemBars.style`.

## Cordova apps

This section covers the system bars of Cordova apps. The Cordova settings for the system bars apply only to Android.

### Changes in MABS 13 for Cordova apps

Cordova apps built with MABS 13 have the following changes on Android:

* The app uses edge-to-edge display by default. The `AndroidEdgeToEdge` preference defaults to `true`. In MABS 12, it defaults to `false`. To keep the MABS 12 layout, set `AndroidEdgeToEdge` to `false`.
* With edge-to-edge display, the following settings have no visible effect. Because edge-to-edge display is the default, they have no effect unless you opt out:
    * The `NavigationBarBackgroundColor` preference
    * The `window.OSNavigationBar.setNavigationBarColor` function
    * The `window.statusbar.setBackgroundColor` function
    * The `window.statusbar.visible` property
* With edge-to-edge display and no `EdgeToEdgeGlyphTheme` preference, the navigation bar icons use the same color as the status bar icons. In MABS 12, the navigation bar icons in edge-to-edge display are always light.

On Android 15 and later, Android always draws the app window edge-to-edge. The `AndroidEdgeToEdge` preference decides whether the app adds space for the system bars around the WebView.

### Customize the system bars in Cordova apps

To configure how your Cordova app displays the system bars, follow these steps:

1. In ODC Studio, open your mobile app.

1. Select **App** > **Edit app properties**.

1. Select **Extensibility**.

1. Add the settings from the [Cordova configuration reference](#cordova-reference) to `appConfigurations`. If the module already has extensibility configurations, merge the new properties with the existing ones.

1. Publish your app and generate a new build of the mobile package.

### Cordova configuration reference {#cordova-reference}

You set the Cordova system bar settings in two places of the extensibility configuration:

* `appConfigurations.cordova.preferences.android`: the `AndroidEdgeToEdge`, `EdgeToEdgeGlyphTheme`, and `NavigationBarBackgroundColor` Cordova preferences.
* `appConfigurations.systemBars.statusBarBackgroundColor`: the status bar color.

The `systemBars.style` app configuration has no effect in Cordova apps built with MABS 12 or later.

The following table describes the settings:

| Setting | Values | Description |
| --- | --- | --- |
| `AndroidEdgeToEdge` | `true` or `false` | Whether the WebView extends behind the system bars.<br/>- `true`: The WebView extends behind the transparent system bars. The `--safe-area-inset-*` CSS variables report the size of the system bars and display cutouts.<br/>- `false`: The WebView sits between the system bars. The `--safe-area-inset-*` CSS variables return `0`.<br/>- If not set, defaults to `true` in MABS 13 and later, and to `false` in MABS 12. |
| `EdgeToEdgeGlyphTheme` | `dark` or `light` | The color of the icons and text in the status bar and the navigation bar, when `AndroidEdgeToEdge` is `true`.<br/>- `dark`: Dark icons, for light app content behind the system bars.<br/>- `light`: Light icons, for dark app content behind the system bars.<br/>- If not set, or set to another value, the icon color follows the status bar color. For more information, refer to [System bar icon color in Cordova apps](#cordova-icon-color).<br/>- Has no effect when `AndroidEdgeToEdge` is `false`. |
| `NavigationBarBackgroundColor` | `#RRGGBB` or `#00000000` | The background color of the navigation bar.<br/>- If set to `#00000000`, the navigation bar follows the device theme.<br/>- If set to any other color, the navigation bar uses that color and doesn't change when the device theme changes.<br/>- If not set, the navigation bar uses your app's primary color.<br/>- Has no effect when `AndroidEdgeToEdge` is `true`. |
| `systemBars.statusBarBackgroundColor` | `#RRGGBB` | The status bar color.<br/>- When `AndroidEdgeToEdge` is `false`, the status bar background uses this color.<br/>- When `AndroidEdgeToEdge` is `true`, the status bar is transparent. The color only sets the icon color, unless `EdgeToEdgeGlyphTheme` is set.<br/>- If not set, the status bar color is your app's primary color. |

### System bar icon color in Cordova apps {#cordova-icon-color}

Android shows dark or light icons in the system bars. When `EdgeToEdgeGlyphTheme` isn't set, the app picks the icon color from the brightness of the status bar color. The status bar color is the first of the following values that's set:

1. `systemBars.statusBarBackgroundColor`
1. `appConfigurations.backgroundColor`
1. The app's primary color, which you set in the app properties in ODC Studio

If the status bar color is light, the icons are dark. If the status bar color is dark, the icons are light. The navigation bar icons use the same color as the status bar icons.

When `AndroidEdgeToEdge` is `false`, the status bar background uses the status bar color, so the icons contrast with the background. When `AndroidEdgeToEdge` is `true`, the system bars are transparent and the icons appear over your app's content. If your app has a dark primary color and a light header, the icons are light over a light background. To make the icons readable, set `EdgeToEdgeGlyphTheme` to match the content behind the system bars.

### Cordova configuration examples

The following examples cover common system bar configurations in Cordova apps.

In MABS 13 and later, Cordova apps use edge-to-edge display without any extensibility configuration. The system bar icons follow your app's primary color. Your screens must handle the safe area insets. For more information, refer to [Safe area inset support](#safe-area-insets).

To keep edge-to-edge display and show dark icons in both system bars, use the following configuration. Use it when your app's content behind the system bars is light, for example a white header:

```json
{
    "appConfigurations": {
        "cordova": {
            "preferences": {
                "android": {
                    "EdgeToEdgeGlyphTheme": "dark"
                }
            }
        }
    }
}
```

To opt out of edge-to-edge display, use the following configuration. The WebView stays between the system bars, and the status bar and the navigation bar use your app's primary color:

```json
{
    "appConfigurations": {
        "cordova": {
            "preferences": {
                "android": {
                    "AndroidEdgeToEdge": false
                }
            }
        }
    }
}
```

To opt out of edge-to-edge display and paint the status bar and the navigation bar with custom colors, use the following configuration:

```json
{
    "appConfigurations": {
        "systemBars": {
            "statusBarBackgroundColor": "#AF9200"
        },
        "cordova": {
            "preferences": {
                "android": {
                    "AndroidEdgeToEdge": false,
                    "NavigationBarBackgroundColor": "#AF9200"
                }
            }
        }
    }
}
```

### Cordova JavaScript API

Your Cordova app can change the system bars at runtime with the following JavaScript APIs:

| API | Supported platforms | Behavior |
| --- | --- | --- |
| `window.OSNavigationBar.setNavigationBarColor` | Android | Sets the navigation bar background color. Has no effect when `AndroidEdgeToEdge` is `true`. |
| `window.statusbar.setBackgroundColor` | Android | Sets the status bar background color. Has no visible effect when `AndroidEdgeToEdge` is `true`. |
| `window.statusbar.visible` | Android | Shows or hides the status bar. Has no visible effect when `AndroidEdgeToEdge` is `true`. |

## Safe area inset support {#safe-area-insets}

<div class="info" markdown="1">

Applies to both Cordova and Capacitor apps.

</div>

To keep your app's content clear of the status bar, the navigation bar, and display cutouts such as camera notches, use the following CSS variables:

```css
--safe-area-inset-top
--safe-area-inset-bottom
--safe-area-inset-left
--safe-area-inset-right
```

On Android, the app sets these variables to the size, in CSS pixels, of the system bars and display cutouts on each edge. The variables return `0` in the following cases:

* In Cordova apps, when `AndroidEdgeToEdge` is `false`, because the WebView already sits between the system bars.
* In Capacitor apps, when the device runs an Android System WebView version earlier than 140, because the app keeps the content between the system bars.

On iOS, the app doesn't set these variables. The standard `env(safe-area-inset-*)` values report the insets instead. Some Android WebView versions report wrong values for `env(safe-area-inset-*)`. To get correct insets on every platform, use the variables with `env()` as a fallback:

```css
var(--safe-area-inset-top, env(safe-area-inset-top))
var(--safe-area-inset-bottom, env(safe-area-inset-bottom))
var(--safe-area-inset-left, env(safe-area-inset-left))
var(--safe-area-inset-right, env(safe-area-inset-right))
```

The following example applies the safe area insets to the header, content, and footer of a layout:

```css
.app-header {
    padding-top: calc(var(--space-base) + var(--safe-area-inset-top, env(safe-area-inset-top)));
}

.app-content {
    padding-left: var(--safe-area-inset-left, env(safe-area-inset-left));
    padding-right: var(--safe-area-inset-right, env(safe-area-inset-right));
}

.app-footer {
    padding-bottom: calc(var(--space-base) + var(--safe-area-inset-bottom, env(safe-area-inset-bottom)));
}
```

<div class="info" markdown="1">

OutSystems UI and Mobile UI apply the safe area insets to their layouts. If your app uses OutSystems UI and its layouts don't respect the insets, update OutSystems UI from Forge.

</div>

## Troubleshooting

The following sections describe common system bar problems and how to solve them.

### Content hidden behind the system bars

Part of your app's content appears behind the status bar or the navigation bar. To solve this problem, apply the safe area insets to your layout. For more information, refer to [Safe area inset support](#safe-area-insets).

### System bar icons hard to read

The system bar icons have the same brightness as the app content behind them. If you don't set the icon color, the app picks it from a color in your configuration, not from the header behind the icons. For more information about the color that Capacitor apps use, refer to [Default system bar icon color in Capacitor apps](#capacitor-default-style).

To solve this problem, set the icon color to contrast with your content:

* In Capacitor apps, set `systemBars.style`. Use `light` for dark icons, or `dark` for light icons. To set the icon color for specific screens, call `SystemBars.setStyle`.
* In Cordova apps, set the `EdgeToEdgeGlyphTheme` preference to `dark` or `light`.

### Status bar color doesn't change

The status bar keeps its color after you set a status bar color. To solve this problem, check the following:

* In Capacitor apps, the system bars have no background color. Your app's content shows behind the system bars.
* In Cordova apps, the status bar color applies only when `AndroidEdgeToEdge` is `false`.
* The color uses the `#RRGGBB` format.
* You generated and installed a new build after you changed the extensibility configuration.

### Safe area inset variables always return zero

The `--safe-area-inset-*` CSS variables return `0` or aren't set. The following are the causes:

* In Cordova apps, `AndroidEdgeToEdge` is `false`. This is the expected behavior.
* In Capacitor apps, the device runs an Android System WebView version earlier than 140. Update Android System WebView on the device.
* On iOS, the app doesn't set the variables. Use `env(safe-area-inset-*)` as a fallback.

## Related resources

For more information about mobile app configurations and CSS, refer to the following resources:

* [Extensibility configurations reference](extensibility-app-reference.md)
* [Best practices for app lifecycle, navigation, and deep linking](../best-practices/best-practices-app-lifecycle-navigation.md)
* [MDN: CSS env() function](https://developer.mozilla.org/en-US/docs/Web/CSS/env)
* [Capacitor: System Bars API](https://capacitorjs.com/docs/apis/system-bars)

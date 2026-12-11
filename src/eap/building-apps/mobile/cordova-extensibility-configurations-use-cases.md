---
guid: f87890c8-0e38-443b-85be-38be20882571
locale: en-us
summary: Cordova extensibility configurations for OutSystems Developer Cloud (ODC) show JSON use cases for plugins, secrets, images, and deep links.
figma:
coverage-type:
  - apply
  - understand
topic:
  - app-extensibility-use-cases
app_type: mobile apps
platform-version: odc
audience:
  - Developer
  - Tech lead
tags:
  - Cordova
  - Extensions
  - JavaScript
  - Mobile app
  - Plugins
  - Settings
outsystems-tools:
  - odc studio
helpids:
isautopublish: true
---

# Cordova-based extensibility configurations use cases

<div class="info" markdown="1">

Applies only to Cordova-based apps.

</div>

Extensibility configurations allows you to customize and enhance mobile app functionality beyond the default settings available in the **Mobile** tab. By leveraging JSON-based configurations, you can define runtime behaviors, modify build-time settings, and integrate advanced features tailored to specific app requirements.

For detailed information about configuring and managing mobile and extensibility settings, refer to [Configuring mobile apps](configuring-mobile-apps.md).

With extensibility configurations, you can:

* Customize app properties such as orientation, splash screens, and status bars.
* Integrate and configure mobile plugins for extended functionality.
* Define permissions and deep link behaviors.
  
## Sample use cases

Here are some use cases of the JSON and how you can change behavior of your mobile app.

### Lock the screen orientation

The value is hard-coded and locks the screen to portrait.

    {
    (...)
        "preferences": {
            "global": [{
                "name": "orientation",
                "value": "portrait"
            }]
        }
    (...)
    }

### Allow navigation to other hosts

In apps built with MABS 13 or later, the main WebView only loads pages from the app's own host. A **RedirectToURL** destination or a link that points to another host opens in the device's default browser. On iOS, an iframe that points to another host stays blank.

To allow other hosts, use `network.allowNavigation` in the universal extensibility configurations schema. If your app still uses the Cordova-based schema, [migrate it to the universal schema](migrate-cordova-schema.md) first. For more information, refer to [allowNavigation](extensibility-configurations/extensibility-app-reference.md#allow-navigation).

### Define a custom variable

You can define a variable in **Extensibility** > **Extensibility Settings** and reference it.

    {
    (...)
        "preferences": {
            "global": [{
                "name": "MySampleSetting",
                "value": $extensibilitySettings.MobileAppSetting1
            }]
        }
    (...)
    }

### Define a private git repository for a custom mobile plugin

You can use secrets to add private data to the JSON of a plugin or app.

For example, you may need to point to a private git repository accessed by a token. To do this:

1. Define, `MyRepoXWithToken`, for example, as the setting for the `url` of the plugin:

        {
        (...)
            "plugin": {
                "url": $extensibilitySettings.MyRepoXWithToken
            }
        (...)
        }

1. Mark it as a secret and set its value with your secret, for example `"https://[TOKEN]@github.com/OutSystems/cordova-plugin-camera.git#v1"`

You could also use a secret to use an API key on a preference on a plugin, for example.

### Reference an image

You can also reference images in the JSON file.

    {
    (...)
        "icons": {
            "android": [{
                "resource": $images.Logo,
                "density": "ldpi"
            }]
        }
    (...)
    }

### Customize deeplink behavior {#customize-deeplink-behavior}

How you customize deeplink behavior depends on the MABS version that builds the app.

#### Deeplink behavior in apps built with MABS 13 or later {#deeplinks-mabs-13}

In Cordova apps built with MABS 13 or later, deeplinks work the same way as in Capacitor apps. By default, the app navigates to the deeplink URL. To customize this behavior, define the `window.handleOpenURL` function in a script that you add to the app's **Required Scripts** property. The app loads these scripts at startup, so the function is defined even when a deeplink opens the app from a cold start. When this function is defined, the app calls it with the deeplink URL as its argument, instead of navigating. For more information about scripts, refer to [Use JavaScript code from an external library](../../integration-with-systems/javascript/use-external-lib.md).

```javascript
window.handleOpenURL = function (url) {
    // Your custom logic here
}
```

The app calls the function once for each deeplink. To also navigate to the deeplink URL, navigate from the function, before any code that blocks:

```javascript
window.handleOpenURL = function (url) {
    // Your custom logic here
    OutSystemsApp.public.Navigation.navigateTo(url, 1, false);
}
```

The app handles only deeplinks that use the app's URL scheme and have the app name as the host. A deeplink without a path, such as `myscheme://MyApp`, opens the app's home screen.

In these apps, the `deeplinksHandler` app configuration and the `DeepLinksHandlerType` preference have no effect.

#### Deeplink behavior in apps built with MABS 12 or earlier {#deeplinks-mabs-12}

In Cordova apps built with MABS 12 or earlier, you can customize the deeplink behavior using the `deeplinksHandler` under `appConfigurations` in the [App extensibility configuration JSON schema](extensibility-configurations/extensibility-app-reference.md). The preference can have the following values:

* `default`: performs a screen navigation to the URL the default behavior.
  
* `event`: fires an event to the `OSDeepLinksHandlerChannel` and does not navigate.
  
* `function`: calls the `handleOpenURL` function and does not navigate.

* `legacy`: loads the URL in the webview directly, which performs a page reload (the behavior from MABS 8 and earlier)

Example using `function`:

```json
{
    "preferences": {
        "global": [
            {
                "name": "DeepLinksHandlerType",
                "value": "function"
            }
        ]
    }
}
```

In order to use the `event` and `function` options, the specific handler must be defined in a script loaded by the app module.

Example for `event`:

```
var channel = cordova.require("cordova/channel");
if (channel) {
    channel.OSDeepLinksHandlerChannel.subscribe(function (url) {
        ...
    });
}
```

Example for `function`:

```
window.handleOpenURL = function (url) {
    ...
}
```

#### Migrate deeplink handling to MABS 13 {#migrate-deeplinks-mabs-13}

When you build a Cordova app with MABS 13 or later, the app ignores the deeplink settings from MABS 12 or earlier. Check how your app handles deeplinks and update it as follows:

* **`event`**: The app no longer sends deeplinks to the `OSDeepLinksHandlerChannel` subscribers, and no error appears. The app navigates to the deeplink URL instead. Move the logic of your subscriber to the `window.handleOpenURL` function.
* **`function`**: No change is needed. The app keeps calling the `window.handleOpenURL` function.
* **`default` with a `window.handleOpenURL` function defined**: The app calls the function and no longer navigates to the deeplink URL. To keep the default navigation, remove the function, or navigate from it as shown in [Deeplink behavior in apps built with MABS 13 or later](#deeplinks-mabs-13).
* **`legacy`**: The app no longer reloads with the deeplink URL. It navigates to the deeplink URL, or calls the `window.handleOpenURL` function if it's defined.

The app handles only deeplinks that use the app's URL scheme. Deeplinks without a path, such as `myscheme://MyApp`, open the app's home screen.

To make this change available for the users, [publish and generate a new mobile application](creating-mobile-package.md) and distribute it.

## Related resources

* [Extensibility configuration JSON schema](extensibility-configurations-json-schema.md)
  
* [Cordova-based extensibility configuration JSON schema](legacy-extensibility-configuration.md)

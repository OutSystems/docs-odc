---
guid: ec332b4f-d0ce-48dc-b76b-55fad72d3633
locale: en-us
summary: Replace the default icon of your ODC mobile app with a custom icon, and set Android adaptive and iOS layered icons for Capacitor apps.
figma:
coverage-type:
  - remember
  - apply
  - unblock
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
  - iOS
  - Mobile app
  - Troubleshooting
outsystems-tools:
  - odc studio
  - odc portal
isautopublish: true
---

# Modify the app icon

<div class="info" markdown="1">

Applies only to mobile apps.

</div>

The app icon identifies your app on the device home screen, in the app switcher, and in the ODC Portal. When you create a mobile app, OutSystems Developer Cloud (ODC) assigns a default icon. You can replace it with your own image to match your branding. For Capacitor apps, you can also set an [Android adaptive icon and an iOS layered icon](#adaptive-layered-icons).

## Set a custom app icon {#set-custom-app-icon}

The recommended way to set a custom icon in ODC is through the app properties. You upload a single image, and ODC generates all the icon sizes and densities that Android and iOS require. This applies to both Capacitor and Cordova builds.

Use this approach when a single image meets your branding needs. If you build a Capacitor app and need the icon to adapt to the Android launcher shape and theme, or to the iOS appearances, [set adaptive and layered icons](#adaptive-layered-icons) instead.

To replace the default icon with your own image, follow these steps:

1. Go to ODC Studio.
1. Click your app name to open the **Edit app properties** dialog.
1. On the **General** properties, select the **Details** page.
1. Next to **Icon**, select **Upload image**, then upload your icon image.  
   Ensure the image meets the [icon requirements](#icon-requirements).
1. Publish the app.
1. To make the icon available to end users, [generate a new mobile package](creating-mobile-package.md) and distribute it.

<div class="info" markdown="1">

Changing the icon requires a new build. The updated icon reaches end users only after you regenerate the mobile package and they install the new version.

</div>

## Icon requirements {#icon-requirements}

To make sure the icon renders correctly across devices, the image you upload must meet the following requirements:

* **Format**: PNG
* **File size**: 1024 * 1024 px up to 512 KB
* **Shape**: square, so ODC can scale it without distortion

For related branding settings, such as the **Primary color** refer to [Details settings](../libraries/app-lib-properties-edit.md#app-details).

## Reuse the app icon on the splash screen

You can display the app icon at the center of the splash screen. The way you configure this depends on the app type:

* For Capacitor apps, set the **Branding image** to **App icon** on the **Splash screen** page of **Edit app properties**. For detailed information, refer to [Set branding options](configure-splash-screen.md#set-branding).

## Set adaptive and layered icons for Capacitor apps {#adaptive-layered-icons}

<div class="info" markdown="1">

Applies only to Capacitor apps built with MABS 13 or later.

</div>

Adaptive and layered icons are platform-specific icon formats. Instead of a single fixed image, you provide the icon as separate layers or appearances, and the operating system decides how to display it. The device applies its own mask, theme, or appearance, so the icon matches the other icons on the device.

To control how your icon looks when Android masks or themes it, or in the iOS **Default**, **Dark**, and **Mono** appearances, set platform-specific icons in the app extensibility configuration:

* **Android adaptive icon**: An icon built from separate layers. The foreground layer contains your logo, and the background layer is an image or a solid color. An optional monochrome layer provides a single-color version of the logo. Android launchers apply a mask to the layers, which gives the icon the shape that the device uses, such as a circle or a rounded square. On Android 13 or later, launchers also tint the monochrome layer to match the device theme. All Android versions that MABS 13 supports display the adaptive icon. ODC still requires the **Icon** in the app properties to build the app.
* **iOS layered icon**: An icon you create in Apple's Icon Composer, with all its appearances in one file. iOS 26 renders it with the Liquid Glass material. Xcode generates the icons that earlier iOS versions require from the same file, so the layered icon replaces the **Icon** in the app properties on all iOS versions.

You can set one platform and keep the **Icon** in the app properties for the other.

### Prepare the icon files {#prepare-icon-files}

Before you edit the extensibility configuration, create the icon files for each platform you want to customize.

For an Android adaptive icon, create an image for each layer you want to use. Each layer image must meet the following requirements:

* **Format**: PNG, SVG, or another common image format.
* **Shape**: Square.
* **Size**: At least 432 x 432 px for a raster image, such as a PNG. An SVG image can have any size.
* **Layout**: Designed on the 108 x 108 dp adaptive icon canvas, with the important content inside the central 66 x 66 dp safe zone. ODC uses the images as they are and doesn't pad them.

For more information about designing the layers, refer to [Adaptive icons](https://developer.android.com/develop/ui/views/launch/icon_design_adaptive) in the Android documentation.

<div class="warning" markdown="1">

If you set a foreground image, a background image, or a background color, the adaptive icon contains only the layers you set. ODC doesn't fill a missing layer from the **Icon** in the app properties. For example, if you set only a background color, the icon shows a solid color without your logo. To show your logo, set a foreground image. If you set none of these three properties, ODC uses the **Icon** in the app properties as the foreground.

</div>

For an iOS layered icon, create the icon in [Icon Composer](https://developer.apple.com/icon-composer/) and save it as an `.icon` file. Icon Composer saves the icon as a folder, so compress the `.icon` folder into a `.zip` file. ODC also accepts `.tar` and `.tgz` files. The compressed file must contain exactly one `.icon` folder.

### Add the icons to the app {#add-icons-to-app}

To add the icons to your app and reference them in the extensibility configuration, follow these steps:

1. Go to ODC Studio and open the app.
1. For an Android adaptive icon, on the **Interface** tab, right-click the **Images** folder, select **Import image**, and import each layer image.
1. For an iOS layered icon, on the **Data** tab, right-click the **Resources** folder, select **Import Resource**, and import the compressed icon file. Then, on the resource properties, set **Deploy Action** to **Deploy to Target Directory**.  
    ODC can't find the resource during the build with any other deploy action.
1. Click your app name to open the **Edit app properties** dialog, and select **Extensibility settings**.  
    For more information about the extensibility editor, refer to [Configure extensibility configurations](configuring-mobile-apps.md#configure-extensibility).
1. In the JSON editor, add the `icons` build configuration that references your files, using the image and resource names in your app. The following example sets an Android adaptive icon with a foreground image, a solid background color, and a monochrome image for themed icons, and an iOS layered icon:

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

1. Publish the app.
1. To make the icons available to end users, [generate a new mobile package](creating-mobile-package.md) and distribute it.

For the full list of properties and how ODC combines the layers, refer to [`icons` in the app extensibility configuration JSON schema](extensibility-configurations/extensibility-app-reference.md#icons).

## Troubleshoot icon errors

The build errors depend on which icon ODC can't use.

### App icon errors {#app-icon-errors}

If the build fails because the platform can't parse the image you uploaded, you might see one of the following errors:

* [OS-MABS-CST-500000](https://www.outsystems.com/tk/redirect?g=71820c70-522c-475b-924f-921ef32accba): `This icon file is not supported, choose another one.`
* [OS-MCO-50014](https://www.outsystems.com/tk/redirect?g=393dcf10-53b3-4775-aab1-20c8cd907a13): `The app icon is invalid.`

Confirm that the icon meets the [icon requirements](#icon-requirements), then publish and build again.

### Adaptive and layered icon errors {#adaptive-layered-icon-errors}

If the build fails because of an adaptive or layered icon file, the build log shows one of the following errors:

* [OS-MABS-PRJ-40005](https://www.outsystems.com/tk/redirect?g=6de9ba19-67d0-4fcd-bbd8-a4ed86b02677): `Image for adaptive icon <Layer> must be square and at least 432x432 pixels, but is <Actual>.`
* [OS-MABS-PRJ-40006](https://www.outsystems.com/tk/redirect?g=c06ca0df-1030-4246-a043-8c46dd2de143): `The iOS layered icon couldn't be used: <Reason>`
* [OS-MABS-PRJ-50001](https://www.outsystems.com/tk/redirect?g=e0901a8c-130c-440d-a711-1ed1f1ef5ff9): `The project configuration is invalid. If the problem persists, open a support case.` For example, ODC can't find a layer image file or the **Icon** in the app properties.

After you fix the file or reference, publish and build again. For more information about the icon files, refer to [Prepare the icon files](#prepare-icon-files).

## Related resources

The following resources provide more detail on configuring mobile apps:

* [Configure mobile apps](configuring-mobile-apps.md)
  
* [Customize the splash screen](configure-splash-screen.md)
  
* [Create mobile app package](creating-mobile-package.md)
  
* [App extensibility configuration JSON schema](extensibility-configurations/extensibility-app-reference.md#icons)
  
* [Details settings](../libraries/app-lib-properties-edit.md#app-details)

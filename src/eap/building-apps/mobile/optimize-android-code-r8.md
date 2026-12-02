---
summary: Reduce the DEX code size of your Android mobile apps with R8 code optimization in MABS, and add keep rules when optimized builds fail.
tags:
  - Android
  - Capacitor
  - Cordova
  - Mobile app
  - Optimization
  - Plugins
  - Troubleshooting
locale: en-us
guid: e2578702-de19-463d-9c7b-9bd8c440947a
app_type: mobile apps
platform-version: odc
figma:
audience:
  - Developer
  - Tech lead
outsystems-tools:
  - odc studio
coverage-type:
  - apply
  - unblock
topic:
  - optimize-android-code
  - r8-keep-rules
isautopublish: true
---

# Optimize Android code with R8

<div class="info" markdown="1">

Applies to Android Release and Google Play builds of Cordova and Capacitor mobile apps, built with MABS 12.1 or later. Debug builds ignore code optimization.

</div>

From February 2027, Google Play requires apps with more than 10 MB of DEX code to reach at least 25% shrinking, 25% optimization, and 25% obfuscation. DEX code is the compiled Java and Kotlin code inside the APK or AAB file. Apps that don't comply can lose full publishing capability and visibility on Google Play.

To meet the requirement, MABS uses R8, the standard Android code optimizer. R8 removes unused code, optimizes the remaining code, and obfuscates it by renaming classes, methods, and fields to short names.

This article explains how to control code optimization, how to add keep rules for code that R8 breaks, and how to troubleshoot crashes in optimized builds.

## Code optimization defaults by MABS version {#optimization-defaults}

The default for code optimization depends on the MABS version that builds your app. The following table compares the defaults.

| | MABS 12.1 | MABS 13 |
| :---- | :---- | :---- |
| Code optimization (`minifyEnabled`) | Off by default. You opt in. | On by default. You opt out. |
| Default keep rules for the shell and core plugins | Included | Included |

To meet the Google Play requirement with MABS 13, create a **Release** or **Google Play** build as usual. R8 runs automatically on these builds, and you don't change the extensibility configuration of your app. In MABS 12.1, turn on code optimization first. For more information, refer to [Turn code optimization on or off](#toggle-optimization).

Before the build, update the plugins that your app uses. For more information, refer to [Plugin versions that include R8 keep rules](#plugin-versions).

After the build, test the app on a device. R8 can rename or remove code that your app reaches by name at runtime, so test the flows that use plugins, such as camera, barcode, push notifications, payments, health, and local storage, and the flows that use your own plugins. If a flow fails in the optimized build, refer to [Keep rules for code that R8 can't trace](#keep-rules).

## Plugin versions that include R8 keep rules {#plugin-versions}

Supported OutSystems plugins include their own keep rules from the versions in the following table. Update the plugins that your app uses to these versions or later before you create an optimized build. Plugins that aren't in the table don't need an update for R8.

The versions apply to MABS 12.1 or later. If the MABS version that builds your app requires a higher plugin version, use the higher version.

The following table lists the minimum plugin versions for ODC apps.

| Plugin | Minimum version |
| :---- | :---- |
| Barcode | 2.2.3 |
| Camera | 2.0.5 |
| Ciphered Local Storage | 1.2.1 |
| Firebase Analytics | 1.7.3 |
| Firebase Cloud Messaging | 3.3.3 |
| Firebase Crashlytics | 1.5.4 |
| Firebase Performance | 1.4.2 |
| HealthFitness | 2.0.3 |
| KeyStore | 1.4.1 |
| Location | 2.3.4 |
| OneSignal | 1.2.3 |
| Payments | 1.2.1 |
| Touch ID | 1.4.1 |

## Turn code optimization on or off {#toggle-optimization}

Use the `minifyEnabled` property of the universal extensibility configuration schema, or the `OSAndroidMinifyEnabled` preference of the Cordova-based schema. Set the value to `false` in MABS 13 to turn off code optimization. Set the value to `true` in MABS 12.1 to turn it on.

Turn code optimization off only when you must, for example while you investigate a crash, or for an app that you don't distribute through Google Play. An app without code optimization is back under the Google Play requirement.

To change the setting, do the following:

1. In ODC Studio, open your app, select **Edit app properties**, and then select the **Extensibility** tab.

1. Add the setting that matches your configuration schema.

    For the universal schema, use `minifyEnabled`:

    ```javascript
    {
        "buildConfigurations": {
            "optimizations": {
                "android": {
                    "minifyEnabled": false
                }
            }
        }
    }
    ```

    For the Cordova-based schema, use `OSAndroidMinifyEnabled`. Capacitor apps don't support this schema:

    ```javascript
    {
        "preferences": {
            "android": [
                {
                    "name": "OSAndroidMinifyEnabled",
                    "value": false
                }
            ]
        }
    }
    ```

1. Create a **Release** or **Google Play** build of the app and test the app on a device.

### Rules for the values {#value-rules}

Follow these rules when you set the optimization properties:

* Use JSON booleans. Use `true`, not `"true"`. A string fails the build with an extensibility configuration error.
* Setting names are case-sensitive. A name with different casing, such as `osandroidminifyenabled`, is treated as an ordinary preference and has no effect.
* In the universal schema, an empty string is an error. In the Cordova-based schema, an empty value counts as not set.
* In the Cordova-based schema, you can put a preference under `preferences.global` or `preferences.android`. If both are set, `android` wins, unless its value is empty. If the same preference appears twice in one section, the last non-empty entry wins.
* In the universal schema, `OSAndroid*` preferences have no effect. Use `buildConfigurations.optimizations.android` instead.
* Capacitor apps must use the universal schema. If the app or any library uses the Cordova-based schema, the Capacitor build fails with the error `OS-MCO-40006`.
* Only the app can turn code optimization on or off. Libraries can only add keep rules.
* Don't control code optimization with a Gradle build action. A build action that sets `minifyEnabled` overrides these settings and isn't supported.

## Troubleshoot crashes in optimized builds {#troubleshoot-optimized-crashes}

An optimized build produces obfuscated stack traces with short names such as `a.b.c`. The `mapping.txt` file that R8 generates translates these names back to real class and method names. You get the file from the source code download of any Release or Google Play build where R8 ran. R8 runs by default in MABS 13, and in MABS 12.1 when you turn on code optimization.

To read an obfuscated stack trace, do the following:

1. Download the source code of the build and extract the `mapping.txt` file from the `proguard/` folder.

1. Save the obfuscated stack trace in a text file, for example `stacktrace.txt`.

1. Run the Android retrace tool from the `cmdline-tools/latest/bin/` folder of the Android SDK:

    ```
    retrace mapping.txt stacktrace.txt
    ```

1. Add a keep rule for the class, method, or field that the deobfuscated stack trace names. For more information, refer to [Write a keep rule](#write-rule).

Fix the crash with a keep rule, not by turning off code optimization. To confirm that R8 causes a crash, set `minifyEnabled` or `OSAndroidMinifyEnabled` to `false` temporarily and create a new build.

## Keep rules for code that R8 can't trace {#keep-rules}

R8 starts from the app's entry points and follows direct references in the Java and Kotlin code. It removes code that it can't see being used, and renames the remaining classes, methods, and fields to short names. Some code is reached by name at runtime instead of by a direct reference, so R8 can't see the connection. This includes the following code:

* A plugin or native bridge that looks up a class, method, or field by a name written as text.
* Code that native C or C++ libraries call.
* Data classes that are converted to or from JSON by field name.

When R8 renames or removes this code, the lookup by name fails at runtime. A keep rule tells R8 to leave a class, method or field unchanged, with its original name, so the lookup keeps working.

### When you need keep rules {#keep-rules-needed}

Most apps don't need custom keep rules. The OutSystems shell and core plugins include default keep rules, and supported OutSystems plugins bring their own. You need keep rules in the following cases:

* **You use an older version of a supported plugin that doesn't include keep rules:** Upgrade the plugin to the version in [Plugin versions that include R8 keep rules](#plugin-versions), or add the plugin rules to your app.
* **You maintain your own plugin or library, and its native code is reached by name:** Put the rules in the plugin, not in each app that uses it. Capacitor plugins use `consumerProguardFiles`. Cordova plugins use a Gradle script that the `plugin.xml` file references with `<framework ... type="gradleReference"/>`.

For a Cordova plugin, follow these requirements:

* Write the rules inline in the Gradle script, because Cordova copies only the script.
* Write the rules file outside the `build/` folder, for example under `.gradle/`.
* Apply the rules only to the app module, `com.android.application`.

### Signs of a missing keep rule {#missing-rule-signs}

The following symptoms appear only in release builds:

* A `ClassNotFoundException`, `NoSuchMethodException`, or `NoSuchFieldException` error.
* A plugin call that fails or does nothing.
* JSON with keys such as `a` and `b` instead of the real field names.

### Write a keep rule {#write-rule}

Keep rules use the standard ProGuard and R8 syntax. The following rule keeps every class in the `com.example.myplugin` package and its sub-packages, with all their fields and methods, under their original names:

```
-keep class com.example.myplugin.** { *; }
```

Without `{ *; }`, R8 keeps the class but can still remove its constructors and methods.

To find the class to keep, read the error and the stack trace. They name the class, method, or field that went missing. For more information about reading an obfuscated stack trace, refer to [Troubleshoot crashes in optimized builds](#troubleshoot-optimized-crashes).

Avoid global flags. The flags `-dontobfuscate`, `-dontoptimize`, `-dontshrink`, `-allowaccessmodification`, `-repackageclasses`, and `-flattenpackagehierarchy` change the whole app, whichever module sets them. The first three can drop the app below the Google Play thresholds. The build doesn't warn about these flags. To find where a flag comes from, download the source code of the build and check the R8 `configuration.txt` file. The file lists the merged rules from every source.

Directives that take a file path aren't supported. Builds that use them fail or behave unexpectedly. The unsupported directives are `-include`, `-applymapping`, `-obfuscationdictionary`, `-classobfuscationdictionary`, `-packageobfuscationdictionary`, `-printmapping`, `-printusage`, `-printseeds`, and `-printconfiguration`.

The build doesn't check ProGuard syntax. R8 reports syntax errors in the build log.

## Add keep rules to your app {#app-keep-rules}

Add keep rules to your app when an optimized build fails because R8 renamed or removed code that your app needs. You don't add a rules file to the app. You pass the rules as one Base64 string in the extensibility configuration, and the build converts the string back into a rules file.

To add keep rules to your app, do the following:

1. Write the rules in a text file, for example `rules.pro`.

1. Encode the file in Base64 as a single line. Use the standard alphabet with `=` padding and no line breaks. Some `base64` tools, such as the one on Linux, wrap their output at 76 characters, and a wrapped value fails validation, so remove the line breaks.

    On macOS and Linux, run the following command:

    ```
    base64 -i rules.pro | tr -d '\n'
    ```

    On Windows PowerShell, run the following command:

    ```
    [Convert]::ToBase64String([IO.File]::ReadAllBytes("rules.pro"))
    ```

1. Paste the encoded text in the `proguardRules` property of the universal schema, or in the `OSAndroidProguardRules` preference of the Cordova-based schema, in the extensibility configuration of your app.

1. In MABS 12.1, also set `minifyEnabled` or `OSAndroidMinifyEnabled` to `true`. Otherwise, the rules have no effect. In MABS 13, code optimization is on by default, so the rules apply as they are.

1. Create a **Release** or **Google Play** build and test the flows that failed.

### Example of keep rules in the app configuration {#app-rules-example}

The following `rules.pro` file keeps a plugin package whose classes are looked up by name at runtime. Change the package name to the package of your plugin.

```
# Plugin classes looked up by name at runtime: keep the whole package
-keep class com.example.myplugin.** { *; }
```

Running `base64 -i rules.pro | tr -d '\n'` on this file returns the following single line:

```
IyBQbHVnaW4gY2xhc3NlcyBsb29rZWQgdXAgYnkgbmFtZSBhdCBydW50aW1lOiBrZWVwIHRoZSB3aG9sZSBwYWNrYWdlCi1rZWVwIGNsYXNzIGNvbS5leGFtcGxlLm15cGx1Z2luLioqIHsgKjsgfQo=
```

To check a value, decode it and compare the result with your file. Replace `ENCODED_VALUE` with the Base64 string:

```
echo 'ENCODED_VALUE' | base64 -d
```

The following app configuration for the universal schema turns on code optimization and adds the keep rules:

```javascript
{
    "buildConfigurations": {
        "optimizations": {
            "android": {
                "minifyEnabled": true,
                "proguardRules": "IyBQbHVnaW4gY2xhc3NlcyBsb29rZWQgdXAgYnkgbmFtZSBhdCBydW50aW1lOiBrZWVwIHRoZSB3aG9sZSBwYWNrYWdlCi1rZWVwIGNsYXNzIGNvbS5leGFtcGxlLm15cGx1Z2luLioqIHsgKjsgfQo="
            }
        }
    }
}
```

The following app configuration for the Cordova-based schema does the same:

```javascript
{
    "preferences": {
        "android": [
            {
                "name": "OSAndroidMinifyEnabled",
                "value": true
            },
            {
                "name": "OSAndroidProguardRules",
                "value": "IyBQbHVnaW4gY2xhc3NlcyBsb29rZWQgdXAgYnkgbmFtZSBhdCBydW50aW1lOiBrZWVwIHRoZSB3aG9sZSBwYWNrYWdlCi1rZWVwIGNsYXNzIGNvbS5leGFtcGxlLm15cGx1Z2luLioqIHsgKjsgfQo="
            }
        ]
    }
}
```

## Add keep rules to a library {#library-keep-rules}

When a library wraps a plugin that you can't change, such as a Forge component, add the keep rules to the library once instead of to each app. Every app that uses the library gets the rules. If you own the plugin, ship the rules inside the plugin instead.

To add the rules, set the `proguardRules` property of the universal schema, or the `OSAndroidProguardRules` preference of the Cordova-based schema, in the **Extensibility Configurations** property of the library. Encode the rules in Base64 as you do for an app.

Only the app turns code optimization on or off. The `minifyEnabled` property and its `OSAndroidMinifyEnabled` version don't apply to libraries. The library rules apply only when code optimization is on in the app. If a library sets `minifyEnabled` in the universal schema, the build fails with the error `OS-MCO-40004`. If a library sets `OSAndroidMinifyEnabled` in the Cordova-based schema, MABS ignores the value and doesn't report an error.

For example, a library wraps a plugin that uses a vendor SDK, and the SDK looks up its classes by name at runtime. The library keeps the SDK classes with the following rule:

```javascript
{
    "buildConfigurations": {
        "optimizations": {
            "android": {
                "proguardRules": "LWtlZXAgY2xhc3MgY29tLmV4YW1wbGUudmVuZG9yc2RrLioqIHsgKjsgfQo="
            }
        }
    }
}
```

The following library configuration for the Cordova-based schema does the same:

```javascript
{
    "preferences": {
        "android": [
            {
                "name": "OSAndroidProguardRules",
                "value": "LWtlZXAgY2xhc3MgY29tLmV4YW1wbGUudmVuZG9yc2RrLioqIHsgKjsgfQo="
            }
        ]
    }
}
```

## Check the applied rules {#applied-rules}

The build combines all keep rules into one file, `proguard/os-proguard-rules.pro`. The rules of the app come first, followed by the rules of each library under its own header:

```
# --- app ---
# Plugin classes looked up by name at runtime: keep the whole package
-keep class com.example.myplugin.** { *; }

# --- library MyPluginWrapper ---
-keep class com.example.vendorsdk.** { *; }
```

To check the result, download the source code of the build and open the `proguard/` folder. The folder contains the following files:

* `proguard.config.json` lists only the settings that the app set explicitly, under the key `minifyEnabled`. It doesn't show defaults, so in MABS 13 it doesn't contain `minifyEnabled` unless you set `minifyEnabled` or `OSAndroidMinifyEnabled` in the app.
* `os-proguard-rules.pro` has all the keep rules that MABS combined. The file exists only if the app or a library supplied rules.
* `mapping.txt`, `seeds.txt`, `usage.txt`, and `configuration.txt` are R8 outputs. In MABS 13, the folder also has `configanalyzer.html`, the R8 Configuration Analyzer report. Open it in a browser to see how much code each keep rule keeps, and to find rules that are too broad, unused, or duplicated.

If the app sets nothing and no library supplies rules, the `proguard/` folder doesn't contain the configuration and rules files. The defaults still apply.

## Build errors for optimization settings {#build-errors}

The following table lists the errors that invalid optimization settings cause in ODC builds.

| Situation | Capacitor apps | Cordova apps |
| :---- | :---- | :---- |
| `minifyEnabled` isn't a JSON boolean, or the rules aren't valid Base64 | `OS-MCO-40004` | `OS-MCO-40004` |
| The app or a library uses the Cordova-based schema | `OS-MCO-40006` | No error |
| A library sets `minifyEnabled` | `OS-MCO-40004` | `OS-MCO-40004` in the universal schema, ignored in the Cordova-based schema |

## If the app doesn't meet the Google Play thresholds {#below-thresholds}

R8 usually reaches the Google Play thresholds with the default configuration. If the app stays below them, check the following:

* **Code optimization is on.** In MABS 13, make sure the app doesn't set `minifyEnabled` or `OSAndroidMinifyEnabled` to `false`. In MABS 12.1, set it to `true`.
* **No rule turns off a whole R8 step.** The `-dontshrink`, `-dontoptimize`, and `-dontobfuscate` flags apply to the whole app, even when only one plugin sets them. Remove them from the app and library rules. For more information, refer to [Write a keep rule](#write-rule).
* **Keep rules are as narrow as possible.** A rule such as `-keep class com.example.** { *; }` keeps a whole package unchanged. Keep only the classes and members that are looked up by name. If the code only needs its original names, use `-keepnames` instead of `-keep`, so that R8 can still remove the unused code.
* **In MABS 13, check the R8 Configuration Analyzer.** Open `configanalyzer.html` from the `proguard/` folder to find the rules that keep the most code.

If the app still doesn't meet the thresholds, contact OutSystems Support.

## Related resources {#related-resources}

For more information about the ProGuard and R8 syntax, refer to the following resources:

* [Add keep rules](https://developer.android.com/topic/performance/app-optimization/add-keep-rules) from Android Developers
* [ProGuard manual: keep options and class specifications](https://www.guardsquare.com/manual/configuration/usage) from Guardsquare

For more information about the extensibility configuration, refer to the following pages:

* [App extensibility configurations JSON schema](extensibility-configurations/extensibility-app-reference.md)
* [Library extensibility configurations JSON schema](extensibility-configurations/extensibility-lib-reference.md)
* [Cordova-based extensibility configurations JSON schema](legacy-extensibility-configuration.md)

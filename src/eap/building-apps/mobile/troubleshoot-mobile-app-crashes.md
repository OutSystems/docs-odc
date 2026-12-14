---
guid: da646a90-094a-4f51-a6df-8e32205a3291
locale: en-us
summary: Find crash details for ODC mobile apps in store consoles, and learn what unexpected shutdown records in ODC Portal logs mean.
figma:
coverage-type:
  - understand
  - apply
  - unblock
app_type: mobile apps
platform-version: odc
audience:
  - Developer
  - Tech lead
topic:
  - diagnose-mobile-crashes
  - shutdown-records
tags:
  - Android
  - Debugging
  - iOS
  - Logging
  - Mobile app
  - Monitoring
  - Troubleshooting
outsystems-tools:
  - odc portal
helpids:
isautopublish: true
---

# Find and troubleshoot crashes in your mobile app

When your mobile app stops on a user's device, the information about what happened is spread across several places. Use the following sources to find out whether the app crashed and why:

* **ODC Portal logs**: From MABS 13, mobile apps log an unexpected shutdown record after the app ends while in use. The record tells you that the app stopped, but not why.
* **Store consoles**: Google Play Console, Xcode Organizer, and App Store Connect collect crash reports from apps that users install through the stores and their test tracks.
* **Firebase Crashlytics plugin**: If you add the [Firebase Crashlytics plugin](../../integration-with-systems/mobile-plugins/firebase-plugin/intro.md) to your app, it sends crash reports to the Firebase console.
* **Native debugging tools**: Logcat in Android Studio and Xcode show crashes on your test devices.

## Unexpected shutdown records in ODC Portal logs {#unexpected-shutdown-records}

<div class="info" markdown="1">

Applies to mobile apps built with MABS 13 or later.

</div>

An **unexpected shutdown record** is an **Error** log that your mobile app sends to the ODC Portal when its previous session ended while the app was in use. The app is in use when it's in the foreground on the device. Every unexpected shutdown record has the following fixed message:

`The app stopped unexpectedly the last time it was in use. For details, see Google Play Console or App Store Connect.`

The cause of the shutdown can be a crash, the operating system stopping the app because it used too much memory or stopped responding, or the device battery running out. The record doesn't tell you which of these happened.

The app detects unexpected shutdowns in every build, including Debug and Development builds and apps that run in a simulator or emulator. Records from your test devices appear in the logs together with records from your users.

### Find unexpected shutdown records in the ODC Portal {#find-records}

To find unexpected shutdown records, go to **Monitor** > **Logs** in the ODC Portal. Filter by the **Error** severity and by the message text of the record.

For more information about the **Logs** screen and its filters, refer to [Logs](../../monitor-and-troubleshoot/monitor-apps.md#logs).

### Context in an unexpected shutdown record {#record-context}

Each unexpected shutdown record also carries the following context about the app and the device:

* **Build type**: Whether the app is a debug or a release build. The Debug build type on Android and the Simulator and Development build types on iOS produce debug builds. The other build types produce release builds.
* **Simulator or emulator**: Whether the app runs in a simulator or emulator, or on a physical device.
* **App version**: The version of the app.
* **Operating system**: The operating system of the device and its version.
* **Device model**: The model of the device.

## Crash details in the store consoles {#store-consoles}

A crash report in a store console includes the stack trace of the crash, which helps you find its cause. Use Google Play Console for your Android app, and Xcode Organizer or App Store Connect for your iOS app.

For apps built with MABS 13 or later, you don't need to upload a mapping file or dSYM files. Google Play Console deobfuscates Android stack traces with the mapping file in the app bundle. Xcode Organizer and App Store Connect symbolicate iOS crash reports with the symbols included in the IPA.

### Crash details in Google Play Console {#google-play-console}

To view crashes and application not responding (ANR) errors of your Android app, go to **Monitor and improve** > **Android vitals** > **Crashes and ANRs** in Google Play Console. The page groups crashes and ANRs into clusters that share a root cause. You can open each cluster for details such as the stack trace.

The crash data in Google Play Console has the following limits:

* The data covers only app versions installed through Google Play. Builds that you install from the QR code in the ODC Portal, such as Debug builds, aren't included.
* The data comes only from users who opt in to share usage and diagnostics data.

For more information, refer to [View crashes and application not responding errors](https://support.google.com/googleplay/android-developer/answer/6083203) in the Play Console Help.

### Crash details in Xcode and App Store Connect {#xcode-app-store-connect}

To view crashes of your iOS app, go to **Window** > **Organizer** in Xcode, and click **Crashes**. The **Crashes** organizer shows crash reports from apps that you distribute through TestFlight or the App Store.

In App Store Connect, crash feedback from TestFlight testers is in the app's **TestFlight** tab, under **Feedback** > **Crashes**. Each entry includes the tester's comments and the crash report. Crash feedback includes only the crashes that testers choose to send. The **Crashes** organizer in Xcode also shows the crashes that testers don't send.

The crash data from Apple has the following limits:

* The data covers only builds that you distribute through TestFlight or the App Store. Builds that you install from the QR code in the ODC Portal, such as Development builds, aren't included.
* For App Store apps, the data comes only from users who agree to share crash and usage data with developers.

For more information, refer to [Acquiring crash reports and diagnostic logs](https://developer.apple.com/documentation/xcode/acquiring-crash-reports-and-diagnostic-logs) in the Xcode documentation and [View tester feedback](https://developer.apple.com/help/app-store-connect/test-a-beta-version/view-tester-feedback) in the App Store Connect Help.

## Crash details during development {#crashes-during-development}

When your app crashes on a test device during development, read the native crash logs with Logcat in Android Studio or with the **Devices and Simulators** window in Xcode. These tools show crashes from Debug and Development builds, which the store consoles don't collect.

For more information, refer to [Use Xcode and Android Studio for native-layer debugging](best-practices/best-practices-testing-debugging.md#native-tools).

## Related resources

Refer to the following resources for more information about building and distributing mobile apps:

* [Mobile app build types](mobile-build-types.md)
* [Uploading apps to an app store](app-store-submission/overview.md)

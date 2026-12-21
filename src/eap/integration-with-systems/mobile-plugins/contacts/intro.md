---
summary: Learn how to access device contacts in your ODC apps using the Contacts plugin.
tags:
  - Android
  - Capacitor
  - Cordova
  - iOS
  - Mobile app
  - Plugins
locale: en-us
guid: ba8514ce-511f-49b7-a432-1d2480091c3d
platform-version: odc
figma:
app_type: mobile apps
audience:
  - Developer
  - Front-end developer
outsystems-tools:
  - odc studio
coverage-type:
  - apply
  - remember
topic:
  - contacts-plugin-reference
  - remove-contact-by-version
  - set-contacts-ios-permission
  - using-capacitor-plugins
  - using-cordova-plugins
isautopublish: true
---

# Contacts plugin

Use the Contacts plugin to access the contact list on a user's device.

The plugin uses a Cordova plugin in Cordova apps and a Capacitor plugin in Capacitor apps.

<div class="info" markdown="1">

To install and reference a plugin in your app, refer to [Use mobile plugins](../intro.md).

</div>

## Android permissions and Google Play requirements {#android-permissions}

By default, the plugin declares the `READ_CONTACTS` and `WRITE_CONTACTS` permissions in the manifest of your Android app.

Google Play restricts the `READ_CONTACTS` permission for apps that target Android 17 (API level 37) or higher, such as apps built with Mobile Apps Build Service (MABS) 13. An app that requests the permission must submit a Play Console declaration that explains why the Android Contact Picker isn't enough. For more information, refer to [Permissions and APIs that Access Sensitive Information](https://support.google.com/googleplay/android-developer/answer/16909972#contacts-permissions) in the Play Console Help.

If your app only needs the user to pick a phone number, email address, or postal address, use the **PickContactField** action and remove the permissions from your app. If your app uses any other action, you must keep the permissions and submit the declaration. For more information about the action, refer to [Pick a contact field](#pick-contact-field).

### Configure the Android permissions {#configure-permissions}

From plugin version 2.1.0, use the **ContactsPermissionType** extensibility setting to choose the contacts permissions that your app declares in its Android manifest. The setting applies to Capacitor and Cordova apps.

The following table shows the values of the setting and their effect:

| Value | `READ_CONTACTS` | `WRITE_CONTACTS` | Actions that work |
| :---- | :-------------- | :--------------- | :---------------- |
| `ReadWrite` (default) | Declared | Declared | All actions. |
| `Read` | Declared | Not declared | All actions except **AddToContacts** and **RemoveFromContacts**, which return an error. |
| `None` | Not declared | Not declared | Only **PickContactField**. The **AddToContacts**, **FindContact**, **PickContact**, and **RemoveFromContacts** actions return an error. |

The values are case-sensitive. If you don't set **ContactsPermissionType**, or you set an unrecognized value, the app declares both permissions.

To remove the contacts permissions from your Android app, do the following:

1. Update the Contacts plugin in your app to version 2.1.0 or later.
1. Make sure that the app doesn't use the **AddToContacts**, **FindContact**, **PickContact**, and **RemoveFromContacts** actions.
1. In the ODC Portal, open the app's detail page.
1. Select the **Mobile distribution** tab.
1. Select **Extensibility settings**.
1. Next to **ContactsPermissionType**, select **Edit**.
1. Enter `None`.
1. Build the native app again.

## Set the iOS contacts permission description {#ios-permission}

To use the Contacts plugin on iOS, provide a description for the `NSContactsUsageDescription` property list key.

From plugin version 1.1.0, set the **ContactsUsageDescription** extensibility setting in the ODC Portal, on your app's detail page, under the **Mobile distribution** tab. If you don't set it, the plugin uses a default value.

For plugin versions earlier than 1.1.0, add the permission to your app's extensibility configurations file. Use the universal extensibility configurations schema, which OutSystems recommends:

```json
{
    "appConfigurations": {
        "permissions": {
            "ios": {
                "NSContactsUsageDescription": "We access your contacts to create or search them."
            }
        }
    }
}
```

For MABS versions earlier than 12, you can use the Cordova-based extensibility configurations schema instead:

```json
{
    "preferences": {
        "ios": [
            {
                "name": "NSContactsUsageDescription",
                "value": "We access your contacts to create or search them."
            }
        ]
    }
}
```

If you don't set these descriptions, the plugin uses the values shown in the examples.

## Use the plugin actions {#use-plugin}

To use the Contacts plugin actions, do the following:

1. In ODC Studio, go to **Logic** > **Client Actions** > **ContactsPlugin**.
1. Drag an action to your logic flow.
1. Check the **Success** output of the action. If **Success** is **False**, use the **Error** output to handle the failure.

<div class="info" markdown="1">

To prevent errors, call the **CheckContactsPlugin** action before any other client action to check whether the plugin is available.

</div>

## Add a contact {#add-contact}

To add a contact to the device's contact list, use the **AddToContacts** action. Set the **FirstName**, **LastName**, **Phone**, and **Email** input parameters.

## Find a contact {#find-contact}

To search for a contact in the device's contact list, use the **FindContact** action. Set the **SearchParameter** input parameter to the text to search for. Set **MultipleContacts** to return one match or all matches. The action returns the matching contacts in the **Contacts** output list.

## Pick a contact {#pick-contact}

To let the user select a contact in the device's native contact picker, use the **PickContact** action. The action returns the selected contact in the **Contact** output parameter.

On Android, **PickContact** requires the `READ_CONTACTS` permission. To let the user pick a single phone number, email address, or postal address without that permission, use the **PickContactField** action.

## Pick a contact field {#pick-contact-field}

To let the user pick a phone number, email address, or postal address without the contacts permission, use the **PickContactField** action. The action works on Android and iOS, and needs no contacts permission on either platform.

Set the **FieldToSelect** input parameter to the kind of information to pick, using one of the following values:

* `ContactFieldToSelect.PhoneNumber`
* `ContactFieldToSelect.Email`
* `ContactFieldToSelect.Address`

The device's contact picker shows only that kind of information, and the user selects one value. The action returns only the value that the user picked, not a full contact. The **PickedContactField** output parameter contains the value.

Compared to **PickContact**, **PickContactField** has the following limitations:

* The user picks one kind of information for each call.
* The result has no contact ID, so you can't pass it to **RemoveFromContacts**.

## Remove a contact {#remove-contact}

To remove a contact from the device's contact list, use the **RemoveFromContacts** action. From plugin version 2.0.0, provide the **ContactId** input parameter. For earlier versions, provide the **Contact** input parameter. To get the contact, call **FindContact** or **PickContact** first.

To remove a contact with the full **Contact** object in version 2.0.0 or later, use the **DEPRECATED_RemoveFromContacts** client action.

## Handle errors {#handle-errors}

Apps that use the Contacts plugin run on Android and iOS devices with different hardware and configurations. To prevent the app from crashing, handle errors in the app.

The following output variables help you detect errors. Use them with **If** nodes in your logic flow.

| Action | Output variable | Description |
| :----- | :-------------- | :---------- |
| **CheckContactsPlugin** | **IsAvailable** | True if the Contacts plugin is available in the app. |
| **AddToContacts** | **Success** | True if adding a contact was successful. |
| **FindContact** | **Success** | True if finding contacts was successful. |
| **PickContact** | **Success** | True if picking a contact was successful. |
| **PickContactField** | **Success** | True if picking a contact field was successful. |
| **RemoveFromContacts** | **Success** | True if removing a contact was successful. |

On Android, an action that needs a contacts permission that the app doesn't declare returns the error code `OS-PLUG-CONT-0021`. For more information, refer to [Configure the Android permissions](#configure-permissions).

## Actions in the Contacts plugin {#plugin-actions}

The plugin includes the following actions:

| Action | Description |
| :----- | :---------- |
| **CheckContactsPlugin** | Checks if the Contacts plugin is available in the app. |
| **AddToContacts** | Adds a contact to the contact list of the device. |
| **FindContact** | Searches for a contact in the contact list of the device. |
| **PickContact** | Opens the device-specific contact picker to pick a contact from the contact list. |
| **PickContactField** | Opens the device-specific contact picker to pick a specific contact field. Unlike **PickContact**, the action needs no contacts permission on Android. |
| **RemoveFromContacts** | Removes a contact from the contact list of the device. |

## MABS compatibility {#mabs-compatibility}

The following table shows the MABS versions that each version of the Contacts plugin supports.

| Plugin version | Compatible with MABS version |
| :------------- | :--------------------------- |
| 2.0.0 and later | MABS 11.2 and later. |
| 1.0.3 and later | MABS 11.2 and later. |

MABS 13 requires version 2.0.2 or later of the Contacts plugin. For more information, refer to the [MABS 13 system requirements](https://success.outsystems.com/support/release_notes/mobile_apps_build_service_versions/mabs_13_release_notes/#system-requirements).

## Related resources {#related-resources}

For more information about the underlying plugins, refer to the following repositories:

* [`cordova-outsystems-contacts`](https://github.com/ionic-team/cordova-outsystems-contacts)
* [`capacitor-contacts`](https://github.com/ionic-team/capacitor-contacts)

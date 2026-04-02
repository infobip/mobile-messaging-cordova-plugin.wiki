[How to start Example application 3.x version](https://github.com/infobip/mobile-messaging-cordova-plugin/wiki/%5B3.x%5D-How-to-start-Example-application)

For Mobile Messaging Plugin we've provided an [Example app](https://github.com/infobip/mobile-messaging-cordova-plugin/tree/master/example), which can be easily setup and started with your credentials.

# How to run example application

## Prepare application configuration in portal

As the first step, you will need to have a [Mobile Messaging application profile](https://www.infobip.com/docs/mobile-app-messaging/getting-started#create-and-enable-a-mobile-application-profile) set up in [Infobip Portal](https://portal.infobip.com/push/applications) for your account. If you already have it, then you can skip this section, otherwise:

1. [Create new application](https://www.infobip.com/docs/mobile-app-messaging/getting-started#create-profile-create-and-enable-a-mobile-application-profile) on Infobip portal.
2. Navigate to your Application where you will get the `application code`.

### Android
1. Prepare your [Firebase Cloud Messaging](https://github.com/infobip/mobile-messaging-sdk-android/wiki/Firebase-Cloud-Messaging-(FCM-HTTP-v1-API)) to get `google-services.json` file and Private Key JSON file.
2. Mark the "Available on Android" checkbox in your application profile.
3. Upload previously obtained Google Private Key JSON file.

    <img src="https://github.com/infobip/mobile-messaging-sdk-android/wiki/images/fcmapiv1/UploadPrivateKeyJson.png" alt="CUP Settings Android"/>

### iOS
1. Prepare your App ID, provisioning profiles and APNs certificate ([APNs Certificate Guide](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/APNs-Certificate-guide)).
2. Mark the "Available on iOS" checkbox in your application profile.
3. Click on "UPLOAD" under "APNS Certificates" and locate the .p12 certificate you exported from your Keychain earlier.

    <img src="https://github.com/infobip/mobile-messaging-sdk-ios/wiki/Images/CUPCertificate.png?raw=true" alt="CUP Settings iOS"/>

## Run example application

1. Copy-paste `example` folder outside of plugin folder (sometimes it may cause unexpected errors if example project folder is inside plugin folder).
2. Provide your `application code` from previous step in `/example/www/js/app.js`:
```js
var APP_CODE = <your application code>;
```
3. Add plugin: `cordova plugin add com-infobip-plugins-mobilemessaging`

### Android

1. Add `google-services.json` you obtained in previous step to the `example` root folder as described in <a href="https://firebase.google.com/docs/android/setup#add-config-file" target="_blank">`Firebase documentation`</a>.

> **Warning**
> The `google-services.json` file must correspond to the **package name** (`widget id` in `config.xml`). If you change the package name, you need to download a new `google-services.json` from the [Firebase Console](https://console.firebase.google.com/) that matches the updated package name.

### iOS

1. Configure `/example/config.xml` — provide `IOS_EXTENSION_APP_GROUP` to enable automatic [Notification Service Extension](https://github.com/infobip/mobile-messaging-cordova-plugin/wiki/Delivery-improvements-and-rich-content-notifications) integration:
```xml
    <plugin name="com-infobip-plugins-mobilemessaging" spec="...">
        <variable name="IOS_EXTENSION_APP_GROUP" value="extension app group" />
    </plugin>
    <platform name="ios">
        <preference name="SwiftVersion" value="5.0" />
        <preference name="deployment-target" value="15.0" />
    </platform>
```
2. Add platforms:
    * `cordova platform add ios`
    * `cordova platform add android`
3. Open Xcode and select your development team for signing the app for both the main app target and `MobileMessagingNotificationServiceExtension` target.
<center><img src="images/xCodeExampleSigning.png" alt="xCode Signing"></center>

> **Warning**
> Before running the example app on iOS, make sure:
> - The **bundle ID** (`widget id` in `config.xml`) matches the one registered in your [Apple Developer Portal](https://developer.apple.com/account/resources/identifiers/list) and associated with your signing certificate and provisioning profile.
> - The **App Group ID** (`IOS_EXTENSION_APP_GROUP`) is registered in the Apple Developer Portal and is added to both your main app's App ID and the Notification Service Extension's App ID.
> - Your provisioning profiles include the App Group capability for both targets.
>
> If any of these are misaligned the build, signing or message sending will fail.

If you want to change bundle ID, update the `widget id` in `/example/config.xml`, make sure your certificates, provisioning profiles, App Group, and `google-services.json` all match the new ID, then rebuild the platforms.
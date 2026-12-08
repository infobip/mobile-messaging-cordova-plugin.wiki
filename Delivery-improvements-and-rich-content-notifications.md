- [Setting up App Group ID for an App ID](#setting-up-app-group-id-for-an-app-id)
- [Enabling notification extension in iOS for rich content and reliable delivery](#enabling-notification-service-extension-in-ios-for-rich-content-and-reliable-delivery)
- [Troubleshooting and Customising Push Notification Content](#troubleshooting-and-customising-push-notification-content)
- [Sending content](#sending-content)
- [Receiving on Android](#receiving-on-android)
- [Receiving on iOS](#receiving-on-iOS)

> ### Notice
> The following documentation is intended for Mobile Messaging Cordova Plugin version 8.3.0 and higher.
> If you are using an older version of the plugin (before 8.3.0), please refer to the [previous version of this documentation]((Deprecated)-Delivery-improvements-and-rich-content-notifications).

In order to achieve full control over the push notification content that is displayed to the users,
and offer [Rich Notifications](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/Rich-notifications),
you need a Notification Service Extension. To learn more about Notification Service Extension please see [official Apple documentation about Notification Service Extension](https://developer.apple.com/documentation/usernotifications/unnotificationserviceextension).
With it you'll be able to attach static or animated (GIF) images,
or even a video, to push notifications, as well as modify the notification text content prior to showing it to the user.
But what is more important: Notification Service Extensions can run arbitrary code in background even if your main
application is killed by the user. This feature gives us an opportunity to improve message handling and delivery reporting.

In this tutorial you will learn how to integrate the Notification Service Extension with your existing application.

> ### Warning
> * Please make sure you've committed all your project changes before going further!

## Setting up App Group ID for an App ID

As a prerequisite, you need to register a new App Group with a unique **App Group Id** on this site: https://developer.apple.com/account/ios/identifier/applicationGroup. The App Group is needed for your application and Notification Service Extension to exchange important data via shared data container, remember this ID for further integration steps.

## Enabling Notification Service Extension in iOS for rich content and reliable delivery

Starting with version 8.3.0, the Notification Service Extension is automatically integrated into your Xcode project by the plugin's `after_prepare` hook. No manual Xcode project modifications are required.

1. Add `IOS_EXTENSION_APP_GROUP` variable to the plugin section of your `config.xml`, along with required iOS preferences:
   ```xml
   ...
       <plugin name="com-infobip-plugins-mobilemessaging" spec="<current plugin version>">

           <variable name="IOS_EXTENSION_APP_GROUP" value="{APP GROUP ID FROM APPLE PORTAL}" />

       </plugin>
       <platform name="ios">
           <preference name="SwiftVersion" value="5.0" />
           <preference name="deployment-target" value="15.0" />
       </platform>
   ...
   ```

2. Run `cordova platform add ios` (new projects) or `cordova prepare ios` (if the iOS platform is already added). When `IOS_EXTENSION_APP_GROUP` is set, the plugin automatically:
   - Creates the `MobileMessagingNotificationServiceExtension` target in your Xcode project, with its `NotificationService.swift` and `Info.plist` in `platforms/ios/NotificationServiceExtension/`
   - Adds the App Group to the entitlements of both the main app and the extension
   - Sets the App Group in the main app's `Info.plist` (`com.mobilemessaging.app_group`)
   - Links the SDK's `MobileMessagingNotificationExtension` library to the extension. It is resolved with Swift Package Manager through the plugin's Swift package, which already depends on the Mobile Messaging iOS SDK, so you don't need to add any package yourself.

3. Open the project in Xcode and configure signing for **both** the main app target and the `MobileMessagingNotificationServiceExtension` target (select your Team and configure provisioning profiles). The development team is automatically copied from the main target, but you may need to verify it.

> ### Notice
> CocoaPods integration (cordova-ios v7) is **DEPRECATED** and not supported from plugin version 9.0.0 onwards. For plugin versions before 9.0.0 using CocoaPods, the plugin also added the `MobileMessagingNotificationExtension` pod to the Podfile and ran `pod install`; the generated Podfile looked similar to this:

```ruby
use_frameworks!
platform :ios, '15.0'
target 'YourProjectsMainTarget' do
    project 'YourProjectsMainTarget.xcodeproj'
    pod 'MobileMessaging', '~> 15.0'
    pod 'MobileMessaging/InAppChat', '~> 15.0'
    pod 'MobileMessaging/Inbox', '~> 15.0'
end

target 'MobileMessagingNotificationServiceExtension' do
    project 'YourProjectsMainTarget.xcodeproj'
    pod 'MobileMessagingNotificationExtension', '~> 15.0'
end
```

### Troubleshooting and Customising Push Notification Content
   > ### Notice
   > If you are facing the following error in your console:
   > `[User Defaults] Failed to read values in CFPrefsPlistSource<0xXXXXXXX> (Domain: ..., User: kCFPreferencesAnyUser, ByHost: Yes, Container: (null)): Using kCFPreferencesAnyUser with a container is only allowed for SystemContainers, detaching from cfprefsd`.
   >
   > Although this warning doesn't mean that our code doesn't work, you can turn it off by prefixing your App Group ID with a Team ID of a certificate that you are signing the build with. For example: `"example.group.com.mobile-messaging.notification-service-extension"`. The App Group ID itself doesn't need to be changed though.
* Check article for native platform - [Notification Service Extension for Rich Notifications and better delivery reporting on iOS](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/Notification-Service-Extension-for-Rich-Notifications-and-better-delivery-reporting-on-iOS)

## Sending content

In order to receive media content through Push messages, you need to create a new campaign on Customer portal or [send a message](https://www.infobip.com/docs/api/channels/mobile-app-messaging/send-push/send-push-notifications) through Push HTTP API
with `contentUrl` parameter.

<table class="rich_notif">
<tr>
<td><img src="https://github.com/infobip/mobile-messaging-sdk-android/wiki/images/RichNotifCUP.png?raw=true" alt="Rich notification - CUP - step 1"/></td>
<td><img src="https://github.com/infobip/mobile-messaging-sdk-android/wiki/images/RichNotifCUP2.png?raw=true" alt="Rich notification - CUP - step 2"/></td>
<td><img src="https://github.com/infobip/mobile-messaging-sdk-android/wiki/images/RichNotifCUP3.png?raw=true" alt="Rich notification - CUP - step 3"/></td>
</tr>
</table>

## Receiving on Android

Provided image will be displayed in the notification drawer where default rich notification's design correlates with OS version. As of API 16 - Jelly Bean, image downloaded from provided URL will be displayed not only in normal view, but also in expanded, big view.

<table class="image">
<tr>
<td><img src="https://github.com/infobip/mobile-messaging-sdk-android/wiki/images/RichNotifAndroid7_1.gif?raw=true" alt="Rich notification - Android 7.1"/></td>
<td><img src="https://github.com/infobip/mobile-messaging-sdk-android/wiki/images/RichNotifAndroid4_4.gif?raw=true" alt="Rich notification - Android 4.4"/></td>
</tr>
<caption align="bottom"><b>Preview of rich notifications on Android 7.1 and Android 4.4</b></caption>
</table>

## Receiving on iOS

Provided content will be displayed on devices with iOS 10.+ in the notification center.

<center><img src="https://github.com/infobip/mobile-messaging-sdk-ios/wiki/Images/RichNotifIos10.gif?raw=true" alt="Rich notification - iOS10"/></center>
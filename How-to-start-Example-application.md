[How to start Example application 3.x version](https://github.com/infobip/mobile-messaging-cordova-plugin/wiki/%5B3.x%5D-How-to-start-Example-application)

For Mobile Messaging Plugin we've provided an Example app, which can be easily setup and started with your credentials:
1. Copy-paste `example` folder outside of plugin folder (sometimes it may cause unexpected errors if example project folder is inside plugin folder)
2. Provide your application code in `/example/www/js/app.js`
```js
var APP_CODE = <your application code>;
```

3. Add plugin `cordova plugin add com-infobip-plugins-mobilemessaging`
4. Provide IOS_EXTENSION_APP_CODE, IOS_EXTENSION_APP_GROUP to be able to add [notification service extension](https://github.com/infobip/mobile-messaging-cordova-plugin/wiki/Delivery-improvements-and-rich-content-notifications) automatically and [ANDROID_FIREBASE_SENDER_ID](https://www.infobip.com/docs/mobile-app-messaging/fcm-server-api-key-setup-guide) in `/example/config.xml`.
```xml
    <plugin name="com-infobip-plugins-mobilemessaging" spec="...">
        <variable name="IOS_EXTENSION_APP_CODE" value="application code" />
        <variable name="IOS_EXTENSION_APP_GROUP" value="extension app group" />
        <variable name="ANDROID_FIREBASE_SENDER_ID" value="sender id"/>
    </plugin>
```

5. Add platforms, for iOS you will need to have ruby version `2.3.8` with oldest version could be errors
* `cordova platform add android`
* `cordova platform add ios`

4. To complete setup for iOS you need to open Xcode and select your development team for signing the app for `Example` and `MobileMessagingNotificationExtension` targets
<center><img src="images/xCodeExampleSigning.png" alt="xCode Signing"></center>

If you want to change bundle id, you could change widget id in `/example/config.xml` and rebuild ios platform

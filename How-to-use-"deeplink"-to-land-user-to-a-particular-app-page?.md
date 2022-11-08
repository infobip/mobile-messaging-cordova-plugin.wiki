This page describes one of the approaches of handling deep links in your app.
It uses references to Example app, to configure it for your credentials use [How to start Example app](https://github.com/infobip/mobile-messaging-cordova-plugin/wiki/How-to-start-Example-application)

- [How to send deep link within the message](#How-to-send-deep-link-within-the-message)
- [Example of the code implementation](#Example-of-the-code-implementation)

# How to send deep link within the message

First you will need to identify the schema for your deep link, usually it is reverse DNS notation:
`com.infobip.mobilemessaging://deeplink/`. And also define screens that you want to open as part of deep link, in Example app we will open [settings screen](https://github.com/infobip/mobile-messaging-cordova-plugin/blob/master/example/www/js/settings/screen-settings.js) And then it will be possible to send deep link with message and to handle `notificationTapped` event.

To send message with `deeplink` parameter you can use [Portal](https://portal.infobip.com/broadcast/) or [HTTP API](https://dev.infobip.com/#programmable-communications/mobile-app-messaging/send-single-push-notification), ask your account manager in case of further questions. For our example deep link parameter will be following `com.infobip.mobilemessaging://deeplink/SETTINGS_SCREEN`

# Example of the code implementation

## Create screens, which will be opened by the deeplink
In the Example app we have [settings screen](https://github.com/infobip/mobile-messaging-cordova-plugin/blob/master/example/www/js/settings/screen-settings.js) with name `SETTINGS_SCREEN`
These screen added to `screens` list:
```js
    init: function() {
            ...
            this.addScreen(SettingsScreen);
            ...
        },

        addScreen: function(screen) {
            ...
            this.screens[screen.NAME] = screen;
            ...
        },
```

## Implement deeplinks handling method
In the Example app `handleDeeplinkEvent` method implemented in [app.js](https://github.com/infobip/mobile-messaging-cordova-plugin/blob/master/example/www/js/app.js):

```js
         handleDeeplinkEvent: function (deeplink) {
            if (!deeplink) {
                utils.log('Deeplink is not provided');
                return;
            }
            var pathSegments = new URL(deeplink).pathname.split('/');
            for (var pathSegment of pathSegments) {
                if (pathSegment && this.screens[pathSegment]) {
                    this.show(pathSegment);
                }
            }
        }
```

## Handle deeplink on `notificationTapped` event.
Register for `notificationTapped` event and call `handleDeeplinkEvent` method.
```js
        registerForEvents: function() {
            var _this = this;
            MobileMessaging.register("notificationTapped", function(message) {
                if (!message.deeplink) {
                    return;
                }
                _this.handleDeeplinkEvent(message.deeplink);
            });
        },
```

## Handle application opening by the deeplink

### Register iOS application for custom URL scheme

In example iOS application is registered for `com.infobip.mobilemessaging` scheme, config to do it automatically provided in [config.xml](https://github.com/infobip/mobile-messaging-cordova-plugin/blob/master/example/config.xml)
```xml
    <platform name="ios">
        ...
        <config-file parent="CFBundleURLTypes" platform="ios" target="*-Info.plist">
            <array>
              <dict>
                <key>CFBundleTypeRole</key>
                <string>Editor</string>
                <key>CFBundleURLName</key>
                <string>com.infobip.mobilemessaging.cordova.example</string>
                <key>CFBundleURLSchemes</key>
                <array>
                  <string>com.infobip.mobilemessaging</string>
                </array>
              </dict>
            </array>
        </config-file>
    </platform>
```

### Register Android application for custom URL scheme

In example Android application is registered for `com.infobip.mobilemessaging` scheme, config to do it automatically provided in [config.xml](https://github.com/infobip/mobile-messaging-cordova-plugin/blob/master/example/config.xml)
```xml
<platform name="android">
    <config-file target="AndroidManifest.xml" parent="/manifest/application/activity[@android:name='MainActivity']">
        <intent-filter>
            <data android:scheme="com.infobip.mobilemessaging" />
            <action android:name="android.intent.action.VIEW" />
            <category android:name="android.intent.category.DEFAULT" />
            <category android:name="android.intent.category.BROWSABLE" />
        </intent-filter>
    </config-file>
</platform>
```

### Handle deeplink on events
To handle deeplink if application opened by deeplink, register for `deeplink` event and call `handleDeeplinkEvent`:
```js
        registerForEvents: function() {
            ...
            MobileMessaging.register("deeplink", function(deeplinkPath) {
                _this.handleDeeplinkEvent(deeplinkPath);
            });
        },
```

Full source code can be found in [example application](https://github.com/infobip/mobile-messaging-cordova-plugin/tree/master/example).
It can be tested for Android by calling following from command line
```
adb shell am start -a android.intent.action.VIEW -d "com.infobip.mobilemessaging://deeplink/SETTINGS_SCREEN" com.example
```
for iOS just open link `com.infobip.mobilemessaging://deeplink/SETTINGS_SCREEN` in a browser.

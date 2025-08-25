To continue using Infobip's Mobile Messaging solutions with the newest features and bug fixes, you can check out our other SDKs:

- [Android SDK](https://github.com/infobip/mobile-messaging-sdk-android)
- [Huawei SDK](https://github.com/infobip/mobile-messaging-sdk-huawei)
- [iOS SDK](https://github.com/infobip/mobile-messaging-sdk-ios)
- [Flutter plugin](https://github.com/infobip/mobile-messaging-flutter-plugin)
- [React Native plugin](https://github.com/infobip/mobile-messaging-react-native-plugin)

**Find more info about Live chat product on [Infobip docs](https://www.infobip.com/docs/live-chat).**

---

- [Intro](#intro)
- [Display In-app chat view](#display-in-app-chat-view)
- [Customize In-app chat view](#customize-in-app-chat-view)
- [Handle notification taps](#handle-notification-taps)
- [Sending attachments](#sending-attachments)
- [Attachments preview](#attachments-preview)
- [Supported attachment types](#supported-attachment-types)
- [Unread chat push messages counter](#unread-chat-push-messages-counter)
- [Changing localization](#changing-localization)
- [Sending Contextual Data](#sending-contextual-data)
- [Authenticated chat](#authenticated-chat)

# Intro
To setup In-app chat for Mobile Messaging plugin, put `inAppChatEnabled: true` in configuration:
```
MobileMessaging.init({
        ...
        inAppChatEnabled: true,
        ...
});
```

# Display In-app chat view
Call `showChat` method. 
By default in-app chat screen will be displayed with toolbar and back button at the left corner for closing the screen.

```
MobileMessaging.showChat(null)
```

<table class="image">
<tr>
<td width=50%><img src="images/InAppChat-Android.png?raw=true" alt="android_chat_screen"/></td>
<td width=50%><img src="images/InAppChat-iOS.PNG?raw=true" alt="ios_chat_screen"/></td>
</tr>
<caption align="bottom"><b>Examples of android and iOS in-app-chat</b></caption>
</table>
You can configure presenting options for iOS, so that in-app chat screen will be displayed with toolbar and x button for iOS.

```
MobileMessaging.showChat({
    ios: {
         shouldBePresentedModally: true
    }
});
```

# Customize In-app chat view

You can define your own custom appearance for chat view. If it's not defined, these settings will be setup from web widget configuration from Infobip Portal.

## iOS

* `title` (String) - title for the top bar
* `sendButtonColor` (String) - in hex format, tint color for Send button
* `navigationBarItemsColor` (String) - in hex format, tint color of top bar
* `navigationBarColor` (String) - in hex format, color of top bar
* `navigationBarTitleColor` (String) - in hex format, color of title of top bar

```
MobileMessaging.setupiOSChatSettings({
        title: 'Chat title',
        sendButtonColor: '#FF0000',
        navigationBarItemsColor: '#FF0000',
        navigationBarColor: '#FFFF00',
        navigationBarTitleColor: '#FF0000',
})
```

## Android
You will need to add `IB_AppTheme.Chat` in `config.xml`.
```
    <platform name="android">
    ...
        <config-file target="res/values/strings.xml" parent="/*">
            <style name="IB_AppTheme.Chat">
                <item name="colorPrimary">#099FF0</item>
                <item name="colorPrimaryDark">#00F0FF</item>
                <item name="colorControlNormal">#0FFF00</item>
                <item name="titleTextColor">#FF0000</item>
            </style>
        </config-file>
```

To customize title add `ib_chat_view_title` to `config.xml`
```xml
    <platform name="android">
    ...
        <config-file target="res/values/strings.xml" parent="/*">
            <string name="ib_chat_view_title">My Cordova Chat!</string>
        </config-file>
```

# Handle notification taps
Mobile Messaging Plugin has `notificationTapped` event, which will be sent when user opens the app by tapping on the notification alert. Note that chat messages may be recognised by `chat` attribute:

```javascript
MobileMessaging.register("notificationTapped", function(message) {
  if (message.chat) {
     console.log('Chat message tapped', message);
  }
});
```
# Sending attachments

For sending attachments you will need to add additional permissions

- For iOS iCloud capability will be turned on automatically, but you will still need to add it to the provisioning profile(s)
[More info about iOS permissions](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/In%E2%80%90app-chat#sending-attachments)

- For Android add this code in to `config.xml` [More info about Android permissions](https://github.com/infobip/mobile-messaging-sdk-android/wiki/In%E2%80%90app-chat#sending-attachments)

```xml
    <platform name="android">
        ...
        <config-file target="AndroidManifest.xml" parent="/*" xmlns:android="http://schemas.android.com/apk/res/android">
            <uses-permission android:name="android.permission.CAMERA" />
        </config-file>
    </platform>
```

# Attachments preview

For saving attachments to photo library you will need to add additional permissions

- For iOS more details can be found by the link [More info about iOS permissions](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/In%E2%80%90app-chat#sending-attachments)

- For Android add this code in to `config.xml` [More info about Android permissions](https://github.com/infobip/mobile-messaging-sdk-android/wiki/In%E2%80%90app-chat#attachments-preview)

```xml
    <platform name="android">
        ...
        <config-file target="AndroidManifest.xml" parent="/*" xmlns:android="http://schemas.android.com/apk/res/android">
            <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
        </config-file>
    </platform>
```

# Supported attachment types
* [Supported attachment types for iOS](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/In%E2%80%90app-chat#supported-attachment-types)
* [Supported attachment types for Android](https://github.com/infobip/mobile-messaging-sdk-android/wiki/In%E2%80%90app-chat#supported-attachment-types)

# Unread chat push messages counter

Starting from version 2.3.0, new API is available to get and reset current unread chat push messages counter. The counter increments each time the application receives chat push message (this usually happens when chat screen is inactive or the application is in background/terminated state).
In order to get current counter value use following API:
```javascript
MobileMessaging.getMessageCounter((result) => {
    console.log('Counter: ' + result);
});
```

MobileMessaging SDK automatically resets the counter to 0 whenever user opens the chat screen. However, use the following API in case you need to manually reset the counter:
```javascript
MobileMessaging.resetMessageCounter();
```

You can register to event `inAppChat.unreadMessageCounterUpdated`, in order to get updates of the counter in runtime.

# Changing localization
The predefined messages prompted within the In-app chat (such as status updates, button titles, input field prompt) by default are localized using system locale setting, but can be easily changed providing your locale string with the following formats: "es_ES", "es-ES", "es".

```javascript
MobileMessaging.setLanguage('es', function (error) {
    console.log("Error set language: " + error);
});
```

# Sending Contextual Data
It is possible to send contextual data / metadata to Infobip’s Conversations via mobile messaging SDK's chat. Data can be sent anytime, several times, with only one restriction: the chat must be 
already loaded and presented, and the communication should have started (meaning, there are messages visible and not the initial “Start the chat” button). Sent data will be automatically linked to 
the conversationId and accountId internally.

There are tree parameters:
1. The mandatory data, sent as string, in the format of Javascript objects and values (for guidance, it must be accepted by JSON.stringify())
2. And optionally, an "all multithread strategy" that can be left empty, and will use `false` (ACTIVE) as default. Possible values are: metadata sent to "ACTIVE" conversation for the widget (with 
   `false`), or to "ALL" non closed conversations for the widget (with `true`).
3. Error callback.

Usage:
```javascript
MobileMessaging.sendContextualData(
  '{"test_attribute_string":"test_attribute_value"}',
  true,
  function () {}
);
```

# Authenticated chat

It is possible to authenticate a user before accessing the In-app chat, given you have enabled this feature in the LiveChat widget.
<center><img src="images/InAppChatJwt.png" alt="Livechat widget JWT authentication setup" width="400"></center>

The authentication is accomplished by combining the Mobile Messaging SDK [personalisation](https://github.com/infobip/mobile-messaging-cordova-plugin/wiki/Users-and-installations#personalization-external-user-id-emails-and-phone-numbers) method with a JWT (JSON Web Token). The token needs to be generated by your end. For more details, see [instructions](https://www.infobip.com/docs/live-chat/user-types#personalization-token-generator-code-examples-enable-authenticated-customers)).

The authentication will use a unique identifier for your user, that can be an email address, a phone number, or an external identifier. It is crucial for this identifier to be valid, and to match the identity defined in the `userIdentity` you passed in Mobile Messaging SDK [personalisation](https://github.com/infobip/mobile-messaging-cordova-plugin/wiki/Users-and-installations#personalization-external-user-id-emails-and-phone-numbers) call - there will be an authentication error otherwise.

> ### Note:
> We highly recommend to visit [JWT payload structure table](https://www.infobip.com/docs/live-chat/users-and-authentication#generate-the-personalization-token-web-authentication) and follow the description for each field.

Mobile messaging provides `setChatJwtProvider()` method to give In-app chat the ability to authenticate users. Method's first argument - `jwtProvider` is a callback function that returns a JSON Web Token (JWT) used for chat authentication. It supports both **synchronous** and **asynchronous** approaches:

### Synchronous usage:
```js
/*
1 - The customer authenticate in your system, and you recognise his/her unique identifier
2 - You call personalise (MobileMessaging.personalize()) with this unique identifier (and optionally, with other attributes such as first name, second name, etc)
3 - Now you can display the chat as an authenticated user by doing the following:
*/

MobileMessaging.setChatJwtProvider(() => {
  return "your_token"; // Return a valid JWT string directly
});
MobileMessaging.showChat();
```

### Asynchronous usage:
```js
MobileMessaging.setChatJwtProvider(async () => {
  const jwt = await getChatToken(...);
  return jwt; // Return a Promise<string> that resolves to a valid JWT
});
MobileMessaging.showChat();
```

Note: the `jwtProvider` callback argument may be invoked multiple times during the widget's lifecycle due to events such as screen orientation changes or network reconnections. **It is essential to supply a fresh, new, valid JWT on each invocation.**
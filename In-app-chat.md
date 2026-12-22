To continue using Infobip's Mobile Messaging solutions with the newest features and bug fixes, you can check out our other SDKs:

- [Android SDK](https://github.com/infobip/mobile-messaging-sdk-android)
- [Huawei SDK](https://github.com/infobip/mobile-messaging-sdk-huawei)
- [iOS SDK](https://github.com/infobip/mobile-messaging-sdk-ios)
- [Flutter plugin](https://github.com/infobip/mobile-messaging-flutter-plugin)
- [React Native plugin](https://github.com/infobip/mobile-messaging-react-native-plugin)

**Find more info about Live chat product on [Infobip docs](https://www.infobip.com/docs/live-chat).**

---

- [Intro](#intro)
- [Display In-app chat screen](#display-in-app-chat-screen)
  - [Check chat availability before displaying](#check-chat-availability-before-displaying)
- [Push notifications](#push-notifications)
  - [Handle notification taps](#handle-notification-taps)
  - [Unread notifications counter](#unread-notifications-counter)
- [In-app chat events](#in-app-chat-events)
- [Sending attachments](#sending-attachments)
- [Attachments preview](#attachments-preview)
- [Supported attachment types](#supported-attachment-types)
- [Changing localization](#changing-localization)
- [Sending Contextual Data](#sending-contextual-data)
- [Authenticated chat](#authenticated-chat)
- [Handle chat errors](#handle-chat-errors)
- [In-app chat UI](#in-app-chat-ui)
  - [New design](#new-design)
  - [Legacy design](#legacy-design)

# Intro
To setup In-app chat for Mobile Messaging plugin, put `inAppChatEnabled: true` in configuration:
```
MobileMessaging.init({
        ...
        inAppChatEnabled: true,
        ...
});
```

# Display In-app chat screen
Call `showChat` method.
By default in-app chat screen will be displayed with toolbar and back button at the left corner for closing the screen.

```
MobileMessaging.showChat(null)
```

<table class="image">
<tr>
<td width=50%><img src="images/InAppChatNewDesign.png" alt="android_chat_screen"/></td>
<td width=50%><img src="images/InAppChat-iOS.PNG" alt="ios_chat_screen"/></td>
</tr>
<caption align="bottom"><b>Examples of Android and iOS In-app chat</b></caption>
</table>
You can configure presenting options for iOS, so that in-app chat screen will be displayed with toolbar and x button for iOS.

```
MobileMessaging.showChat({
    ios: {
         shouldBePresentedModally: true
    }
});
```

## Check chat availability before displaying

Before displaying the chat, you may want to verify that the chat is ready to be shown (otherwise blank page is shown). In-app chat is considered ready when the widget configuration has been synced and Infobip's unique push registration ID has been issued. Use the `isChatAvailable()` method to check availability:

```javascript
MobileMessaging.isChatAvailable(function(isAvailable) {
  if (isAvailable) {
    MobileMessaging.showChat(null);
  } else {
    // Handle unavailable chat - show message to user or retry later
    console.log('Chat is not available yet');
  }
});
```

You can also monitor chat availability changes in real-time by subscribing to the `inAppChat.availabilityUpdated` event. See [In-app chat events](#in-app-chat-events) for more details on event registration.

# Push notifications

## Handle notification taps
The `inAppChatPushNavigationEnabled` option in the `MobileMessaging.init()` configuration controls whether tapping a chat push notification navigates to In-app chat automatically. It is `false` by default. With the option omitted or set to `false`, the tap opens the app without automatically showing the In-app chat screen, so your app can decide where to navigate.

Set the option to `true` to enable automatic navigation:

```javascript
MobileMessaging.init({
  applicationCode: '<Your app code>',
  inAppChatEnabled: true,
  inAppChatPushNavigationEnabled: true,
});
```

When enabled, a chat push notification tap opens the In-app chat screen. If the notification identifies a thread and the chat is configured for multiple threads, the screen opens in that thread.

### Notification tap event

The plugin emits `notificationTapped` when the user taps a notification, whether automatic chat navigation is enabled or disabled. The callback receives the tapped message; check its `chat` field to recognize a chat notification.

When automatic navigation is disabled, you can use this event to decide whether to show In-app chat or another screen. When automatic navigation is enabled, avoid opening another chat screen from the callback for the same notification.

```javascript
MobileMessaging.register('notificationTapped', function(message) {
  if (message.chat === true) {
    // Handle the chat notification tap if your app manages navigation.
  }
});
```

## Unread notifications counter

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

# In-app chat events

In-app chat library supports all [core SDK library events](https://github.com/infobip/mobile-messaging-cordova-plugin/wiki/Library-events) plus following chat specific events:

| Event                                     | Parameters | Description |
|-------------------------------------------| --- | --- |
| `inAppChat.unreadMessageCounterUpdated`   | Unread messages count | Triggered when number of unread messages is changed. |
| `inAppChat.availabilityUpdated`           | Boolean telling if chat is available | Triggered when chat availability is updated.|

Library events can be subscribed on using the following code snippet:

```javascript
MobileMessaging.register("inAppChat.availabilityUpdated", function(isAvailable) {
  console.log('Chat availability changed: ' + isAvailable);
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

# Changing localization
The predefined messages prompted within the In-app chat (such as status updates, button titles, input field prompt) by default are localized using system locale setting, but can be easily changed providing your locale string with the following formats: "es_ES", "es-ES", "es".

```javascript
MobileMessaging.setLanguage('es', function (error) {
    console.log("Error set language: " + error);
});
```

# Sending Contextual Data
It is possible to send contextual data / metadata to Infobip’s Inbox (formerly Conversations) via mobile messaging SDK's chat. Data can be sent anytime, several times, with only one restriction: the chat must be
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

# Handle chat errors

You can handle chat-related errors by setting exception handler before [showing the chat screen](#display-in-app-chat-screen).

**Typical use cases:**
- **User Notifications:** Show friendly error messages if chat fails to load or send.
- **Error Logging:** Report errors to remote logging services for monitoring.
- **Fallback Actions:** Redirect users to alternative support channels if chat is unavailable.

## Error types

The In-app chat SDK displays three types of errors to users:

1. **Full Screen Error** - Displayed as a full-screen view when the chat fails to load completely. Users can tap a "Refresh" button to retry loading the chat.
    - **Behavior:** This error is fully handled by the In-app chat SDK and will always be displayed when a critical loading failure occurs.

2. **Network Connection Error** - Displayed as a warning snackbar when the device loses internet connectivity.
    - **Behavior:** This error is shown by the default error handler.
    - **Customization:** You can use a custom exception handler to handle network errors yourself (the snackbar will not be shown)

3. **Chat Error Banner** - Displayed as a banner for chat operation errors such as message send failures, API errors, or other non-critical issues.
    - **Behavior:** This error is shown by the default error handler.
    - **Customization:** You can use a custom exception handler to handle chat errors yourself (the banner will not be shown)

<p align="center">
  <img src="images/InAppChatNewDesignFullScreenError.png" alt="Full Screen Error" width="200"/>
  <img src="images/InAppChatNewDesignNetworkError.png" alt="Network Connection Error" width="200"/>
  <img src="images/InAppChatNewDesignSnackbarError.png" alt="Chat Error Banner" width="200"/>
</p>

## Setting a custom exception handler

```javascript
MobileMessaging.setChatExceptionHandler(
    function (exception) {
        utils.log('Cordova app: Chat exception received: ' + JSON.stringify(exception));
    },
    function (error) {
        utils.log('Cordova app: Error setting chat exception handler: ' + error);
    }
);
MobileMessaging.showChat();
```

# In-app chat UI

In-app chat supports two UI designs. The active design is selected in the LiveChat widget configuration on the [Infobip Portal](https://portal.infobip.com/apps/livechat/widgets):

1. [**New design**](#new-design) - the modern design aligned with the LiveChat widget. Its colors are controlled by the widget configuration and the selected UI mode.
2. [**Legacy design**](#legacy-design) - the original design with custom native styles and named widget themes. The legacy design and its customization APIs are **deprecated** and remain available only to support migration.

> ### Warning:
> The legacy design is deprecated. Use the [new design](#new-design) for new integrations and migrate existing customizations when possible. The `setUIMode()` API controls the new design's color mode; it does not enable or disable the new design.

| New design - dark                                                            | New design - light                                                        | Legacy design                                                     |
|------------------------------------------------------------------------------|---------------------------------------------------------------------------|-------------------------------------------------------------------|
| <img src="images/InAppChatNewDesignDark.png" alt="New design dark UI mode"/> | <img src="images/InAppChatNewDesign.png" alt="New design light UI mode"/> | <img src="images/InAppChatLegacyDesign.png" alt="Legacy design"/> |

## New design

The new design is available starting with Cordova plugin version **9.1.0**.

The new design provides a modern appearance shared by the native In-app chat components and the LiveChat widget.

To keep using the legacy design, leave your app code and widget settings as they are.

To switch to the new design, update the plugin to a supported version and enable **Use new widget design** under **Appearance** on the [Live Chat widget setup page](https://portal.infobip.com/apps/livechat/widgets). Configure the primary colors for its light and dark appearances in the same place.

### Set the UI mode

Use `MobileMessaging.setUIMode()` on Android and iOS to select a color mode for the new design:

- `'light'` - always use the light appearance.
- `'dark'` - always use the dark appearance.
- `'auto'` - follow the device's system appearance.

On **Android**, call this method after SDK initialization and **before** opening chat. It sets the mode for chat screens opened later, but does not update an already displayed chat. On **iOS**, it also updates the current chat.

The success callback runs after the mode is set. Missing or unsupported values are delivered to the error callback. Open chat from the success callback to ensure the mode is set first.

```javascript
MobileMessaging.setUIMode('dark', function () {
    MobileMessaging.showChat();
}, function (error) {
    console.error(error);
});
```

To return to the system appearance, set `'auto'` before opening chat again on Android:

```javascript
MobileMessaging.setUIMode('auto');
```

## Legacy design

> ### Deprecated:
> The legacy design and its customization APIs, including `setChatCustomization()` and `setWidgetTheme()`, are deprecated. Use the [new design](#new-design) together with `setUIMode()` instead.

The customization APIs and named widget themes below are retained temporarily for existing integrations. They do not enable the new design. `MobileMessaging.setWidgetTheme()` selects a named legacy widget theme; it does not select the design.

### Customize In-app chat
You can define your own custom appearance for chat view by passing json containing predefined fields to `MobileMessaging.setChatCustomization();`. Call this method before loading the chat, once our SDK has been initialised, for the changes to be applied.
We offer an example on chat customization in the [example application](https://github.com/infobip/mobile-messaging-cordova-plugin/wiki/How-to-start-Example-application).

#### Json object fields
- Status bar
    - `chatStatusBarBackgroundColor` (String) -- in hex format, status bar background color, Android only
    - `chatStatusBarIconsColorMode` (String) -- one of `dark` or `light`, status bar icon color mode
- Toolbar
    - `chatToolbar` (Object) -- a [Toolbar Json fields](#toolbar-json-fields), used in the chat screen
    - `attachmentPreviewToolbar` (Object) -- a [Toolbar Json fields](#toolbar-json-fields), used in the attachment preview screen
    - `attachmentPreviewToolbarSaveMenuItemIcon` (String) -- icon resource (path to file) for the Save menu item in the attachment preview toolbar, Android only
    - `attachmentPreviewToolbarMenuItemsIconTint` (String) -- in hex format, tint color of attachment preview toolbar menu item icons
- Network Connection Error (displayed as a snackbar when the internet connection is lost)
    - `networkErrorText` (String) -- network connection error text
    - `networkErrorTextColor` (String) -- in hex format, network connection error text color
    - `networkErrorTextAppearance` (String) -- text appearance for network connection error text, Android only
    - `networkErrorLabelBackgroundColor` (String) -- in hex format, network connection error background color
    - `networkErrorIcon` (String) -- Android only. Icon resource (path to file) for the network connection error
    - `networkErrorIconTint` (String) -- Android only. In hex format, tint color of the network connection error icon
- Chat Error Banner (displayed for chat operation errors like message send failures)
    - `chatBannerErrorTextColor` (String) -- in hex format, chat error banner text color
    - `chatBannerErrorTextAppearance` (String) -- text appearance for chat error banner text, Android only
    - `chatBannerErrorBackgroundColor` (String) -- in hex format, chat error banner background color
    - `chatBannerErrorIcon` (String) -- Android only. Icon resource (path to file) for the chat error banner
    - `chatBannerErrorIconTint` (String) -- Android only. In hex format, tint color of the chat error banner icon
- Full Screen Error (displayed when chat fails to load completely)
    - `chatFullScreenErrorTitleText` (String) -- full screen error title text
    - `chatFullScreenErrorTitleTextColor` (String) -- in hex format, full screen error title text color
    - `chatFullScreenErrorTitleTextAppearance` (String) -- text appearance for full screen error title text, Android only
    - `chatFullScreenErrorDescriptionText` (String) -- full screen error description text
    - `chatFullScreenErrorDescriptionTextColor` (String) -- in hex format, full screen error description text color
    - `chatFullScreenErrorDescriptionTextAppearance` (String) -- text appearance for full screen error description text
    - `chatFullScreenErrorBackgroundColor` (String) -- in hex format, full screen error background color
    - `chatFullScreenErrorIcon` (String) -- icon resource (path to file) for the full screen error
    - `chatFullScreenErrorIconTint` (String) -- in hex format, tint color of the full screen error icon
    - `chatFullScreenErrorRefreshButtonText` (String) -- full screen error refresh button text
    - `chatFullScreenErrorRefreshButtonTextColor` (String) -- in hex format, full screen error refresh button text color
    - `chatFullScreenErrorRefreshButtonVisible` (Boolean) -- whether the full screen error refresh button is visible
- Chat
    - `chatBackgroundColor` (String) -- in hex format, chat background color
    - `chatProgressBarColor` (String) -- in hex format, chat loading progress bar color
- Input
    - `chatInputTextAppearance` (String) -- text appearance for chat input text, Android only
    - `chatInputTextColor` (String) -- in hex format, chat input text color
    - `chatInputBackgroundColor` (String) -- in hex format, chat input background color
    - `chatInputHintText` (String) -- chat input hint text (placeholder)
    - `chatInputHintTextColor` (String) -- in hex format, chat input hint text color
    - `chatInputAttachmentIcon` (String) -- icon resource (path to file) for the chat input attachment button
    - `chatInputAttachmentIconTint` (String) -- in hex format, tint color of the chat input attachment button icon
    - `chatInputAttachmentDisabledIconTint` -- in hex format, tint color of the disabled chat input attachment button icon
    - `chatInputAttachmentBackgroundDrawable` (String) -- drawable resource (path to file) for the chat input attachment button background
    - `chatInputAttachmentBackgroundColor` (String) -- in hex format, background color of the chat input attachment button
    - `chatInputSendIcon` (String) -- icon resource (path to file) for the chat input send button
    - `chatInputSendIconTint` (String) -- in hex format, tint color of the chat input send button icon
    - `chatInputSendDisabledIconTint` -- in hex format, tint color of the disabled chat input send button icon
    - `chatInputSendBackgroundDrawable` (String) -- drawable resource (path to file) for the chat input send button background
    - `chatInputSendBackgroundColor` (String) -- in hex format, background color of the chat input send button
    - `chatInputSeparatorLineColor` (String) -- in hex format, separator line color between the chat and the chat input
    - `chatInputSeparatorLineVisible` (Boolean) -- whether the separator line between the chat and the chat input is visible
    - `chatInputCursorColor` (String) -- in hex format, chat input cursor color
    - `chatInputCharCounterTextAppearance` (String) -- text appearance for the chat input character counter (Android only)
    - `chatInputCharCounterDefaultColor` (String) -- in hex format, chat input character counter color when the character count is within the limit
    - `chatInputCharCounterAlertColor` (String) -- in hex format, chat input character counter color when the character count exceeds the limit

#### Toolbar Json fields
- `backgroundColor` (String) -- in hex format, toolbar background color
- `navigationIcon` (String) -- icon resource (path to file) for the navigation button
- `navigationIconTint` (String) -- in hex format, navigation icon tint color
- `titleTextAppearance` (String) -- text appearance for the toolbar title
- `titleTextColor` (String) -- in hex format, toolbar title text color
- `titleText` (String) -- toolbar title text
- `titleCentered` (Boolean) -- whether the toolbar title is centered
- `subtitleTextAppearance` (String) -- text appearance for the toolbar subtitle, Android only
- `subtitleTextColor` (String) -- in hex format, toolbar subtitle text color, Android only
- `subtitleText` (String) -- toolbar subtitle text, Android only
- `subtitleCentered` (Boolean) -- whether the toolbar subtitle is centered, Android only

Note: Same style can be achieved in a xml format of android styles. Define your own [theme](https://github.com/infobip/mobile-messaging-sdk-android/wiki/In%E2%80%90app-chat#theme).

#### Livechat widget theme

Livechat widget themes are defined on the [Live chat widget setup page](https://portal.infobip.com/apps/livechat/widgets) on Infobip Portal. You can define multiple custom themes and customize various widget attributes, read [Livechat documentation](https://www.infobip.com/docs/live-chat/widget-customization) to get information about all possible widget customization options.

To set Livechat theme in In-app chat you must:
1. Define the name and values of your theme(s) in a JSON format, under widget section _Theme_ -> _Advanced Customization_, in Infobip Portal.
2. Once you know the names of your themes, you can use them with the deprecated `MobileMessaging.setWidgetTheme()` function while migrating.

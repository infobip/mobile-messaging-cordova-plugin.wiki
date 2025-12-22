# How to enable logging

From the plugin version 7.2.1 onwards, set the `loggingEnabled: true` parameter at the top level of your initialization configuration to enable logging. This feature is available for both iOS and Android platforms and allows you to view native platform logs directly in your Cordova JS console.

## Configuration

Add the `loggingEnabled` parameter at the root level of your configuration object:

```javascript
MobileMessaging.init({
    applicationCode: '<Your Application Code>',
    loggingEnabled: true,
    ...
});
```

See the complete example in the [Example App](https://github.com/infobip/mobile-messaging-cordova-plugin/blob/master/example/www/js/app.js#L72).

## How it works

When logging is enabled:
- Native SDK logs from both iOS and Android are automatically forwarded to the Cordova JS console
- Platform native logs are displayed using `console.log()`

## Platform-specific behavior

### iOS
- Logs appear in both Xcode console and Cordova JS console when logging is enabled

### Android
- When enabled, logs appear in Cordova JS console, otherwise you can find logs in Android Logcat

<details><summary>Expand for the versions before 7.2.1</summary>
<p>

To enable logging on iOS parameter `logging: true` needs to be provided to initialization configuration, as in the [Example App](https://github.com/infobip/mobile-messaging-cordova-plugin/blob/master/example/www/js/app.js#L72)

```javascript
MobileMessaging.init({
    applicationCode: '<Your Application Code>',
    ios: {
        notificationTypes: ['alert', 'badge', 'sound'],
        logging: true,
    },
    ...
});
```

</p>
</details>

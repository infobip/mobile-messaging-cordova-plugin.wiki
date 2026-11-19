# FCM token handling on depersonalization

> **Available since: [8.8.0](https://github.com/infobip/mobile-messaging-cordova-plugin/releases/tag/8.8.0).** This option is not available in Cordova plugin version 8.7.0 or earlier.

On Android, set `android.appManagedFcmTokenLifecycle` to `true` to let your application manage FCM token deletion and renewal during depersonalization and repersonalization.

```javascript
document.addEventListener('deviceready', function () {
    MobileMessaging.init(
        {
            applicationCode: 'your-application-code',
            android: {
                appManagedFcmTokenLifecycle: true,
            },
        },
        () => {
            console.log('Mobile Messaging initialization started');
        },
        (error) => {
            console.error('Mobile Messaging initialization failed', error);
        }
    );
});
```

This setting is Android-only and defaults to `false`. The value is forwarded on every `init()` call: pass `true` on each initialization to keep application-managed behavior. Passing `false`, omitting the key, or omitting the entire `android` object overwrites any previous `true` with `false` and restores SDK-managed behavior.

The initialization success callback indicates that initialization has started. Subscribe to `registrationUpdated` to know when the SDK is ready. See [Library events](Library-events).

This option applies to Android FCM builds. Huawei SDK 9.6.0 does not expose the corresponding native setting; the plugin skips it on that SDK and logs a warning if `true` is requested.

For token lifecycle behavior and application responsibilities, see the native Android SDK guide: [FCM token handling on depersonalization](https://github.com/infobip/mobile-messaging-sdk-android/wiki/FCM-token-handling-on-depersonalization).

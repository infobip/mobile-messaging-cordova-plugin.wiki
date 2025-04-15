From [version 6.2.0](https://github.com/infobip/mobile-messaging-cordova-plugin/releases/tag/6.2.0), we've added a callback parameter
to the Mobile Messaging SDK init() method. This callback function will be called after a successful start of Mobile Messaging SDK 
initialization. No Mobile Messaging SDK method can be called inside the callback as it is not yet fully initialized.
To know when the Mobile Messaging SDK is fully initialized, you can register for a [registrationUpdated](Library-events) event.

1. Make sure to check the software requirements on [this page](https://github.com/infobip/mobile-messaging-cordova-plugin?tab=readme-ov-file#requirements).
2. Reinstall the plugin (`cordova plugin rm com-infobip-plugins-mobilemessaging`, `cordova plugin add com-infobip-plugins-mobilemessaging --save`).
3. Add back the variables which you have previously set for the plugin in the `config.xml` file:
```xml
...
    <plugin name="com-infobip-plugins-mobilemessaging" spec="<current plugin version>">
        <variable name="IOS_EXTENSION_APP_CODE" value="{YOUR APPLICATION CODE FROM INFOBIP PORTAL}" />
        <variable name="IOS_EXTENSION_APP_GROUP" value="{APP GROUP ID FROM APPLE PORTAL}" />
        <variable name="HUAWEI_SENDER_ID" value="{Huawei App ID}" />
    </plugin>
...
```
4. Run `cordova build` to apply the variables.

Additional resources:
- Make sure to check docs for integrating Notification Service Extension to your app: [Delivery improvements and rich content notifications](Delivery-improvements-and-rich-content-notifications).

Troubleshooting:
- If any issue occur, first try removing the Android or iOS platform: `cordova platform rm (ios/android)` and then add it again: `cordova platform add (ios/android)`.


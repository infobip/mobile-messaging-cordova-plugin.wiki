- Install "cordova-plugin-inappbrowser" plugin
- Register event handler for notification tapping in MobileMessaging
```javascript
MobileMessaging.register("notificationTapped", function (message) {
  if (message.customPayload && message.customPayload.url) {
    var url = message.customPayload.url;
    cordova.InAppBrowser.open(url, "_blank", "location=yes");
  }
});
```
- Now you can send push message with custom payload and "url" field through api or portal
```json
"customPayload": {
   "url": "http://infobip.com/"
}
```
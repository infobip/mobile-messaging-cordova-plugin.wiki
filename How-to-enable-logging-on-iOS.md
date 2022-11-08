To enable logging on iOS parameter `logging: true` needs to be provided to initialization configuration, as in the [Example App](https://github.com/infobip/mobile-messaging-cordova-plugin/blob/master/example/www/js/app.js#L72)

```javascript
MobileMessaging.init(
            {
                applicationCode: '<Your Application Code>',
                ios: {
                    notificationTypes: ['alert', 'badge', 'sound'],
                    logging: true,
                },
                ...
            }
);
```
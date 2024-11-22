## Create custom notification channel with custom sound for Android

In order to enable custom sound for notifications, you need to create a custom notification channel. This is done by adding `notificationChannelId`, `notificationChannelName` and `notificationSound` as part of android configuration in the `MobileMessaging.init` method.
Note that all three fields must be provided and not null or empty strings.

```javascript
MobileMessaging.init({
                    applicationCode: APP_CODE,
                    ...
                    android: {
                        notificationChannelId: "test-channel-id",
                        notificationChannelName: "Test Channel Name",
                        notificationSound: "my_sound"
                    }
                });
```

More about Android notification channels can be read here: [Android Developers - Notification Channels](https://developer.android.com/develop/ui/views/notifications/channels)

This will create a new custom notification channel with the given `notificationChannelId` and `notificationChannelName` and set the custom sound for notifications. The sound file should be placed in the Android `res/raw` directory of your project.

## Add sound file to the application project
Place custom sound files in your project in `res/raw` directory. If the folder does not exist, create it. Make sure that your file is in one of the [supported audio formats](https://developer.android.com/guide/topics/media/media-formats.html#audio-formats).

## Why don't I hear my custom sound?

MobileMessaging SDK builds notification in notification center by using default device sound. Default sound is played if:
- custom sound name isn't set in send message API request

Sound will not be played if:
- sound file targeted by API is not found by the provided name (valid name: `my_sound.wav`)
- sound file is not valid - file is of wrong extension

> NOTE: Prerequisite for playing any sound is that sound is enabled for device and for your application.
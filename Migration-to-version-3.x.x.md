### Changes for Android platform
We've migrated Android MobileMessaging SDK used within the plugin to [AndroidX](https://developer.android.com/jetpack/androidx/migrate), changed `com.google.firebase:firebase-messaging` to `22.0.0` version which has some breaking changes, changed `com.google.android.gms:play-services-location` version to `18.0.0`.

### Changes in Huawei platform
We've migrated Huawei MobileMessaging SDK used within the plugin to [AndroidX](https://developer.android.com/jetpack/androidx/migrate), changed `com.huawei.hms:push` to `6.3.0.302`. However for 3.0.0-rc versions geofencing module isn't yet supported on huawei, because huawei geo library used within Huawei MobileMessaging SDK needs to be migrated to the newer version.

#### Changes in Android SDK versions:
 * min supported version was changed from 14 to 22
 * max supported version was changed from 29 to 31
 
#### Changes in registering for push notifications in Firebase:

It's not needed to provide variable ANDROID_FIREBASE_SENDER_ID in config.xml
```xml
    <plugin name="com-infobip-plugins-mobilemessaging" spec="...">
        <variable name="ANDROID_FIREBASE_SENDER_ID" value="Firebase Sender ID" />
    </plugin>
```
For registering in Firebase perform following steps:

1. Get the Firebase configuration file (google-services.json) as described in <a href="https://firebase.google.com/docs/android/setup#add-config-file" target="_blank">[`Firebase documentation`](https://firebase.google.com/docs/android/setup#add-config-file)</a> and put it to the root application folder.
2. Add following to your config.xml
```xml
   <platform name="android">
      <resource-file src="google-services.json" target="app/google-services.json" />
      <preference name="GradlePluginGoogleServicesEnabled" value="true"/>
      ...
  </platform>
```

#### Security improvements

Starting from [3.0.0-rc1](https://github.com/infobip/mobile-messaging-cordova-plugin/releases/tag/3.0.0-rc1) version we removed deprecated ECB cryptor from our Android/Huawei MobileMessaging SDK, so if you have installations of the application with MobileMessaging plugin version < [2.0.0](https://github.com/infobip/mobile-messaging-cordova-plugin/releases/tag/2.0.0) (it actually means that data encrypted with old algorithm needs to be migrated), add preference "IB_ANDROID_USE_CRYPTOR_MIGRATION" into `confix.xml`, you can check how it's done in [Example](https://github.com/infobip/mobile-messaging-cordova-plugin/blob/release-3.0.0/example/config.xml#L40)
```xml
<preference name="IB_ANDROID_USE_CRYPTOR_MIGRATION" value="true" />
```

#### Geofencing changes

Geofencing feature isn't yet enabled in rc releases, it'll be updated later.

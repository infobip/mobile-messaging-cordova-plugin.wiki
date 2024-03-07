### Changes for Android platform
To comply with security recommendations the following changes have been made to the backup policy:

Only shared preferences related to the SDK are being backed up to the cloud, along with the database. Device to device transfer is disabled to avoid registration's data processing issues. These rules can be overridden at the application level. For more information check this [Backup-rules page](https://github.com/infobip/mobile-messaging-sdk-android/wiki/Backup-rules).

[`usesCleartextTraffic`](https://developer.android.com/privacy-and-security/security-config#CleartextTrafficPermitted) is now disabled by default: deeplinks, web views and images should utilize https protocol. In case http needs to be enabled, in your application's AndroidManifest file override the value as following:
```xml
<application
    android:usesCleartextTraffic="true"
    tools:replace="android:usesCleartextTraffic"
    tools:targetApi="m" />
```

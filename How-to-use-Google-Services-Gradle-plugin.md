In order to use <a href="https://developers.google.com/android/guides/google-services-plugin" target="_blank">Google Services Gradle Plugin</a> and `google-services.json` file:

1. Check if you have `ANDROID_FIREBASE_SENDER_ID` variable added to `config.xml` for Mobile Messaging plugin:
   ```xml
   <plugin name="com-infobip-plugins-mobilemessaging" spec="...">
      <variable name="ANDROID_FIREBASE_SENDER_ID" value="Firebase Sender ID" />
   </plugin>
   ```
> If `ANDROID_FIREBASE_SENDER_ID` was added previously, verify that there is no `google_app_id` in `/platforms/android/app/src/main/res/values/strings.xml`. If `google_app_id` is present, delete it.

2. Сopy-paste `google-services.json` file to `platforms/android/app`, make sure that package name in the file matches the application package name.
3. Add preference `GradlePluginGoogleServicesEnabled` with value `true` to the `config.xml` file, as described in [Cordova 9.0.0 announcement](https://cordova.apache.org/announcements/2020/06/29/cordova-android-9.0.0.html)
   ```xml
   <config-file target="config.xml" parent="/*">
    <preference name="GradlePluginGoogleServicesEnabled" value="true" />
   </config-file>
   ```
4. Run `cordova prepare android`
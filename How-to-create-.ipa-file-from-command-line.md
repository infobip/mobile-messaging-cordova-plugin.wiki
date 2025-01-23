Cordova provides the possibility to build .ipa file from command line [using build.json](https://cordova.apache.org/docs/en/10.x/guide/platforms/ios/#using-buildjson), but with our plugin we faced with some restrictions for iOS platform.

Mobile Messaging plugin adds [Notification Extension target](https://github.com/infobip/mobile-messaging-cordova-plugin/wiki/Delivery-improvements-and-rich-content-notifications) for delivery  improvements and rich content notifications, but Cordova, unfortunately, doesn't support manual provisioning for multiple targets, while building using "build.json" file, so only automatic provisioning can be used.

In order to build .ipa from command line using "build.json":

1. Add `IOS_OVERRIDE_EXTENSION_SIGNING` variable with value="true" for plugin into `config.xml` file:
```xml
<plugin name="com-infobip-plugins-mobilemessaging" spec="...">
    ...
    <variable name="IOS_OVERRIDE_EXTENSION_SIGNING" value="true" />
</plugin>
```
2. Run `cordova prepare ios` command in order to apply variable from the first step
3. Add `"developmentTeam"`, `"codeSignIdentity"`, `"packageType"`, `"automaticProvisioning": true` into `build.json`
4. Add `"iCloudContainerEnvironment": "Production"` or `"iCloudContainerEnvironment": "Development"` into `build.json`

>**Notice:**
>iCloud Document capability is used to enable document picker for [In-app chat attachments sending](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/In%E2%80%90app-chat#sending-attachments)

5. Add buildFlags with extension signing parameters `MM_EXTENSION_DEVELOPMENT_TEAM` and `MM_EXTENSION_CODE_SIGN_IDENTITY`

```json
{
  "ios": {
    "debug": {
      "codeSignIdentity": "iPhone Developer",
      "developmentTeam": "XXXXXXX",
      "packageType": "development",
      "automaticProvisioning": true,
      "iCloudContainerEnvironment": "Development",
      "buildFlag": [
        "MM_EXTENSION_DEVELOPMENT_TEAM=XXXXXXX",
        "MM_EXTENSION_CODE_SIGN_IDENTITY=iPhone Developer"
      ]
    },
    "release": {
      "codeSignIdentity": "iPhone Distribution",
      "developmentTeam": "XXXXXXX",
      "packageType": "development",
      "automaticProvisioning": true,
      "iCloudContainerEnvironment": "Production",
      "buildFlag": [
        "MM_EXTENSION_DEVELOPMENT_TEAM=XXXXXXX",
        "MM_EXTENSION_CODE_SIGN_IDENTITY=iPhone Distribution"
      ]
    }
  }
}
```
6. Run the following command to create an .ipa file:
```
cordova build ios --device --release --buildConfig "build.json"
```

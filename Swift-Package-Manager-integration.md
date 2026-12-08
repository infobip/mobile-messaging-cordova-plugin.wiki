# Swift Package Manager Integration

Mobile Messaging Cordova plugin **8.5.0** was the first release to support Swift Package Manager (SPM) alongside CocoaPods. Starting with plugin **9.0.0**, SPM is the only supported integration on iOS.

## Background

| Plugin version | cordova-ios version | Dependency manager used |
|---|---|---|
| **8.5.0 through 8.x** | **8.0.0 or newer** | Swift Package Manager (`Package.swift`) |
| **8.5.0 through 8.x** | **7.x** | CocoaPods (`<podspec>` in `plugin.xml`; legacy) |
| **9.x** | **8.0.0 or newer** | Swift Package Manager only (`Package.swift`) |

In the 8.5+ release line before 9.0.0, the plugin ships both dependency declarations. The installed `cordova-ios` version determines which one is used when you add the iOS platform; there is no separate plugin setting to toggle. Plugin 9.0.0 removes the `<podspec>` and cannot be used with cordova-ios 7.

See the [8.5.x migration guide](Migration-to-version-8.5.x) for the introduction of dual support and the [9.0.x migration guide](Migration-to-version-9.0.x) for the removal of CocoaPods.

---

## Prerequisites for SPM

To use SPM you need:

- **cordova-ios v8.0.0 or higher**
- **Xcode 16 or higher**
- **NodeJS 20.17 or higher** 
- **iOS deployment target 15.0 or higher** (set in your `config.xml`)

The official release notes for Cordova iOS v8 can be found [here](https://cordova.apache.org/announcements/2025/11/23/cordova-ios-8.0.0.html).

---

## Migrating from CocoaPods to SPM

### 1. Update the packages

Choose the plugin major version you want to use. Both paths below use cordova-ios 8 and SPM.

- [Stay on plugin 8.x](#stay-on-plugin-8x)
- [Use plugin 9.x](#use-plugin-9x)

#### Stay on plugin 8.x

In `package.json`, use plugin 8.5.0 or later in the 8.x line. If you are already on a compatible 8.x release, keep your plugin version; you only need to move the iOS platform to cordova-ios 8.

```json
"devDependencies": {
    "cordova-ios": "^8.0.0",
    "com-infobip-plugins-mobilemessaging": "^8.5.0"
}
```

Use `~8.5.0` instead if you specifically want to stay on 8.5.x.

#### Use plugin 9.x

For a new integration on 9.x or an upgrade from 8.x to the SPM-only release, use:

```json
"devDependencies": {
    "cordova-ios": "^8.0.0",
    "com-infobip-plugins-mobilemessaging": "^9.0.0"
}
```

After choosing either version, install:

```bash
npm install
```

### 2. Ensure your `config.xml` has the correct deployment target

```xml
<platform name="ios">
    <preference name="SwiftVersion" value="5.0" />
    <preference name="deployment-target" value="15.0" />
</platform>
```

### 3. Re-add the iOS platform

In case the application was using `cordova-ios@7.x.x` previously, the iOS platform needs to be removed and re-added to the project.
Remove and re-add the iOS platform so cordova-ios v8 sets up SPM instead of CocoaPods:

```bash
cordova platform remove ios
cordova platform add ios
```

Cordova configures the Swift package integration for the regenerated platform. If `IOS_EXTENSION_APP_GROUP` is set, the plugin also adds the Notification Service Extension (NSE). Xcode resolves the Mobile Messaging SDK and its dependencies through SwiftPM when building.


### 4. Open and build

Open the generated iOS `App.xcodeproj` in Xcode and build normally. This plugin does not require a Podfile or `pod install`.

---

## What changes with SPM

| | CocoaPods (cordova-ios v7, **DEPRECATED**, plugin before 9.0.0) | SPM (cordova-ios v8+) |
|---|---|---|
| Dependency resolution | `pod install` at prepare time | Xcode resolves packages at build time |
| Lockfile | `Podfile.lock` | `Package.resolved` |
| Workspace structure | `Pods/` directory alongside the project | `packages/` directory inside the platform folder |

---

## Notification delegate

On both plugin versions, the standard Cordova integration installs the notification delegate automatically. No app-level import or installer call is required.

On **9.x**, the native SDK provides `MobileMessagingPluginApplicationDelegate` through the `MobileMessaging` module. If your own Swift code calls the delegate directly on 9.x, use `import MobileMessaging`. This import is not a migration step for 8.x.

---

## Notification Service Extension

If you use the Notification Service Extension (for delivery improvements and rich push), the `IOS_EXTENSION_APP_GROUP` configuration in the application's `config.xml` file needs to be set, and the plugin handles the rest automatically with the `after_prepare` hook.

> ### Notice
> CocoaPods only (**DEPRECATED**, plugin versions before 9.0.0): the extension pod was added to the Podfile.

---

## Staying on Cordova iOS 7 (historical)

> ### Notice
> CocoaPods is supported only by plugin versions before 9.0.0. If you must remain on cordova-ios v7, stay on a pre-9 release (for example, plugin 8.x). These versions are legacy and will not receive new iOS SDK updates; plugin 9.0.0 and later require cordova-ios v8+ and SPM.

Do not upgrade to plugin 9.0.0 while remaining on cordova-ios v7. Upgrade Cordova iOS to v8 or later before moving to plugin 9.0.0.

---

## Troubleshooting

### SPM package resolution fails

Ensure you have a stable internet connection when running `cordova platform add ios` for the first time, as Xcode needs to fetch packages from GitHub.

### Deployment target warning

If you see a warning about deployment target being too low (e.g. 11.0), ensure your `config.xml` has `deployment-target` set to `15.0` or higher inside `<platform name="ios">`.

### Still seeing CocoaPods being used after upgrading cordova-ios

Check that the app uses plugin **8.5.0 or newer** with **cordova-ios 8 or newer**. An 8.x app still on cordova-ios 7 uses CocoaPods by design. If the iOS platform was generated before the upgrade, save any changes under `platforms/ios` before removing and re-adding it:

```bash
cordova platform remove ios
cordova platform add ios@8
```

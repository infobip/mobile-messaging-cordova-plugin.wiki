# Migration from `8.x` to `9.0.x`

Version 9.0.0 makes **Swift Package Manager (SPM)** the only integration for the iOS side of the plugin. CocoaPods support is removed.

> ### Notice
> CocoaPods integration (cordova-ios v7) is **DEPRECATED** and not supported from plugin version 9.0.0 onwards. Plugin versions before 9.0.0 keep working with CocoaPods, but won't receive iOS updates.

## What changed

### iOS: Swift Package Manager only

- The `<podspec>` block was removed from `plugin.xml`. Swift Package Manager resolves the iOS dependencies declared in `Package.swift`.
- **cordova-ios v8.0.0 or higher is required.** There is no CocoaPods fallback anymore.
- The Notification Service Extension is still integrated automatically when `IOS_EXTENSION_APP_GROUP` is set. Its dependency now always comes from `Package.swift`; the plugin no longer edits a `Podfile` or runs `pod install`.
- The plugin installs the notification delegate automatically via the `after_prepare` hook.

## Choosing your path

### Already on cordova-ios v8 (SPM)

If your application already uses cordova-ios v8 (SPM, available since plugin version 8.5.0), update the plugin version:

```bash
cordova plugin remove com-infobip-plugins-mobilemessaging
cordova plugin add com-infobip-plugins-mobilemessaging@9.0.x
```

Then re-add the iOS platform, so the new package versions are resolved:

```bash
cordova platform remove ios
cordova platform add ios@8
```

### Still on cordova-ios v7 (CocoaPods)

You have two options:

1. **Upgrade to cordova-ios v8 and plugin 9.0.x (recommended).** Follow the [Migrating from CocoaPods to SPM](Swift-Package-Manager-integration#migrating-from-cocoapods-to-spm) steps of the Swift Package Manager integration guide, using plugin version `^9.0.0`.

   **Prerequisites:**
   - **cordova-ios v8.0.0 or higher**
   - **Xcode 16 or higher**
   - **NodeJS 20.17 or higher**
   - **iOS deployment target 15.0 or higher**

2. **Stay on cordova-ios v7 and plugin 8.x (DEPRECATED).** Pin the plugin to version 8.x in your `package.json`:

   ```json
   "devDependencies": {
       "cordova-ios": "^7.1.1",
       "com-infobip-plugins-mobilemessaging": "^8.0.0"
   }
   ```

   Plugin 8.x keeps working with CocoaPods, but won't get newer iOS SDK versions, features or fixes.

## See also

- [Swift Package Manager integration](Swift-Package-Manager-integration): full guide, prerequisites, and troubleshooting
- [Migration guide to version 8.5.x](Migration-to-version-8.5.x): introduction of SPM support

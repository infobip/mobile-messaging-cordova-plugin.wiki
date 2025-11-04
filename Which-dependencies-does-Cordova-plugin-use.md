# Which dependencies does Cordova plugin use?

The Infobip Mobile Messaging SDK plugin for Cordova uses various open-source dependencies across Cordova, Android native and iOS native layers. This page lists all dependencies with their respective licenses to provide transparency about what libraries are included when you integrate our plugin.

The plugin is licensed under [Apache License 2.0](https://github.com/infobip/mobile-messaging-cordova-plugin/blob/master/LICENSE).

## Cordova Dependencies

Cordova dependencies are specified in [`package.json`](https://github.com/infobip/mobile-messaging-cordova-plugin/blob/master/package.json):

| Library                                                      | License    | Links                                                                    |
|--------------------------------------------------------------|------------|--------------------------------------------------------------------------|
| [Cordova Android](https://github.com/apache/cordova-android) | Apache 2.0 | [License](https://github.com/apache/cordova-android/blob/master/LICENSE) |
| [Cordova iOS](https://github.com/apache/cordova-ios)         | Apache 2.0 | [License](https://github.com/apache/cordova-ios/blob/master/LICENSE)     |

## Cordova Dev Dependencies

| Library                                                                              | License | Links                                                                                   |
|--------------------------------------------------------------------------------------|---------|-----------------------------------------------------------------------------------------|
| [browserify](https://github.com/browserify/browserify)                               | MIT     | [License](https://github.com/browserify/browserify/blob/master/LICENSE)                 |
| [jasmine-core](https://github.com/jasmine/jasmine)                                   | MIT     | [License](https://github.com/jasmine/jasmine/blob/main/LICENSE)                         |
| [karma](https://github.com/karma-runner/karma)                                       | MIT     | [License](https://github.com/karma-runner/karma/blob/master/LICENSE)                    |
| [karma-browserify](https://github.com/nikku/karma-browserify)                        | MIT     | [License](https://github.com/nikku/karma-browserify/blob/master/LICENSE)                |
| [karma-jasmine](https://github.com/karma-runner/karma-jasmine)                       | MIT     | [License](https://github.com/karma-runner/karma-jasmine/blob/master/LICENSE)            |
| [karma-junit-reporter](https://github.com/karma-runner/karma-junit-reporter)         | MIT     | [License](https://github.com/karma-runner/karma-junit-reporter/blob/master/LICENSE)     |
| [karma-phantomjs-launcher](https://github.com/karma-runner/karma-phantomjs-launcher) | MIT     | [License](https://github.com/karma-runner/karma-phantomjs-launcher/blob/master/LICENSE) |
| [watchify](https://github.com/browserify/watchify)                                   | MIT     | [License](https://github.com/browserify/watchify/blob/master/LICENSE)                   |

## Android Dependencies

Android dependencies are specified in [`libs/android/mobile-messaging-aar.gradle`](https://github.com/infobip/mobile-messaging-cordova-plugin/blob/master/libs/android/mobile-messaging-aar.gradle):

| Library                                                                                                                                                                                   | License    | Links                                                                                              |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------|----------------------------------------------------------------------------------------------------|
| [Android Material Components](https://github.com/material-components/material-components-android)                                                                                         | Apache 2.0 | [License](https://github.com/material-components/material-components-android/blob/master/LICENSE)  |
| [AndroidX AppCompat](https://developer.android.com/jetpack/androidx/releases/appcompat)                                                                                                   | Apache 2.0 | [License](https://mvnrepository.com/artifact/androidx.appcompat/appcompat)                         |
| [AndroidX Core](https://mvnrepository.com/artifact/androidx.core/core)                                                                                                                    | Apache 2.0 | [License](https://github.com/androidx/androidx/blob/androidx-main/LICENSE.txt)                     |
| [AndroidX ExifInterface](https://developer.android.com/jetpack/androidx/releases/exifinterface)                                                                                           | Apache 2.0 | [License](https://developer.android.com/license)                                                   |
| [AndroidX Legacy Support v4](https://developer.android.com/jetpack/androidx/releases/legacy)                                                                                              | Apache 2.0 | [License](https://developer.android.com/license)                                                   |
| [AndroidX Lifecycle Runtime KTX](https://developer.android.com/jetpack/androidx/releases/lifecycle)                                                                                       | Apache 2.0 | [License](https://mvnrepository.com/artifact/androidx.lifecycle/lifecycle-runtime-ktx)             |
| [Google Firebase Messaging](https://github.com/firebase/firebase-android-sdk/tree/main/firebase-messaging)                                                                                | Apache 2.0 | [License](https://github.com/firebase/firebase-android-sdk?tab=Apache-2.0-1-ov-file#readme)        |
| [Infobip Mobile Messaging Android Chat SDK](https://github.com/infobip/mobile-messaging-sdk-android/tree/master/infobip-mobile-messaging-android-chat-sdk)                                | Apache 2.0 | [License](https://github.com/infobip/mobile-messaging-sdk-android?tab=Apache-2.0-1-ov-file#readme) |
| [Infobip Mobile Messaging Android Cryptor Migration](https://github.com/infobip/mobile-messaging-sdk-android/tree/master/infobip-mobile-messaging-android-cryptor-migration) *(optional)* | Apache 2.0 | [License](https://github.com/infobip/mobile-messaging-sdk-android?tab=Apache-2.0-1-ov-file#readme) |
| [Infobip Mobile Messaging Android Inbox SDK](https://github.com/infobip/mobile-messaging-sdk-android/tree/master/infobip-mobile-messaging-android-inbox-sdk)                              | Apache 2.0 | [License](https://github.com/infobip/mobile-messaging-sdk-android?tab=Apache-2.0-1-ov-file#readme) |
| [Infobip Mobile Messaging Android SDK](https://github.com/infobip/mobile-messaging-sdk-android)                                                                                           | Apache 2.0 | [License](https://github.com/infobip/mobile-messaging-sdk-android?tab=Apache-2.0-1-ov-file#readme) |

## Huawei Dependencies

When building with Huawei HMS support (for devices without Google Play Services), the following Huawei-specific dependencies are used instead of the Android versions:

| Library                                                                                                                                                                                | License    | Links                                                                                         |
|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------|-----------------------------------------------------------------------------------------------|
| [Infobip Mobile Messaging Huawei Chat SDK](https://github.com/infobip/mobile-messaging-sdk-huawei/tree/master/infobip-mobile-messaging-huawei-chat-sdk)                                | Apache 2.0 | [License](https://github.com/infobip/mobile-messaging-huawei?tab=Apache-2.0-1-ov-file#readme) |
| [Infobip Mobile Messaging Huawei Inbox SDK](https://github.com/infobip/mobile-messaging-sdk-huawei/tree/master/infobip-mobile-messaging-huawei-inbox-sdk)                              | Apache 2.0 | [License](https://github.com/infobip/mobile-messaging-huawei?tab=Apache-2.0-1-ov-file#readme) |
| [Infobip Mobile Messaging Huawei SDK](https://github.com/infobip/mobile-messaging-sdk-huawei/tree/master)                                                                              | Apache 2.0 | [License](https://github.com/infobip/mobile-messaging-huawei?tab=Apache-2.0-1-ov-file#readme) |
| [Infobip Mobile Messaging Huawei Cryptor Migration](https://github.com/infobip/mobile-messaging-sdk-huawei/tree/master/infobip-mobile-messaging-huawei-cryptor-migration) *(optional)* | Apache 2.0 | [License](https://github.com/infobip/mobile-messaging-huawei?tab=Apache-2.0-1-ov-file#readme) |


## iOS Native Dependencies

These dependencies are specified in [`ios/infobip_mobilemessaging.podspec`](https://github.com/infobip/mobile-messaging-flutter-plugin/blob/main/ios/infobip_mobilemessaging.podspec):

| Library                                                                          | License    | Links                                                                                           |
|----------------------------------------------------------------------------------|------------|-------------------------------------------------------------------------------------------------|
| [Cordova](https://github.com/apache/cordova-ios)                                 | Apache 2.0 | [License](https://github.com/apache/cordova-ios/blob/master/LICENSE)                            |
| [MobileMessaging/Core](https://github.com/infobip/mobile-messaging-sdk-ios)      | Apache 2.0 | [License](https://github.com/infobip/mobile-messaging-sdk-ios/blob/master/LICENSE)              |
| [MobileMessaging/InAppChat](https://github.com/infobip/mobile-messaging-sdk-ios) | Apache 2.0 | [License](https://github.com/infobip/mobile-messaging-sdk-ios/blob/master/LICENSE)              |
| [MobileMessaging/Inbox](https://github.com/infobip/mobile-messaging-sdk-ios)     | Apache 2.0 | [License](https://github.com/infobip/mobile-messaging-sdk-ios/blob/master/LICENSE)              |
| [MobileMessaging/WebRTCUI](https://github.com/infobip/mobile-messaging-sdk-ios)  | Apache 2.0 | [License](https://github.com/infobip/mobile-messaging-sdk-ios/blob/master/LICENSE) *(optional)* |

**Note**: The MobileMessaging iOS SDK includes vendored dependencies in its repository. For details about iOS SDK dependencies including the vendor folder, see [Which dependencies does iOS SDK use?](https://github.com/infobip/mobile-messaging-sdk-ios/wiki/Which-dependencies-does-iOS-SDK-use)
## Contents
- [What is the Emarsys SDK](#what-is-the-emarsyssdk)
- [The Flutter plug-in for SAP Emarsys Customer Engagement](#the-flutter-plug-in-for-sap-emarsys-customer-engagement)
- [1. First steps](#1-first-steps)
    - [1.1 Install the Emarsys SDK](#11-install-the-emarsys-sdk)
    - [1.2 Setup the Emarsys SDK](#12-setup-the-emarsys-sdk)
    - [1.3 setContact](#13-setcontact)
    - [1.4 clearContact](#14-clearcontact)
- [2 Push](#13-setcontact)
    - [2.1 pushSendingEnabled](#21-pushsendingenabled)
    - [2.2 pushEventStream](#22-pusheventstream)
    - [2.3 silentPushEventStream](#23-silentpusheventstream)
- [3 Config](#3-config)
    - [3.1 applicationCode](#31-applicationcode)
    - [3.2 contactFieldId](#32-contactfieldid)
    - [3.3 hardwareId](#33-hardwareid)
    - [3.4 languageCode](#34-languagecode)
    - [3.5 notificationSettings](#35-notificationsettings)
    - [3.6 sdkVersion](#36-sdkversion)
    - [3.7 flutterPluginVersion](#37-flutterpluginversion)
- [4 Data flows in the plugin](#4-Data-flows-in-the-plugin)

> __`Note`__
> 
> This product is under development and currently it doesn't support all of the native Emarsys SDK features. At the moment it is capable of setting up the Emarsys SDK, handling push messages, displaying in-app messages and supports the interface for getting the current configuration. If you'd like to use this plugin, please start by contacting your Emarsys CSM. 

## What is the Emarsys SDK
The Emarsys SDK enables you to use Mobile Engage and Predict in a very straightforward way. By incorporating the SDK in your app, we, among others, support you in handling credentials, API calls, tracking of opens and events as well as logins and logouts in the app.

## The Flutter plug-in for SAP Emarsys Customer Engagement
> __`Note`__
>
> The currently supported platforms are iOS and Android.

The Flutter plug-in for SAP Emarsys Customer Engagement is the official plug-in to help integrate Emarsys into your Flutter application. We have created a sample application to help in the integration and to give an example. The Flutter sample application is published [here](https://github.com/emartech/flutter-plugin-for-sap-emarsys-customer-engagement/tree/master/example).

On this page we won't go into details about how the underlying Emarsys SDK works and how the supported features can be used. For more detailed information about the different features, please visit the documentation for the [iOS SDK](https://github.com/emartech/ios-emarsys-sdk/wiki) or the [Android SDK](https://github.com/emartech/android-emarsys-sdk/wiki).

As this plug-in uses the respective Emarsys iOS and Emarsys Android SDK, their requirements apply ([iOS SDK Requirements](https://github.com/emartech/ios-emarsys-sdk#3-requirements), [Android SDK Requirements](https://github.com/emartech/android-emarsys-sdk#2-requirements)) 

## Requirements

### Android
* The minimum Android version should be at least API level 21.
* Requires compileSdkVersion 28 or higher.
* Emarsys SDK is using AndroidX.

### iOS
* The iOS target should be iOS 11 or higher.
* In order to be able to send push messages to your app, you need to have certifications from Apple Push Notification service (APNs).

## 1. First steps

### 1.1 Install the Emarsys SDK
To make the Emarsys SDK available for your project, you have to open the project's `pubspec.yaml` file and add this into the dependencies section:
```yml
emarsys_sdk: ^0.1.1
```
After our SDK as dependency has been added to the `pubspec.yaml`, you have to call `flutter pub get` in terminal to download the library.

The official `pub.dev` page of the plug-in is available [here](https://pub.dev/packages/emarsys_sdk).

### 1.2 Setup the Emarsys SDK
To make the SDK usable in your project, you have to do a few initial steps in the native part.
#### __Android__

Extend from `FlutterFragmentActivity` instead of `FlutterActivity` in the `android/app/.../MainActivity` it is necessary for the SDK, to be able to show In-App and Push to In-App messages

To be able to receive push messages please see the following sections to enable support for Firebase and/or Huawei services.

#### Firebase

Add google-services to your `android/app/build.gradle`

`apply plugin: 'com.google.gms.google-services'`

Then specify your google-services version in your `android/build.gradle`, under `buildscript/dependencies`

`classpath 'com.google.gms:google-services:<LATEST_VERSION>'`

Copy your google-services.json to the `android/app` directory of your Flutter application. 

Open the `AndroidManifest.xml` and add the following part in the `application` section:
```xml
<service android:name="com.emarsys.emarsys_sdk.api.EmarsysFirebaseMessagingService">
    <intent-filter>
        <action android:name="com.google.firebase.MESSAGING_EVENT" />
    </intent-filter>
</service>
```

Extend from `FlutterFragmentActivity` instead of `FlutterActivity` in the `android/app/.../MainActivity` it is necessary for the SDK, to be able to show In-App and Push to In-App messages

#### Huawei
> __Important Note__: Push sending for [Huawei is unavailable](https://developer.huawei.com/consumer/en/doc/HMSCore-Guides/emui-version-dependent-0000001050042515) for devices below API level 22!
> 
> Emarsys SDK checks if the device has Google Play Services available and if not, it is considered as a `Huawei` device. Please note that as Google Play Services is not availeble with Huawei only integrations, [Geofencing](https://github.com/emartech/android-emarsys-sdk/wiki#8-geofence) will not work!

Copy your agconnect-services.json to the `android/app` directory of your Flutter application. 

Open the `AndroidManifest.xml` and add the following parts in the `application` section:
```xml
<meta-data
    android:name="com.huawei.hms.client.channel.androidMarket"
    android:value="false" />
<meta-data
    android:name="push_kit_auto_init_enabled"
    android:value="true" />
<service android:name="com.emarsys.emarsys_sdk.api.EmarsysHuaweiMessagingService">
    <intent-filter>
        <action android:name="com.google.huawei.MESSAGING_EVENT" />
    </intent-filter>
</service>
```


#### __iOS__
Open the iOS app in `XCode` and add the following capabilities to the applications target:
* Push Notifications
* Background Modes, with `Background fetch, Remote Notifications, Background processing` enabled

Then add a `Notification Extension Service` target to your project.

Extend your `Podfile` with:
```ruby
target '<Your Notification Extension Service Name>' do
  use_frameworks!
  use_modular_headers!

  pod 'EmarsysNotificationService'
end
```

After a `pod deintegrate` and `pod install` extend your Notification Extension Service from `EMSNotificationService`
```swift
import UserNotifications
import EmarsysNotificationService

class NotificationService: EMSNotificationService {
}
```

You have to extend your `AppDelegate` from our `EmarsysAppDelegate` class to make the SDK usable and add this code part: `GeneratedPluginRegistrant.register(with: self)` to the first line of your `didFinishLaunchingWithOptions` method. So without any further modifications, your whole class should look like this:
```swift
import UIKit
import Flutter
import emarsys_sdk

@UIApplicationMain
@objc class AppDelegate: EmarsysAppDelegate {
    
    override func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey : Any]? = nil) -> Bool {
        GeneratedPluginRegistrant.register(with: self)
        return super.application(application, didFinishLaunchingWithOptions: launchOptions)
    }
}
```
#### __Flutter__
To be able to use the SDK in your project import the Emarsys plugin like in the following example
```dart
import 'package:emarsys_sdk/emarsys_sdk.dart';
```

Then in the `main` method after the `WidgetsFlutterBinding.ensureInitialized();` line you have to setup the Emarsys SDK with config:
> __`IMPORTANT`__
>
>  Please make sure that `WidgetsFlutterBinding.ensureInitialized();` has been added to the first line of the main method.

``` dart
void main() {
  WidgetsFlutterBinding.ensureInitialized();
  Emarsys.setup(
      EmarsysConfig(<applicationCode: String>));

  runApp(MyApp());
}
```

### 1.3 setContact
After application setup is finished, you can use `setContact` method to identify the user with a `contactFieldId` and a `contactFieldValue`.
``` dart
Emarsys.setContact(<contactFieldId: int>, <contactFieldValue: String>);
```

### 1.4 clearContact
When the user signs out, the `clearContact` method should be used:
> __`Note`__
>
> You only need to call clearContact when you explicitly want to sign out the contact from Emarsys even if the user isn’t logged in into your application.
``` dart
Emarsys.clearContact();
```

## Push
### 2.1 pushSendingEnabled
> __`Note`__
>
> By default the Flutter plug-in will set `pushSendingEnabled` to `true`, to ensure that the application will be able to receive remote notifications.
>
> Currently the plug-in doesn't support Huawei Push Kit, only Firebase!



```dart
Emarsys.push.pushSendingEnabled(true);
```

To be able to show push notifications, the Android notification channels has to be set since API level 26 (Oreo).
To make integration easier with the SDK we've created a wrapper around the Notification Channels API.

```dart
Emarsys.push.registerAndroidNotificationChannels([
    NotificationChannel(
        id: "ems_sample_news",
        name: "News",
        description: "News and updates go into this channel",
        importance: NotificationChannel.IMPORTANCE_HIGH),
    NotificationChannel(
        id: "ems_sample_messages",
        name: "Messages",
        description: "Important messages go into this channel",
        importance: NotificationChannel.IMPORTANCE_HIGH),
  ]);
```

### 2.2 pushEventStream
Unlike the native Emarsys SDK, you can't register `eventHandlers`, but can react to an event by subscribing to `event streams`:

```dart
Emarsys.push.pushEventStream.listen((event) {
    print(event.name);
    print(event.payload);
});
```
### 2.3 silentPushEventStream
Unlike the native Emarsys SDK, you can't register `eventHandlers`, but can react to an event by subscribing to `event streams`:

```dart
Emarsys.push.silentPushEventStream.listen((event) {
    print(event.name);
    print(event.payload);
});
```

## 3. Config
Config can be used to access information about the values set in the Emarsys SDK.

### 3.1 applicationCode
Provides what is the actual `applicationCode` set in the SDK.
```dart
Emarsys.config.applicationCode();
```

### 3.2 contactFieldId
Provides what is the actual `contactFieldId` set in the SDK.
```dart
Emarsys.config.contactFieldId();
```
### 3.3 hardwareId
Provides what is the actual `hardwareId` set in the SDK.
```dart
Emarsys.config.hardwareId();
```
### 3.4 languageCode
Provides what is the actual `languageCode` set in the SDK.
```dart
Emarsys.config.languageCode();
```
### 3.5 notificationSettings
Provides what is the actual `notificationSettings` set in the SDK.

This method will return with a `NotificationSettings` object, which contains the current notification settings, based on which platform your application runs at the moment.
```dart
Emarsys.config.notificationSettings();
```
### 3.6 sdkVersion
> __`Note`__
> 
> This isn't the Flutter plug-in version.

Provides what is the actual native `sdkVersion` set in the SDK.
```dart
Emarsys.config.sdkVersion();
```

### 3.7 flutterPluginVersion
> __`Note`__
> 
> This isn't the native Emarsys SDK version.

Provides what is the actual `flutterPluginVersion`.
```dart
Emarsys.config.flutterPluginVersion();
```

### 4. Data flows in the plugin
Using this Flutter plug-in means that the automated tracking of the respective Android and iOS Emarsys SDK features will also be active. Details of this are documented for [Android](https://github.com/emartech/android-emarsys-sdk/wiki/Data-flows-in-the-SDK) and [iOS](https://github.com/emartech/ios-emarsys-sdk/wiki/Data-flows-in-the-SDK).
In addition when the `Emarsys.setup` method is called, the Flutter plug-in will submit an Emarsys custom event reporting that the setup was called from Flutter.

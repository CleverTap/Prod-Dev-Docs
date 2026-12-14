---
title: November 2026
deprecated: false
hidden: false
metadata:
  robots: index
---
We are excited to share the November SDK changelog for our product!

<Callout icon="📘" theme="info">
  ### Note

  Click each SDK header to view the corresponding GitHub repository for release details.
</Callout>

# November 24

## [Web 3.3.1](https://github.com/CleverTap/clevertap-web-sdk/blob/master/CHANGELOG.md#331-24th-november-2026)

### What's New

- Added server-side session support for Visual Editor (auth via signed handle; save/preview via LC APIs).
- Added debug mode for qualified campaigns.

# November 23

## [Native Display iOS 1.0.1](https://github.com/CleverTap/clevertap-native-ui-kit/releases/tag/1.0.1)

### What's new

- Added a CocoaPods sunset notice to the podspec and README.

<Callout icon="far fa-circle-info" theme="info">
  ### Note

  CocoaPods trunk becomes read-only on December 2, 2026. Add `source 'https://github.com/CleverTap/podspecs.git'` and `source 'https://cdn.cocoapods.org/'` to the top of your Podfile to keep receiving updates. Existing installs are unaffected.
</Callout>

## [CTNotificationContent 2.0.0](https://github.com/CleverTap/CTNotificationContent/blob/master/CHANGELOG.md#version-200-23-november-2026)

### What's new

- Added Xcode 27 and iOS 27 support. The SDK now builds with Xcode 27 and runs on iOS 27.
- Raised the minimum deployment target to iOS 15.0 (previously iOS 10.0). Xcode 27 does not build targets below this version.
- Added debug logs to the unified logging system under the `com.clevertap.sdk` subsystem, prefixed with `[CleverTap][CTNotificationContent]`. Logs are off by default. Call `CTContentLog.setDebugLevel(_:)` (`CTNotificationContentLogger` in Objective-C) in your Notification Content Extension to turn them on:
  - `-1`: Off (default).
  - `0`: A short trail plus errors. No payload values or notification text are written, and URLs show only the scheme and host.
  - `1`: Verbose.
- Added a CocoaPods sunset notice to the podspec and README.

<Callout icon="far fa-circle-info" theme="info">
  ### Note

  CocoaPods users may also need a `post_install` hook that raises every pod target to iOS 15, because dependencies such as `SDWebImage` declare lower minimums.
</Callout>

<Callout icon="far fa-circle-info" theme="info">
  ### Note

  Apps built against the iOS 26 or 27 SDK must adopt the UIScene lifecycle, or iOS terminates them at launch. Notification content extensions are unaffected. The sample apps now use the UIScene lifecycle.
</Callout>

<Callout icon="far fa-circle-info" theme="info">
  ### Note

  CocoaPods trunk becomes read-only on December 2, 2026, and CleverTap releases published after that date go to CleverTap's own specs repo. Add `source 'https://github.com/CleverTap/podspecs.git'` and `source 'https://cdn.cocoapods.org/'` to the top of your Podfile to keep receiving updates. Existing installs are unaffected.
</Callout>

### Bug Fixes

- Fixed the `pt_timer` template so its countdown stops when the notification closes. Previously, it kept running in the background until it reached zero.
- Fixed the `pt_zero_bezel` template so the title and message stay readable when there is no image or the image fails to load. Without an image, unset colors now fall back to dark text, and colors set in the payload are kept.
- Fixed the `pt_zero_bezel` dark fade behind the text, which was drawn as a thin band or not at all when a `pt_gif` loaded from the image cache. It now always covers the bottom of the image.
- Fixed invalid color values in the `pt_zero_bezel` template, such as `notacolor` or `#GGGGGG`, which turned the text black. Invalid values are now ignored and the template's own colors are used.

## [Segment Android 2.0.0](https://github.com/CleverTap/analytics-kotlin-clevertap/blob/main/CHANGELOG.md#version-200-23-november-2026)

### What's new

- Supports [analytics-kotlin v1.21.0](https://github.com/segmentio/analytics-kotlin) and [CleverTap Android SDK v8.6.0](https://github.com/CleverTap/clevertap-android-sdk/blob/master/docs/CTCORECHANGELOG.md#version-860-november-10-2026).

<Callout icon="far fa-triangle-exclamation" theme="warn">
  ### Note

  This is a breaking change. The minimum supported Android API level is raised from 21 to 23, as required by CleverTap Android SDK v8.1.0 and above.
</Callout>

# November 20

## [React Native 4.6.0](https://github.com/CleverTap/clevertap-react-native/blob/master/CHANGELOG.md#version-460-november-20-2026)

### What's new

#### Android

- Supports [CleverTap Android SDK v8.6.0](https://github.com/CleverTap/clevertap-android-sdk/blob/master/docs/CTCORECHANGELOG.md#version-860-november-10-2026).
- Changed Send Test previews (In-App, App Inbox, Display Unit) to show only when the preview push actually reached the SDK.
- Changed the SDK to drop a very large queue of waiting In-Apps instead of crashing the app with an `OutOfMemoryError`. If your app renders push notifications itself, its Android notification code must keep calling the native `CleverTapAPI` method `pushNotificationViewedEvent(extras)` after showing the notification. This is not part of the React Native JS API.

#### iOS

- Added experimental Swift Package Manager support for React Native 0.87 and later (`npx react-native spm`). CocoaPods continues to work as before. See [iOS with Swift Package Manager](https://github.com/CleverTap/clevertap-react-native/blob/master/docs/install.md#ios-with-swift-package-manager-experimental).
- Documented the CocoaPods `source` line to add to your `ios/Podfile` ahead of CocoaPods trunk becoming read-only on December 2, 2026. Existing installs are unaffected. See the [iOS install instructions](https://github.com/CleverTap/clevertap-react-native/blob/master/docs/install.md#cocoapods-source-required-to-keep-receiving-updates).

### Bug Fixes

#### Android

- Fixed a crash when showing a full-screen custom HTML In-App with a very large payload. A full-screen In-App is now shown again if the app was killed while it was on screen.
- Fixed a startup crash in minified release builds made with AGP 9.
- Fixed SSL pinning (`CLEVERTAP_SSL_PINNING`) silently falling back to normal HTTPS because the bundled certificate could not be loaded. If pinning cannot be set up on a device, the SDK still uses normal HTTPS and logs an error, unless the CleverTap debug level is off.
- Added WorkManager 2.9.1 to 2.10.2 compatibility.

<Callout icon="far fa-circle-info" theme="info">
  ### Note

  If you use pinning with a custom proxy or handshake domain, make sure its certificate chains to an Amazon Trust Services root.
</Callout>

#### iOS

- Fixed `setOptOut(userOptOut, true)` ignoring `allowSystemEvents`, and `discardInAppNotifications(dismissInAppIfVisible)` receiving a wrong value, on the New Architecture. Affected versions 3.8.0 to 4.5.0.

## [Geofence iOS 2.0.0](https://github.com/CleverTap/clevertap-geofence-ios/blob/master/CHANGELOG.md#version-200-november-20-2026)

### What's new

- Supports CleverTap iOS SDK v7.9.1.
- Added Xcode 27 and iOS 27 support. The SDK now builds with Xcode 27 and runs on iOS 27.
- Raised the minimum deployment target to iOS 15.0 (previously iOS 10.0). Xcode 27 does not build targets below this version.
- Removed Mac Catalyst support from the `CleverTapGeofence` framework target, so Carthage and manual framework builds are iOS-only. The CleverTap iOS SDK ships no Mac Catalyst slice, so Catalyst builds were never usable.
- Reduced the Swift Package Manager download size by removing the vendored CleverTap iOS SDK submodule and the committed framework binaries under `Vendors/`. An SPM checkout now fetches only the Geofence sources.

<Callout icon="far fa-circle-info" theme="info">
  ### Note

  CocoaPods users may also need a `post_install` hook that raises every pod target to iOS 15, because dependencies such as `SDWebImage` declare lower minimums. See the [iOS 27 Support doc](https://github.com/CleverTap/clevertap-geofence-ios/blob/master/Docs/iOS27Support.md) for migration steps.
</Callout>

<Callout icon="far fa-circle-info" theme="info">
  ### Note

  **Warning:** Manual integration now gets the CleverTap iOS SDK through Swift Package Manager instead of `Vendors/`. Apps integrating manually must embed `CleverTapSDK.framework` and `SDWebImage.framework` alongside `CleverTapGeofence.framework`. See the [Customization doc](https://github.com/CleverTap/clevertap-geofence-ios/blob/master/Docs/Customization.md#manual).
</Callout>

## [ZeroPii iOS 2.0.0](https://github.com/CleverTap/clevertap-ios-zeropii-sdk/blob/master/CHANGELOG.md#version-200-20-november-2026)

### What's new

- Added Xcode 27 and iOS 27 support. The SDK now builds with Xcode 27 and runs on iOS 27.
- Raised the minimum deployment target to iOS 15.0 (previously iOS 13.0). Xcode 27 does not build targets below this version.
- Added a CocoaPods sunset notice to the podspec and README.

<Callout icon="far fa-circle-info" theme="info">
  ### Note

  CocoaPods users may also need a `post_install` hook that raises every pod target to iOS 15, because other dependencies in your Podfile can declare lower minimums. The ZeroPii SDK has no third-party dependencies. See the [iOS 27 Support doc](https://github.com/CleverTap/clevertap-ios-zeropii-sdk/blob/master/docs/iOS27Support.md) for migration steps.
</Callout>

<Callout icon="far fa-circle-info" theme="info">
  ### Note

  Apps built with the iOS 26 or 27 SDK must adopt the UIScene lifecycle. No ZeroPii feature is affected, because the SDK presents no UI and hooks no app lifecycle callbacks. The sample apps (`ZeroPIISample`, `ZeroPIIObjCSample`) already use it.
</Callout>

<Callout icon="far fa-circle-info" theme="info">
  ### Note

  CocoaPods trunk becomes read-only on December 2, 2026. Add `source 'https://github.com/CleverTap/podspecs.git'` and `source 'https://cdn.cocoapods.org/'` to the top of your Podfile to keep receiving updates. Existing installs are unaffected.
</Callout>

## [Segment iOS 2.0.0](https://github.com/CleverTap/clevertap-segment-ios/blob/master/CHANGELOG.md#version-200-20th-november-2026)

### What's new

- Supports analytics-ios 4.x and [CleverTap iOS SDK v7.9.1](https://github.com/CleverTap/clevertap-ios-sdk/releases/tag/7.9.1).
- Added Xcode 27 and iOS 27 support. The integration now builds with Xcode 27 and runs on iOS 27.
- Raised the minimum deployment target to iOS 15.0 (previously iOS 10.0). Xcode 27 does not build targets below this version.
- Updated the example apps to use the UIScene lifecycle.
- Added a CocoaPods sunset notice to the podspec and README.

<Callout icon="far fa-circle-info" theme="info">
  ### Note

  CocoaPods users also need a `post_install` hook in their Podfile. It raises every pod target to iOS 15, because some dependencies still declare lower minimums. It also removes the `#import <netinet6/in6.h>` line from analytics-ios's `SEGReachability.m`, which Xcode 27 rejects. See the example Podfiles for the hook.
</Callout>

<Callout icon="far fa-circle-info" theme="info">
  ### Note

  CocoaPods trunk becomes read-only on December 2, 2026. Add `source 'https://github.com/CleverTap/podspecs.git'` and `source 'https://cdn.cocoapods.org/'` to the top of your Podfile to keep receiving updates. Existing installs are unaffected.
</Callout>

## [Segment Swift 2.0.0](https://github.com/CleverTap/clevertap-segment-swift/blob/main/CHANGELOG.md#version-200-20-november-2026)

### What's new

- Added support for iOS 27, tvOS 27, and Xcode 27.
- Raised the minimum deployment versions to iOS 15.0 and tvOS 15.0.
- Supports [analytics-swift v1.10.4](https://github.com/segmentio/analytics-swift) and [CleverTap iOS SDK v7.9.1](https://github.com/CleverTap/clevertap-ios-sdk/blob/master/CHANGELOG.md#version-791-october-30-2026).

# November 19

## [CTNotificationService 1.0.0](https://github.com/CleverTap/CTNotificationService/blob/master/CHANGELOG.md#version-100-19-november-2026)

### What's new

- Added Xcode 27 and iOS 27 support. The SDK now builds with Xcode 27 and runs on iOS 27.
- Raised the minimum deployment target to iOS 15.0.
- Updated the example apps to use the UIScene lifecycle.
- Added a CocoaPods sunset notice to the podspec and README.

<Callout icon="far fa-circle-info" theme="info">
  ### Note

  CocoaPods trunk becomes read-only on December 2, 2026. Add `source 'https://github.com/CleverTap/podspecs.git'` and `source 'https://cdn.cocoapods.org/'` to the top of your Podfile to keep receiving updates.
</Callout>

## [Web 3.3.0](https://github.com/CleverTap/clevertap-web-sdk/blob/master/CHANGELOG.md#330-19th-november-2026)

### What's New

- Account-scoped storage keys and cookies are now named `KEY:{accountId}` (e.g. `WZRK_G:{accountId}`) instead of `{accountId}:KEY`, so allow-lists matching `WZRK_*` keep working. Existing data in either older format is migrated automatically.

<Callout icon="far fa-circle-info" theme="info">
  ### Note

  Version 3.2.0 introduced the `{accountId}:KEY` naming, for example `{accountId}:WZRK_G`. Firewall (WAF) or CDN rules that match cookie names against `WZRK_*` do not match that format and can block requests, for example with a 403 Forbidden response. Version 3.3.0 restores names that start with `WZRK_`, so those rules match again. If you are on version 3.2.x and cannot upgrade yet, allow both `WZRK_*` and `*:WZRK_*`.
</Callout>

## [Flutter 4.4.0](https://github.com/CleverTap/clevertap-flutter/blob/master/CHANGELOG.md#version-440-19-november-2026)

### What's new

#### Android

- Supports [CleverTap Android SDK v8.6.0](https://github.com/CleverTap/clevertap-android-sdk/blob/master/docs/CTCORECHANGELOG.md#version-860-november-10-2026).
- Changed Send Test previews (In-App, App Inbox, Display Unit) to show only when the preview push actually reached the SDK.
- Changed the SDK to drop a very large In-App queue that is too large to save or read, instead of crashing with an `OutOfMemoryError`.

<Callout icon="far fa-circle-info" theme="info">
  ### Note

  If your app renders push notifications itself, keep calling `pushNotificationViewedEvent(extras)` after showing the notification.
</Callout>

### Bug Fixes

#### Android

- Fixed a `TransactionTooLargeException` crash when a full-screen custom HTML In-App with a very large payload is shown.
- Fixed a full-screen In-App not being shown again after the app is killed and reopened. It now re-shows if its time to live has not passed, without counting a second `Notification Viewed`.
- Fixed an app start crash (`NoSuchMethodException: androidx.work.impl.WorkDatabase_Impl.<init>`) in minified release builds made with AGP 9.
- Fixed SSL pinning (`CLEVERTAP_SSL_PINNING`) silently falling back to normal HTTPS. If pinning cannot be set up on a device, the SDK logs an error and uses normal HTTPS.
- Added compatibility with WorkManager 2.9.1 through 2.10.2.

<Callout icon="far fa-circle-info" theme="info">
  ### Note

  If you use pinning with a custom proxy or handshake domain, make sure its certificate chains to an Amazon Trust Services root, or SDK requests will fail.
</Callout>

## [Cordova 5.3.0](https://github.com/CleverTap/clevertap-cordova/blob/master/CHANGELOG.md#version-530-november-19-2026)

### What's new

#### Android

- Supports [CleverTap Android SDK v8.6.0](https://github.com/CleverTap/clevertap-android-sdk/blob/master/docs/CTCORECHANGELOG.md#version-860-november-10-2026).
- Changed Send Test previews (In-App, App Inbox, Display Unit) to show only when the preview push actually reached the SDK.
- Changed the SDK to drop the queue of waiting In-Apps when it grows too large, instead of crashing with an `OutOfMemoryError`.

<Callout icon="far fa-circle-info" theme="info">
  ### Note

  Apps that render push notifications themselves must keep calling `pushNotificationViewedEvent(extras)` after showing the notification.
</Callout>

### Bug Fixes

#### Android

- Fixed an app crash (`TransactionTooLargeException`) when a full-screen custom HTML In-App with a very large payload is shown.
- Fixed a full-screen In-App not being shown again after Android kills the app while it is on screen.
- Fixed an app start crash (`NoSuchMethodException: androidx.work.impl.WorkDatabase_Impl.<init>`) in minified release builds made with AGP 9.
- Fixed SSL pinning (`CLEVERTAP_SSL_PINNING`) silently falling back to normal HTTPS.
- Added compatibility with WorkManager 2.9.1 through 2.10.2.

<Callout icon="far fa-circle-info" theme="info">
  ### Note

  If you use a custom proxy or handshake domain, its certificate must chain to an Amazon Trust Services root.
</Callout>

#### iOS

- Fixed `suspendInAppNotifications()`, `resumeInAppNotifications()` and `reset()` having no effect. The calls never reached the CleverTap iOS SDK on Cordova or Capacitor apps, so In-Apps were not suspended, a `discardInAppNotifications()` call could not be lifted until the app was restarted, and product config was not reset.

# November 10

## [Web 3.2.0](https://github.com/CleverTap/clevertap-web-sdk/releases/tag/v3.2.0)

### What's New

- Added `CleverTap.removeStaleInstances()` to clear SDK storage of inactive accounts.
- Migrated existing accounts' un-prefixed storage keys to account-scoped keys.
- Fixed multi-instance bugs: campaign data, profile, ARP, and discarded events are now read from and saved to each instance's own storage.
- Resolved circular dependencies between SDK modules.

<Callout icon="far fa-triangle-exclamation" theme="warn">
  ### Warning

  This version introduced the `{accountId}:KEY` naming, for example `{accountId}:WZRK_G`. Firewall (WAF) or CDN rules that match cookie names against `WZRK_*` do not match that format and can block requests. Upgrade to version 3.3.0 to allow both `WZRK_*` and `*:WZRK_*`.
</Callout>

## [Roku SDK 1.0.0](https://github.com/CleverTap/clevertap-roku-sdk/blob/main/CHANGELOG.md#version-100-november-3-2026)

### What's New

- This is the first release of the CleverTap Roku SDK, providing basic integration for analytics based features and event tracking.

## [Android 8.6.0](https://github.com/CleverTap/clevertap-android-sdk/blob/master/docs/CTCORECHANGELOG.md#version-860-november-10-2026)

### What's new

- Changed Send Test previews (In-App, App Inbox, Display Unit) to show only when the preview push actually reached the SDK. Previews from any other launch Intent are ignored.
- Changed the SDK to drop a very large queue of waiting In-Apps that is too large to save or read, instead of crashing with an `OutOfMemoryError`. The drop is reported to CleverTap on the next event.

<Callout icon="far fa-circle-info" theme="info">
  ### Note

  Apps that render push notifications themselves must keep calling `pushNotificationViewedEvent(extras)` after showing the notification.
</Callout>

### Bug Fixes

- Fixed an app crash (`TransactionTooLargeException`) when a full-screen custom HTML In-App with a very large HTML payload is shown. The In-App screen now receives only the In-App ID and reads the In-App from memory. Regular In-Apps were not affected.
- Fixed a full-screen In-App not being shown again when Android kills the app while it is on screen. It is now shown again when the user returns, as long as its time to live has not passed, and it is not counted again (no second `Notification Viewed`).
- Fixed an app start crash (`NoSuchMethodException: androidx.work.impl.WorkDatabase_Impl.<init>`) in minified release builds made with AGP 9. The SDK now ships the Room constructor keep rule. AGP 8 apps are not affected.
- Fixed SSL pinning (`CLEVERTAP_SSL_PINNING`) silently falling back to normal HTTPS because the bundled certificate could not be loaded. Pinning is now applied when enabled and trusts the five Amazon Trust Services root certificates. If pinning cannot be set up on a device, the SDK logs an error and uses normal HTTPS.
- Added compatibility with WorkManager 2.9.1 through 2.10.2.

<Callout icon="far fa-circle-info" theme="info">
  ### Note

  If you use pinning with a custom proxy or handshake domain, make sure that domain's certificate chains to an Amazon Trust Services root, or SDK requests will fail.
</Callout>

#

# November 4

## [Native Display Flutter 1.0.0](https://github.com/CleverTap/clevertap-native-ui-kit/blob/main/CHANGELOG.md#flutter-100---2026-11-04)

### What's new

- Initial release of the Native Display Flutter plugin (`clevertap_native_display`). It renders CleverTap Native Display campaigns as native Flutter widgets from JSON, with no WebViews. It is pure Dart, adds no native module of its own, and works standalone (manual JSON) or wired to the CleverTap Core SDK.
- Added a public API: `NativeDisplayBridge`, `NativeDisplayView`, `NativeDisplaySlotManager`, `NativeDisplaySlot`, `NativeDisplayConfigParser`, `NativeDisplayAttribution` and `NDLogger` / `NDLogLevel`.
- Added containers (`VERTICAL`, `HORIZONTAL`, `BOX`, `GALLERY`) and elements (`TEXT`, `IMAGE`, `BUTTON`, `SPACER`, `DIVIDER`). `VIDEO` and `HTML` elements are available through optional add-ons.
- Added a full layout system with `percent`, `dp`, `sp`, `px`, `wrap_content` and `match_parent` dimensions, `aspectRatio`, offsets and arrangements, plus themes, style classes and `{{variables}}` templating.
- Added rendering parity with the native Android and iOS SDKs for percent sizing, line-height defaults, border stroke and text font-box metrics.
- Isolated Native Display text from the host app's Material theme (letter spacing, font family, soft-wrap, max lines, color), matching the self-contained native SDKs.
- Added a client font API (`NativeDisplayFont`, and `fontFamily` / `fontResolver` on `NativeDisplayView`) to set a default font or resolver for all Native Display text. It works with `google_fonts` and package or asset fonts.
- Added self-reported Notification Viewed and Notification Clicked events, plus element-level click attribution.
- Added `open_url` actions that open through `url_launcher`, with an `onOpenUrl` hook for host apps to opt out.
- Added slot-based placement (`NativeDisplaySlotManager` / `NativeDisplaySlot`) for server-driven feed and slot layouts.
- Added optional add-on packages: `clevertap_native_display_video` (video element), `clevertap_native_display_webview` (HTML element) and `clevertap_plugin_with_native_display` (one-call `bindCleverTap()` wiring to `clevertap_plugin`).

<Callout icon="far fa-circle-info" theme="info">
  ### Note

  Requires Flutter 3.x and Dart 3.x. See [INTEGRATION_FLUTTER.md](https://github.com/CleverTap/clevertap-native-ui-kit/blob/main/docs/INTEGRATION_FLUTTER.md) for setup.
</Callout>

# November 3

## [Native Display React Native 1.0.0](https://github.com/CleverTap/clevertap-native-ui-kit/blob/main/CHANGELOG.md#react-native-100---2026-11-03)

### What's new

- Initial release of the Native Display React Native SDK (`@clevertap/native-display-sdk`). It renders CleverTap Native Display campaigns as native React Native components from JSON, with no WebViews. It works with bare React Native and Expo (through `expo prebuild` or EAS Build, not Expo Go). It is pure TypeScript and adds no native module of its own.
- Added a public API: `NativeDisplayBridge`, `NativeDisplayView`, `NativeDisplaySlotManager`, `NativeDisplaySlot`, `wireCleverTap` and `NDLogLevel`.
- Added optional UI features through `registerComponents`: linear gradient, SVG, Reanimated, WebView, video, masked view, blur, and fast image (or `expo-image` under Expo). A feature whose library is not registered degrades gracefully.
- Added console log levels through `NDLogger` / `NDLogLevel`.
- Added self-reported Notification Viewed and Notification Clicked events, so host apps do not double-report.
- Added element-level click attribution (`action_type`, `action_url`, `wzrk_*`).

<Callout icon="far fa-circle-info" theme="info">
  ### Note

  Requires React Native 0.73+, React 18+ and `clevertap-react-native` 4.5+. See the [React Native README](https://github.com/CleverTap/clevertap-native-ui-kit/blob/main/react-native/README.md) for setup.
</Callout>

# November 02

## [Web 3.1.2](https://github.com/CleverTap/clevertap-web-sdk/blob/HEAD/CHANGELOG.md#312-2nd-november-2026)

### Bug Fixes

- Fixed the global _per day_ Web Popup limit not being enforced.

## [React Native 4.5.0](https://github.com/CleverTap/clevertap-react-native/releases/tag/4.5.0)

### What's new

#### Android

- Supports [CleverTap Android SDK v8.5.0](https://github.com/CleverTap/clevertap-android-sdk/blob/master/docs/CTCORECHANGELOG.md#version-850-october-15-2026).
- Added support for Live Updates, a single ongoing notification that is refreshed in place over the course of a campaign. These arrive as standard push notifications and are rendered by the native SDK, so there is no JavaScript API to call. Setup and any custom rendering are done on the Android side of your app.
- Changed the App-Launch In-App to wait up to 3 seconds for personalized content before showing.
- Fixed App Inbox video not playing when switching tabs.
- Fixed App-Launch In-Apps with recommendations showing twice.
- Fixed In-App and Native Display day and week frequency caps resetting one period late.

#### iOS

- Supports [CleverTap iOS SDK v7.9.0](https://github.com/CleverTap/clevertap-ios-sdk/blob/master/CHANGELOG.md#version-790-october-15-2026).
- Added support for In-App campaigns personalized with recommendations, so only one In-App is shown on app launch. Native Display units from a recommendations response are now merged by unit ID instead of replacing the existing set.
- Fixed event name and property validation warnings being replayed on later calls.

#### Android and iOS

- Added Native Display frequency caps.
- Added Native Display split-click and view attribution. Per-element and per-slide (carousel) clicks and views are now attributed.
- Added `pushDisplayUnitElementViewedEventForID(unitID, additionalProperties)` to record a view of a single slide or element of a Native Display unit.
- Added `fetchNativeDisplayMeta()` to request fresh Native Display frequency-cap rules mid-session.

<Callout icon="far fa-circle-info" theme="info">
  ### Note

  `pushDisplayUnitViewedEventForID` now counts toward Native Display frequency caps. Call it once per real impression.
</Callout>

### Bug Fixes

#### iOS

- Fixed a crash on the New Architecture when reporting a Display Unit element click through `pushDisplayUnitElementClickedEventForID`. The native method's selector label `withAdditionalProperties:` did not match the TurboModule spec parameter name `additionalProperties`, which raised an `unrecognized selector` exception.
- Fixed a crash on the New Architecture when registering a push token through `pushRegistrationToken`. The native method's selector label `withPushType:` did not match the TurboModule spec parameter name `pushType`.

## [Cordova 5.2.0](https://github.com/CleverTap/clevertap-cordova/blob/master/CHANGELOG.md#version-520-november-2-2026)

### What's new

#### Android

- Supports [CleverTap Android SDK v8.5.0](https://github.com/CleverTap/clevertap-android-sdk/blob/master/docs/CTCORECHANGELOG.md#version-850-october-15-2026).
- Added frequency-cap support for Native Display (Display Units), covering session, daily, per-day / per-week and lifetime caps, tracked separately from In-App frequency caps.
- Added per-element and per-slide (carousel) click and view attribution for Native Display units.
- Changed the App-Launch In-App to wait up to 3 seconds for personalized (recommendations) content before it is shown.

#### iOS

- Supports [CleverTap iOS SDK v7.9.0](https://github.com/CleverTap/clevertap-ios-sdk/blob/master/CHANGELOG.md#version-790-october-15-2026).
- Added Swift Package Manager (SPM) support for `cordova-ios 8.0.0` and above. Cordova picks the dependency manager automatically. Apps on cordova-ios 8+ resolve the CleverTap iOS SDK through the plugin's `Package.swift` (minimum iOS 13), while apps below cordova-ios 8 keep using CocoaPods. No manual dependency configuration is needed. See [Integrate-iOS.md](https://github.com/CleverTap/clevertap-cordova/blob/master/docs/Integrate-iOS.md#ios-dependency-management) for upgrade steps and troubleshooting.
- Added frequency-cap support for Native Display (Display Units). Campaign caps are evaluated on the device, and capped units are dropped before they reach your app.
- Added per-element and per-slide (carousel) click and view attribution for Native Display units.
- Added support for In-App campaigns personalized with recommendations, so only one In-App is shown on app launch. Native Display units from a recommendations response are now merged into the ones already delivered (matched by unit ID) instead of replacing them.

#### Android and iOS

- Added `pushDisplayUnitElementViewedEventForID(unitId, additionalProperties)` to record a view on a specific element or carousel slide within a Display Unit.
- Added `fetchNativeDisplayMeta()` to request fresh Native Display frequency-cap rules mid-session.

<Callout icon="far fa-circle-info" theme="info">
  ### Note

  `pushDisplayUnitViewedEventForID()` now counts toward Native Display frequency caps. Call it once per real impression rather than on every render or scroll.
</Callout>

<Callout icon="far fa-circle-info" theme="info">
  ### Note

  For `pushDisplayUnitElementViewedEventForID`, the element key must be named exactly `wzrk_element_id`. Any other key is recorded as a regular custom property and the event is not attributed to the element.
</Callout>

### Bug Fixes

#### Android

- Fixed App-Launch In-Apps personalized with recommendations sometimes showing twice, and Native Display units being lost after a recommendations fetch.
- Fixed App Inbox video not playing when switching to a tab that contains a video message.
- Fixed "N times in D days/weeks" In-App and Native Display caps resetting one period later than on iOS.

#### iOS

- Fixed event name and property validation warnings building up and being replayed on later calls. Warnings are now collected per call, and the actual validation message is logged.
## 2.1.1

* Published to the AppsOnAir CocoaPods specs repo (CocoaPods Trunk is read-only since 2 December 2026); add `source 'https://github.com/apps-on-air/cocoapods-specs.git'` and `source 'https://cdn.cocoapods.org/'` to your Podfile. No code changes.

## 2.1.0

* Added iOS 27 support (UIScene lifecycle is required for apps built with the iOS 27 SDK).
    * The scene delegate is now detected from the Info.plist scene manifest and from `application(_:configurationForConnecting:options:)`, so custom class names and module names with hyphens work.
    * Scene delegate methods are hooked per class, and are added when the app does not implement them, so links are no longer missed.
    * For scene delegates detected this way, the app's own `scene(_:openURLContexts:)` and `scene(_:continue:)` are still called after the SDK handles a link, so other URL handling (e.g. sign-in callbacks) keeps working. Apps already supported in 2.0.2 behave exactly as before.
    * The same link received twice within 2 seconds (e.g. from the SDK and from a manual `handleAppLink` call) is processed only once.
* Example app migrated to the UIScene lifecycle.
* Updated `AppsOnAir-Core` dependency to `>= 1.3.0` (iOS 27 / Xcode 27 support, ReachabilitySwift replaced by `NWPathMonitor`).
* **Breaking:** Minimum iOS version is now 15.0, as required by `AppsOnAir-Core` 1.3.0 and Xcode 27.

## 2.0.2

* Updated `AppsOnAir-Core` dependency requirement to `>= 1.1.1`.

## 2.0.1

* Introduced `getAppLinkInfo()` method.
    * Fetches link details on demand using the `shortId` and `urlPrefix`. Only returns data for links belonging to your configured `AppsonairAppId`.
    * When the link was created with AppsFlyer params, the response includes an `appsFlyer` object inside `data`.

## 2.0.0

* `getReferralInfo()` is now deprecated, use `getAttributionInfo()` instead.

* Introduced `getAttributionInfo()` method.
    * Returns the same data as `getReferralInfo()` with additional `isFirstLaunch`, `firstInstallTime`, `isConsumed` and `attributionStatus` fields included in the response.

* Introduced `onAttributionListener()` listener.
    * When an attribution is detected, and again every time the app returns to the foreground so the payload stays current.

* Added `appsFlyer` and `attributionTtl` params to `AppLinkParams` for AppsFlyer attribution support in `createAppLink` method.

**Deprecated:**

* `onReferralLinkDetected()` — use `onAttributionListener()`.
* `getReferralInfo()` and `getReferralDetails()` — use `getAttributionInfo()`.

## 1.4.1

* Minor fixes and improvements

## 1.4.0

* Added support for Swift Package Manager (SPM).

## 1.3.2

* Referral tracking enhancement.

## 1.3.1

* Upgrade dependency

## 1.3.0

* Upgrade dependency

## 1.2.0

* `getReferralDetails()` method is now deprecated use `getReferralInfo()` instead.
* Introduced `onReferralLinkDetected()` in `initialize` method.
    * This callback is optional.
    * It is triggered only when the app is installed and launched for the first time with a referral details.
    
## 1.1.2

* Add Objective-C++ support
* Minor fixes and improvements

## 1.1.1

* Upgrade dependency
* Minor fixes and improvements

## 1.1.0

**Breaking Changes:**

* Changed parameter `iOSFallbackUrl` to `iosFallbackUrl` in the `createAppLink` method.
* Bugs fixes and improvements

## 1.0.0

* Initial stable release.

## 0.0.6 (Beta)

* Updated AppLink link creation data validation

## 0.0.5 (Beta)

* Minor fixes and improvements

## 0.0.4 (Beta)

* Minor fixes and improvements

## 0.0.3 (Beta)

* Add URL validation and error handling for short link generation

## 0.0.2 (Beta)

* Added referral link support

## 0.0.1 (Beta)

* Initial Release
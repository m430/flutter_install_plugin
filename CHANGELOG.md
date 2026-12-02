## 2.2.0

* Updates the minimum supported SDK version to Flutter 3.44 / Dart 3.12.
* Migrates Android build to built-in Kotlin (`kotlin { compilerOptions }`, no longer applies `kotlin-android`).
* Modernizes Android Gradle config for AGP 9 (compileSdk 36, remove plugin-owned KGP classpath).
* Replaces unused `legacy-support-v4` with `androidx.core:core-ktx` (FileProvider).

## 2.1.0

* Support low version Android installation (tested 5, 6, 7, 8, 9, 10, 11, 12, 13, the version lower than 5 has not been tested, if there is any problem, please report to me)
* Added installation support after downloading apk from the network
* Optimize Android installation code
* Optimize Apple's jump code

## 2.0.1

* fix issue 15,17

## 2.0.0

* Breaking change. Migrate from the deprecated original Android Support Library to AndroidX.This shouldn't result in any functional changes, but it requires any Android apps using this plugin to also migrate if they're using the original support library.

## 1.2.0

* Upgrade kotlin(1.2.71) and gradle build plugin version(3.2.1).

## 1.1.0

* Remove `getPlatformVersion` function.

## 1.0.0

* Add CHANGELOG and README.
* Remove unused code.
* Update plugin homepage url.

## 0.0.2

* Fix the bug that Pixel Device install apk fail.
* Optimize the user experience when app asking for `Settings.ACTION_MANAGE_UNKNOWN_APP_SOURCES` permission for Android device above ANDROID.O.

## 0.0.1

* Add `installApk` function for android to install apk, supporting ANDROID.O.
* Add `gotoAppStore` function for iOS to launch a url to App Store.
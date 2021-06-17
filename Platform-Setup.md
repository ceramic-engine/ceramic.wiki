Basic setup allows to build apps with _web_ target and run these through _electron_.

In order to build native apps (C++ target) and for additional platforms, specific setup is required.

## Mac

_Building for mac can only be done from mac_

* Install [Xcode from the Mac App Store](https://apps.apple.com/fr/app/xcode/id497799835?mt=12)

You should then be able to build a native mac app when you select _Build/Run Mac_ from _Visual Studio Code's task chooser_.

_Being able to generate an Xcode project for mac is in the works, allowing to perform proper debug/profiling with Instruments etc..._

## Windows

_Building for windows can only be done from windows_

* Install [Visual Studio Community](https://www.visualstudio.com/en-us/products/visual-studio-community-vs.aspx) with Visual C++ build tools (2019 version should be fine).

You should then be able to build a native windows app when you select _Build/Run Windows_ from _Visual Studio Code_.

## iOS

_Building for ios can only be done from mac_

* Install [Xcode from the Mac App Store](https://apps.apple.com/fr/app/xcode/id497799835?mt=12)
* Install [Cocoapods](https://cocoapods.org/)

You should then be able to generate and open a native Xcode ios project when you select _Build/Run iOS_ from _Visual Studio Code_.

## Android

_Building for android can be done from mac, linux and windows_

* Install [Android Studio](https://developer.android.com/studio)
* Install [Android NDK r15c](https://developer.android.com/ndk/downloads/older_releases.html) or [latest NDK LTS](https://developer.android.com/ndk/downloads#lts-downloads)

You might need to add some environment variables to let HXCPP find where Android SDK/NDK is located (these steps will be documented at some point).

Also note that if you are using Android NDK r15c, you need to add `ceramic_android_use_gcc` define to `ceramic.yml`. You may also need to disable Gatekeeper on macOS Catalina or above to make it work:

```bash
sudo spctl --master-disable
```

You should then be able to generate and open a native Android Studio project when you select _Build/Run Android_ from _Visual Studio Code_.

## Linux

Install required dependencies:

```bash
sudo apt-get install libasound2-dev libx11-dev libxext-dev libxi-dev libxrandr-dev libxinerama-dev
```

You should then be able to build a native linux app when you select _Build/Run Linux_ from _Visual Studio Code_.

## Unity

_Building for unity can be done from mac and windows. Linux is planned but not implemented yet._

* [Download Unity Hub](https://unity3d.com/get-unity/download) and install Unity 2020.LTS

You should then be able to export a Unity project when you select _Build/Run Unity_ from _Visual Studio Code_.

If you installed Unity on a non-standard path, you can specify the path to your Unity installation inside your project's `ceramic.yml`:

```yaml
app:

    unity:
        path: 'C:/Path/To/Your/Unity/Editor/'
```
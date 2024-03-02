# Information
### 1. This document is a guide on how to build ReVanced Extended using the RVX Manager.
### 2. To use the RVX Manager, the following conditions must be met:
* Your device must use the arm64-v8a architecture.
* Your device must be running Android 8.0+
# Common
### 0. If you are preparing to install in ROOT environment, follow the method below
* remove all YouTube related modules
* remove directories: `/data/adb/service.d`, `/data/adb/post-fs-data.d`, `/data/adb/revanced`
* reboot device


### 1. Check the [README.md](https://github.com/YT-Advanced/ReX-patches/#-json-format) of revanced-patches for supported YouTube versions
![image](https://github.com/YT-Advanced/revanced-documentation/assets/70064328/74eecaea-5d4a-4004-89d5-8bfa482c370a)

※ For YouTube Music, all versions are supported​

### 2. Download the supported version of YouTube / YouTube Music from APKMirror.
![image](https://github.com/YT-Advanced/revanced-documentation/assets/70064328/19a61b82-d9f8-4765-90b3-2af56ddd5647)

※ You must download the nodpi version.
### 3. Download [RVX Manager](https://github.com/inotia00/revanced-manager/releases/latest) from the github and install it on your device
### 4. Launch Revanced Manager and Open [Settings] > [Sources]
Setting | value
-- | --
Patches organization | YT-Advanced
Patches source | ReX-patches
Integrations organization | YT-Advanced
Integrations source | ReX-integrations

![image](https://github.com/YT-Advanced/revanced-documentation/assets/70064328/ac118c70-1393-4606-b5c3-c646728124a2)

### 5. Restart the application (Important)

### 6. Open [Patcher] then click Select an application.
![image](https://github.com/YT-Advanced/revanced-documentation/assets/70064328/76caec3d-37cf-463a-b700-b8a9e33c807e)

### 7. Click the Storage button and select the YouTube APK that you downloaded from APKMirror
![image](https://github.com/YT-Advanced/revanced-documentation/assets/70064328/9cd86bb2-5a2a-49a0-bf10-2607455649c7)

### 8. Click Selected patches and include or exclude the patches you want
![image](https://github.com/YT-Advanced/revanced-documentation/assets/70064328/5f7af01a-5056-485f-b629-47a4651348a7)

* If you don't know what to decide, just click the Default button

* When selected, click the Done button

※ Read [this document](https://github.com/YT-Advanced/revanced-documentation/wiki/Options-Information-about-the-patch) for a list of patches you can include or exclude.

※ Read [this document](https://github.com/ReVanced-Extended-Community/Patches-Documentation) to see a screenshot of each patch

## NON-ROOT environment
When patching, please include the following patches

* `MicroG Support`

## ROOT environment
When patching, please exclude the following patches

* `MicroG Support`

I recommend installing the [Detach Magisk module](https://forum.xda-developers.com/t/module-detach3-detach-market-links.3447494/) after patching.

※ [Detach Magisk module](https://forum.xda-developers.com/t/module-detach3-detach-market-links.3447494/) prevents automatic updates by Google Playstore. (Prevent crashes from occurring in the ROOT environment)
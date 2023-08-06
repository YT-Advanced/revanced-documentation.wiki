# Downloading the packages
* #### [ReVanced CLI](https://github.com/inotia00/revanced-cli/releases/latest)
* #### [ReVanced Patches](https://github.com/YT-Advanced/ReX-patches/releases/latest)
* #### [ReVanced Integrations](https://github.com/YT-Advanced/ReX-integrations/releases/latest)
# Using ReVanced CLI (PC)
### For Root users
1. Make sure your phone is connected
```
adb shell exit
```
2. Check if you have root access
```
adb shell su -c exit
```
3. Copy the ADB device name
```
adb devices
```
4. Install youtube (or youtube music) on your device first.
```
adb install -r youtube.apk
```
```
adb install -r youtube-music.apk
```
5. Run the CLI
```
# Root
# For YouTube, use the option '--rip-lib' to remove the architecture (e.g. --rip-lib=x86 --rip-lib=x86_64 ...)
# In the case of YouTube you want to exlude the patch 'microg-support' with the option '-e'.
# The option '-e' allows you to exclude patches (e.g. -e microg-support -e theme ...).
# The option '-i' allows you to include patches (e.g. -i materialyou ...)

java -jar revanced-cli-all.jar \
 -a youtube.apk \
 -c \
 -d device-name \
 -o revanced.apk \
 -m app-release-unsigned.apk \
 -b revanced-patches.jar \
 -e microg-support \
 --mount
```
### For Non-Root users
1. Make sure your phone is connected
```
adb shell exit
```
2. Run the CLI
```
# Non-Root
# For YouTube, use the option '--rip-lib' to remove the architecture (e.g. --rip-lib=x86 --rip-lib=x86_64 ...)

java -jar revanced-cli-all.jar \
 -a youtube.apk \
 -c \
 -o revanced.apk \
 -m app-release-unsigned.apk \
 -b revanced-patches.jar
```

If you need the list of patches available, pass in `-l`.
# ThorOS Mods

Three experimental fixes for the AYN Thor running Thor OS / LineageOS 26.

| Fix | What it does | Download |
| --- | --- | --- |
| Thor Keyboard | Keyboard on the bottom display, with light/dark themes, emoji and cursor control | [APK](./ThorKeyboard-Android17.apk?raw=1) |
| Bottom Navigation | Hides the bottom navigation bar and adds swipe navigation | [Magisk ZIP](./ThorMagiskNav-AllApps-v0.7.zip?raw=1) |
| AYN Button | Wakes Thor with AYN when asleep and opens Thor Center when awake | [Magisk ZIP](./ThorAynPolicy-Magisk-LSPosed-v2.1.zip?raw=1) |

## Before you start

The navigation and AYN modules require **Magisk, Zygisk and LSPosed**. The keyboard needs the Android overlay permission. These modifications are experimental and target Thor OS. Keep a way to access Magisk recovery if a module causes boot problems.

## Install the keyboard

1. Download and install the keyboard APK.
2. Open **Thor Keyboard** and enable it in Android's keyboard settings.
3. Allow **Display over other apps** when prompted.
4. Select Thor Keyboard as your input method. Focus a text field to try it.

## Install bottom navigation

1. Download the navigation ZIP. In Magisk, choose **Modules → Install from storage** and select it.
2. Reboot.
3. In LSPosed, enable **Thor Magisk Nav** and select **System UI** and **Launcher3** as its scope.
4. Reboot again. Swipe from the bottom for Home or Recents, and from either edge for Back. Full-swipe All Apps can be inconsistent.

## Install the AYN button fix

1. Download the AYN Policy ZIP and install it in Magisk.
2. Reboot.
3. In LSPosed, enable **Thor AYN Policy** and select **System Framework** as its scope.
4. Reboot again. Press AYN while asleep to wake Thor. Press it while awake to open Thor Center on the bottom screen.

Disable older versions of the same fixes before testing. The AYN module hooks Android's system server. If it causes problems, disable the module in Magisk and reboot. Disable the LSPosed module as well if needed.

## Source and builds

[Download the source archive](ThorOS-Mods-source.zip). It contains the keyboard, navigation and AYN policy projects.

Use JDK 17 and Android SDK 36. Each project has its own Gradle wrapper.

```sh
cd keyboard
./gradlew :app:assembleDebug
```

For the modules, build `:app:assembleDebug` inside `navigation` or `ayn-policy`. Place the resulting APK in the corresponding `magisk/system/app/` subfolder under the name used in the download ZIP, then zip the contents of `magisk/`.

Local debug builds use your own debug signing key. Keep the original signing key if you need to update an existing installation with the same signature.

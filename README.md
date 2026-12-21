# Hacker's Keyboard (modernized fork)

A modernized fork of Klaus Weidner's classic 5-row **Hacker's Keyboard** for
Android. This fork upgrades the 2011-era project to a current toolchain and
adds new features, while keeping support for old devices (Android 4.0+).

## What's new in this fork (v1.42.0)

- **Modern toolchain**: Android Gradle Plugin 8.7.3, Gradle 8.9, JDK 17,
  `compileSdk`/`targetSdk` 35 (Android 15). Still runs on Android 4.0+
  (`minSdk 14`).
- **Automatic APK builds on GitHub**: every push to `master` produces a fresh
  APK, published to the [Releases page](../../releases) (see below).
- **Auto keyboard theme**: new "Auto (follow system)" theme option that
  switches between Material Light and Material Black with the system
  dark-mode setting.
- **Modern emoji popup**: the smiley key now offers a grid of 30 current
  Unicode emoji instead of the old text smileys.
- **New adaptive launcher icon** for Android 8.0+ (the 2011 pixel icon is
  still used on older devices).
- Android 12+ compatibility: explicit `android:exported`, immutable
  PendingIntents, package-visibility `<queries>` for dictionary packs,
  POST_NOTIFICATIONS support.
- Fixed: the "Material Black" and "Material Light" theme entries were
  swapped, selecting one gave you the other.

## Getting the APK

### Option 1 - Releases page (easiest)

1. Open the **[Releases](../../releases)** page of this repository.
2. Open **Latest build** (updated on every push to `master`).
3. Download `HackersKeyboard-v…-debug.apk` (always installable) or the
   `…-release.apk` (signed only if secrets are configured, see below).
4. Transfer it to your phone and install it. You may need to allow
   *Install unknown apps* for your browser/file manager first.

### Option 2 - Actions artifacts

1. Open the **[Actions](../../actions)** tab, click a successful
   **Build APK** run.
2. Scroll down to **Artifacts** and download `HackersKeyboard-APKs`.

## How the APK is built on GitHub

The workflow [`.github/workflows/build-apk.yml`](.github/workflows/build-apk.yml)
does all the work. On every push to `master` (and on `v*` tags) it:

1. Checks out the repository on an Ubuntu runner.
2. Installs JDK 17 and Gradle 8.9.
3. Decodes your signing keystore from repository secrets (if configured).
4. Runs `gradle assembleDebug assembleRelease`.
5. Uploads the APKs as build artifacts and publishes them to the Releases
   page - a rolling **Latest build** release for every push, and a permanent
   release for every `v*` tag (e.g. `v1.42.0`).

You can also start a build manually: **Actions** tab → **Build APK** →
**Run workflow**.

## Signed release APKs (recommended)

Without signing secrets, CI produces a **debug** APK and an **unsigned**
release APK. To get properly signed, upgradable release APKs:

1. Generate a keystore once (on any computer with Java installed):

   ```bash
   keytool -genkeypair -v -keystore hackerskeyboard.jks \
     -alias hk -keyalg RSA -keysize 2048 -validity 10000
   ```

2. Base64-encode it and copy the output:

   ```bash
   base64 -w0 hackerskeyboard.jks
   ```

   (On Windows/macOS use `certutil -encode` / `base64 -i` instead.)

3. In this repository go to **Settings → Secrets and variables → Actions →
   New repository secret** and add these four secrets:

   | Secret name        | Value                                        |
   |--------------------|----------------------------------------------|
   | `KEYSTORE_BASE64`  | the base64 string from step 2                |
   | `KEYSTORE_PASSWORD`| the keystore password from step 1            |
   | `KEY_ALIAS`        | the alias (`hk` if you used the command above)|
   | `KEY_PASSWORD`     | the key password from step 1                 |

The next build automatically signs the release APK. Keep the keystore file
safe - it is your identity for future updates.

## Building on your computer

1. Install Android Studio (or just JDK 17 + the Android SDK, platform 35).
2. Clone the repository and open it in Android Studio.
3. Run it on a device, or build an APK with
   `./gradlew assembleDebug` (after a one-time `gradle wrapper` if the
   wrapper jar is not present) - the APK appears in
   `app/build/outputs/apk/`.

## Overview ##

Are you missing the key layout you're used to from your computer when using
an Android device? This software keyboard has separate number keys,
punctuation in the usual places, and arrow keys. It is based on the AOSP
Gingerbread soft keyboard, so it supports multitouch for the modifier keys.

This keyboard is especially useful if you use ConnectBot for SSH access. It
provides working Tab/Ctrl/Esc keys, and the arrow keys are essential for
devices that don't have a trackball or D-Pad.

The supported keyboard layouts include Armenian (Հայերեն), Arabic (العربية),
British (en_GB), Bulgarian (български език), Czech (Čeština), Danish (dansk),
Carpalx English (language "en-CX"), Dvorak English (language "en-DV"), English
(QWERTY), Finnish (Suomi), French (Français, AZERTY), German (Deutsch, QWERTZ),
German Neo2 (Deutsch, language "de-NE"),
Greek (ελληνικά), Hebrew (עברית), Hungarian (Magyar), Italian (Italiano), Lao
(ພາສາລາວ), Norwegian (Norsk bokmål), Persian (فارسی), Portuguese (Português),
Romanian (Română), Russian (Русский), Russian phonetic (Русский, ru-rPH),
Serbian (Српски), Slovak (Slovenčina), Slovenian
(Slovenščina)/Bosnian/Croatian/Latin Serbian, Spanish (Español, Español
Latinoamérica), Swedish (Svenska), Tamil (தமிழ்), Thai (ไทย), Turkish (Türkçe),
and Ukrainian (українська мова).

## Additional resources ##

See the **[Release Notes](https://github.com/klausw/hackerskeyboard/wiki/ReleaseNotes)**
of the original project, the **[User's Guide](https://github.com/klausw/hackerskeyboard/wiki/UsersGuide)**
and the **[FAQ](https://github.com/klausw/hackerskeyboard/wiki/FrequentlyAskedQuestions)**.

Application developers: see
[the page about keyboard support in applications](https://github.com/klausw/hackerskeyboard/wiki/KeyboardSupportInApplications)
if you want to enable the additional keys in your Android application.

![hk-5row-en-s.png](hk-5row-en-s.png)

Based on [klausw/hackerskeyboard](https://github.com/klausw/hackerskeyboard),
originally licensed under the Apache License 2.0 (see LICENSE).

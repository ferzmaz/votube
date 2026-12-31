# VOTube for Android and iPhone

An app for watching YouTube with voice-over translation. Based on [VOTube by Kanoel7](https://github.com/Kanoel7/votube-android), with an extended player and background playback.

- **Android 8.0 or later:** [download the latest APK](https://github.com/ferzmaz/votube/releases/latest)
- **iPhone with iOS 17 or later:** [install through SideStore or AltStore](#iphone)

## Added in this build

- In-app mini player that can be moved, resized with a pinch, paused and closed while browsing
- Picture-in-picture window that shows only the video, with translation still playing
- Seek bar aligned with the bottom edge of the video
- Compact translation controls in the top row of the player
- Status bar background that follows the colors of the video
- Animated comments, description and settings panels
- Fixes for crashes related to background playback and volume settings
- In-app update notifications

The list describes the Android app. The iPhone app includes the mini player, background playback and the translation controls.

## Installation

### Android

1. Download the APK from the [latest release](https://github.com/ferzmaz/votube/releases/latest).
2. Open the file and allow installation from this source if Android asks.

Version 2.0.3 installs over versions 2.0.1 and 2.0.2 of this build. Later versions are offered inside the app, and Android asks for confirmation before installing them. The original VOTube has a different package name and can stay installed alongside this build.

### iPhone

The iPhone app is not available in the App Store. It is distributed as an unsigned IPA file that [SideStore](https://docs.sidestore.io/docs/installation/install) or AltStore Classic signs with the user's own Apple Account.

1. Install SideStore or AltStore Classic by following its instructions. A computer is required for the first setup.
2. Add this source in the app:
   `https://raw.githubusercontent.com/ferzmaz/votube/main/ios/source.json`
3. Install VOTube from the source.

With a free Apple Account, the app must be refreshed in SideStore or AltStore every 7 days. New versions appear in the same source.

The iPhone app has been tested in the iOS simulator only. YouTube playback, translation and picture-in-picture have not been confirmed on a physical iPhone yet. The source code is in the [ios-app branch](https://github.com/ferzmaz/votube-android/tree/ios-app/ios).

### Language

The app interface is in Russian. Russian is also the default translation language.

## Credits and license

- [VOTube](https://github.com/Kanoel7/votube-android) by Kanoel7: original application, [MIT License](LICENSE)
- [voice-over-translation](https://github.com/ilyhalight/voice-over-translation) by ilyhalight: translation engine, [MIT License](THIRD_PARTY_VOT_LICENSE.txt)

This repository contains app releases only. The project is not affiliated with YouTube, Google or Yandex.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/sonor-logo-on-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset=".github/assets/sonor-logo-on-light.svg">
    <img alt="Sonor" src=".github/assets/sonor-logo-on-light.svg" width="320">
  </picture>
</p>

<p align="center">
  <strong>Your music, from your own server.</strong><br>
  macOS · Windows · Linux · Android · iPhone · iPad
</p>

<p align="center">
  <a href="https://sonor.fi"><strong>Download the beta</strong></a>
</p>

<p align="center">
  <img alt="Sonor's home screen on the desktop, with a song playing in the side panel" src=".github/assets/screenshots/desktop-home.webp" width="900">
</p>

Sonor is a music player for Navidrome and other Subsonic or OpenSubsonic servers, Jellyfin, Emby
and Plex. It runs on macOS, Windows, Linux, Android (with Android Auto), iPhone (with CarPlay) and
iPad.

- **Offline downloads:** keep albums, playlists and songs on the device.
- **Play on your other devices:** control your other Sonor devices on the same network, or move the
  queue between them.
- **Cast to speakers and TVs:** Chromecast everywhere, DLNA on desktop and Android, AirPlay on
  iPhone and iPad.
- **Synced lyrics:** from your server, or from LRCLIB when it has none.
- **Likes, ratings and top songs.**
- **Gapless playback.**
- **CarPlay and Android Auto.**
- **Siri,** on iPhone and iPad.
- **Scrobbling, with a switch.**
- **Playlists and queue.**
- **Radio from any song.**

Also: updates in the app, lock screen and headphone controls on Android, iPhone and iPad, the next
songs loaded ahead, media keys on the desktop, Now Playing on macOS and Linux, the system tray,
privacy choices, and an accent colour the app icon follows. The full list, with where each one
works, is on [sonor.fi](https://sonor.fi/#features).

With Plex there are no likes, no radio from a song and no playing on your other devices; lyrics
come from LRCLIB, and offline downloads need a server that allows sync.

With a discovery provider on your server (Octo, octo-fiesta or Aurral), Sonor also finds music you
don't have yet: mixes, stations and charts, search beyond your library, and adding what you like to
your library. What you get depends on the provider. Sonor never downloads music from the internet
itself. Your server does, with the tools you connect to it.
[How music discovery works](https://sonor.fi/discover).

This repository holds what is published for Sonor: the public beta builds and the LGPL source
bundles of the libraries its desktop apps include. Sonor's own source code is not public.

## Screenshots

**Desktop**

<p align="center">
  <img alt="A playlist, with the song it plays in the now-playing panel" src=".github/assets/screenshots/desktop-nowplaying.webp" width="900">
</p>

**Mobile**

<p align="center">
  <img alt="The home screen on a phone, with recently played albums" src=".github/assets/screenshots/phone-home.webp" width="200">
  <img alt="Now playing on a phone, with the cover, controls and progress" src=".github/assets/screenshots/phone-nowplaying.webp" width="200">
  <img alt="Synced lyrics on a phone, following the song" src=".github/assets/screenshots/phone-lyrics.webp" width="200">
  <img alt="The library's downloads on a phone, kept for offline listening" src=".github/assets/screenshots/phone-offline.webp" width="200">
</p>

## Public beta

<img align="right" alt="" src=".github/assets/sonor-icon.svg" width="96">

Download the latest beta from [Releases](https://github.com/sonorhq/sonor/releases). Each beta
ships for:

| Platform | File |
| --- | --- |
| macOS (Apple silicon) | `…-macos.dmg`, signed and notarised |
| Windows (x86-64) | `…-windows-setup.exe` |
| Linux (x86-64) | `…-x86_64.AppImage`, or `…-x86_64.pkg.tar.zst` for Arch |
| Android (arm64) | `…-android.apk` |

iPhone and iPad betas go through [TestFlight](https://testflight.apple.com/join/4wTvkRjG).

**Every beta build expires 90 days after it is built.** The app warns two weeks before, and once
expired it shows a notice and no longer plays music. Download the newest beta from Releases to
keep going. The release notes give each build's expiry date.

Notes for installing:

- **Windows:** the installer is not code-signed yet, so SmartScreen may warn. Choose
  *More info* → *Run anyway*.
- **Linux:** make the AppImage executable (`chmod +x sonor-*.AppImage`) and run it. The AppImage
  needs glibc 2.35 or newer and WebKitGTK 4.1. On Arch, run `sudo pacman -U sonor-*.pkg.tar.zst`.
- **Android:** allow installing from your browser or file manager, then open the APK.

Check a download against the release's `SHA256SUMS` with
`shasum -a 256 -c --ignore-missing SHA256SUMS`.

These are betas: expect bugs. To report one, or to suggest something,
[open an issue](https://github.com/sonorhq/sonor/issues).

## LGPL source bundles

Sonor's desktop builds (macOS, Windows, Linux) include libmpv, FFmpeg and other libraries
licensed under the GNU Lesser General Public License. Sonor itself is not open source, but those
libraries are separate files inside the installed app (dynamically linked), so you may swap them
for your own builds of the same libraries.

Each release carries, per desktop platform, a `sonor-libmpv-sources-<target>.tar` file. It holds:

- the exact source code of those libraries;
- the patches applied;
- the build scripts and configuration;
- the licence texts;
- `README-REBUILD.txt`, which explains how to rebuild the libraries and replace them in an
  installed copy of Sonor.

Check each bundle against `SHA256SUMS`. The release tag matches the Sonor version the bundles
were built for. To ask for the source in another form, open an issue in this repository.

## Licence

Sonor is proprietary software. The terms of use are in the EULA shipped with each build. The
LGPL libraries keep their own licences, included in the bundles above.

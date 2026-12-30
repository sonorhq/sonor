<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/sonor-logo-on-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset=".github/assets/sonor-logo-on-light.svg">
    <img alt="Sonor" src=".github/assets/sonor-logo-on-light.svg" width="280">
  </picture>
</p>

<p align="center">
  <strong>Your music, from your own server.</strong><br>
  A music player for your own Subsonic, Navidrome, Jellyfin, Emby or Plex server.<br>
  macOS · Windows · Linux · Android · iPhone · iPad
</p>

<p align="center">
  <a href="https://sonor.fi"><strong>Download the beta</strong></a> ·
  <a href="https://sonor.fi/#features">Features</a> ·
  <a href="https://github.com/sonorhq/sonor/releases">Release notes</a>
</p>

<p align="center">
  <a href="https://sonor.fi"><img alt="Sonor's home screen on the desktop: quick picks and rows of recently played and recently added albums, with the Now Playing panel on the right" src=".github/assets/screenshots/desktop-home.webp" width="900"></a>
</p>

Sonor plays the music library you keep on your own server: Navidrome and other Subsonic or
OpenSubsonic servers, Jellyfin, Emby and Plex. It is the same player on the desktop, the phone and
the tablet, and in the car with CarPlay and Android Auto. It is in public beta.

## What it does

- **Offline.** Keep albums, playlists, songs and everything you like on the device, and play them
  with no connection.
- **On your other devices.** Control your other Sonor devices on the same network, or move the
  queue between them and carry on at the same second.
- **On speakers and TVs.** Cast to a Chromecast from any device, to a DLNA speaker or TV from the
  desktop and Android, and over AirPlay from iPhone and iPad.
- **In the car.** Browse and play from the car's screen with CarPlay and Android Auto, downloads
  included. On iPhone and iPad, ask Siri for an album, artist, playlist or song.
- **Synced lyrics.** The lyrics follow the line being sung. When your server has none, Sonor gets
  them from LRCLIB. Lyrics in Japanese, Chinese, Korean, Cyrillic, Greek or Indian scripts also get
  a line in Latin letters to sing along, made on your device.
- **Your library.** Likes, ratings and an artist's top songs. Playlists you can make, copy, sort
  and reorder. A queue that picks up where you left off.
- **Radio.** Start from a song, album or artist and the queue fills with similar music from your
  server. Sonor also plays the internet radio stations saved on a Subsonic or Navidrome server.
- **Sound.** Gapless playback everywhere. On the desktop, a ten-band equaliser and volume
  normalisation from ReplayGain tags.
- **Scrobbling, with a switch.** Plays count on your server; switch that off to listen
  anonymously. Or connect ListenBrainz, or a server that speaks its API.

Also: updates in the app, lock screen and headphone controls on Android, iPhone and iPad, the next
songs loaded ahead, share links, media keys and the system tray on the desktop, Discord presence
if you turn it on, privacy choices, and an accent colour the app icon follows. The full list, with
where each one works, is on [sonor.fi](https://sonor.fi/#features).

## Screenshots

<p align="center">
  <img alt="A playlist on the desktop, with the song it plays in the Now Playing panel" src=".github/assets/screenshots/desktop-nowplaying.webp" width="49%">
  <img alt="Synced lyrics on the desktop, beside an album page, with the Japanese line being sung highlighted and the same line in Latin letters under it" src=".github/assets/screenshots/desktop-lyrics.webp" width="49%">
</p>
<p align="center">
  <img alt="The Discover page on the desktop: mixes made for you, stations and charts" src=".github/assets/screenshots/desktop-discover.webp" width="49%">
  <img alt="The Downloads tab of the library on the desktop, listing the albums and a playlist kept for offline play" src=".github/assets/screenshots/desktop-offline.webp" width="49%">
</p>
<p align="center">
  <img alt="The home screen on a phone, with quick picks and recently played albums" src=".github/assets/screenshots/phone-home.webp" width="23%">
  <img alt="Now Playing on a phone, with the cover and the playback controls" src=".github/assets/screenshots/phone-nowplaying.webp" width="23%">
  <img alt="Synced lyrics on a phone, with the Japanese line being sung highlighted and the same line in Latin letters under it" src=".github/assets/screenshots/phone-lyrics.webp" width="23%">
  <img alt="The Downloads tab of the library on a phone, listing albums and a playlist kept on the device" src=".github/assets/screenshots/phone-offline.webp" width="23%">
</p>

## Servers

Not every server offers everything:

| Server | What differs |
| --- | --- |
| Navidrome and other Subsonic or OpenSubsonic servers | Nothing: everything above works. Share links need a server that allows sharing. |
| Jellyfin | No star ratings, internet radio stations or share links. Offline downloads need an account that is allowed to download. |
| Emby | As Jellyfin, and lyrics come from LRCLIB. |
| Plex | No likes, no radio from a song and no playing on your other devices. Lyrics come from LRCLIB, and offline downloads need a server that allows sync. No internet radio stations or share links. |

### Music discovery

With a discovery provider on your server (Octo, octo-fiesta or Aurral), Sonor also finds music you
don't have yet: mixes, stations and charts, search beyond your library, and adding what you like to
your library. What you get depends on the provider. Sonor never downloads music from the internet
itself. Your server does, with the tools you connect to it.
[How music discovery works](https://sonor.fi/discover).

## Public beta

Download the latest beta from [sonor.fi](https://sonor.fi), which picks the file for your system,
or from [Releases](https://github.com/sonorhq/sonor/releases). Each beta ships for:

| Platform | File |
| --- | --- |
| macOS (Apple silicon) | `…-macos.dmg`, signed and notarised |
| Windows (x86-64) | `…-windows-setup.exe` |
| Linux (x86-64) | `…-x86_64.AppImage`, or `…-x86_64.pkg.tar.zst` for Arch |
| Android (arm64) | `…-android.apk` |
| iPhone and iPad | through [TestFlight](https://testflight.apple.com/join/4wTvkRjG) |

**Every beta build expires 90 days after it is built.** The app warns two weeks before, and once
expired it shows a notice and no longer plays music. Sonor tells you when a newer beta is out and
installs it for you on macOS, Windows, Android and the Linux AppImage; on iPhone and iPad it takes
you to the update. The release notes give each build's expiry date.

Notes for installing:

- **macOS:** the build needs a Mac with Apple silicon and does not run on an Intel Mac. The
  `…-macos.zip` in each release is what an installed copy updates from; download the disk image.
- **Windows:** the installer is not code-signed yet, so SmartScreen may warn. Choose
  *More info* → *Run anyway*.
- **Linux:** make the AppImage executable (`chmod +x sonor-*.AppImage`) and run it. The AppImage
  needs glibc 2.35 or newer and WebKitGTK 4.1. On Arch, run `sudo pacman -U sonor-*.pkg.tar.zst`.
- **Android:** allow installing from your browser or file manager, then open the APK.

Check a download against the release's `SHA256SUMS` with
`shasum -a 256 -c --ignore-missing SHA256SUMS`.

These are betas: expect bugs. To report one, or to suggest something,
[open an issue](https://github.com/sonorhq/sonor/issues).

## This repository

This repository holds what is published for Sonor: the public beta builds, their release notes and
the LGPL source bundles of the libraries its desktop apps include. It is also where bugs and
suggestions go. Sonor's own source code is not public.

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

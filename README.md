# Bloodreina

<p align="center">
  <img src="assets/logo.svg" width="160" alt="Bloodreina logo">
</p>

<p align="center">
  <a href="https://github.com/esngga/Bloodreina/actions/workflows/build.yml"><img src="https://github.com/esngga/Bloodreina/actions/workflows/build.yml/badge.svg" alt="Build IPA"></a>
  <img src="https://img.shields.io/badge/iOS-16%20--%2027.3-red" alt="iOS 16 - 27.3">
  <img src="https://img.shields.io/badge/license-AGPL--3.0-darkred" alt="AGPL-3.0">
</p>

**Bloodreina** is an iOS customization toolbox for **iOS 16-27.3** — wallpapers, fonts, icon themes, passcode themes and more, without a full persistent jailbreak.

> Back up your iPhone (iCloud) before applying tweaks. Apply one tweak at a time. Resolution/Gestalt-style changes can break your display — know how to recover before touching them.

## Features

- **Animated wallpapers** — import and apply `.tendies` PosterBoard wallpaper packages, then pick them in Lock Screen → Collections
- **Fonts** — system font overwrites
- **Icon themes** — custom home-screen icon packs
- **Passcode themes** — styled passcode buttons (`.passthm` packages)
- **Wallet cards, lock-screen footnote, device status** and other customization tools
- **Presets** — save, share and import tweak setups (`.swissprofile`, QR codes, `bloodreina://` links; legacy `swissknife://` links still work)
- Multi-engine support across iOS versions, selected automatically

## Install

1. Download the unsigned `Bloodreina.ipa` from the latest [Build IPA workflow run](https://github.com/esngga/Bloodreina/actions/workflows/build.yml) (artifact: `Bloodreina-unsigned-ipa`) or from [Releases](https://github.com/esngga/Bloodreina/releases) when available.
2. Sign and install it with your preferred sideloading tool. A free Apple ID certificate or LiveContainer is recommended; paid developer certificates may not work with every engine.
3. Open Bloodreina, pick a feature, apply one tweak at a time, and respring/reboot if the app asks.

## Build

GitHub Actions builds the unsigned IPA automatically on every push to `main`
(`.github/workflows/build.yml`, macOS runner). To build locally on a Mac:

```sh
./build_swissknife_ipa.sh
# produces Bloodreina.ipa
```

## Credits

Bloodreina is a rebranded fork of [Swiss Knife](https://github.com/werpon2k16/swiss-knife)
by werpon2k16 and contributors, used under the GNU Affero General Public License v3.0.
Full upstream credits are kept in the app under **Settings → About**, in
[`NOTICE.md`](NOTICE.md), and in `Swiss Knife/Resources/THIRD_PARTY_NOTICES.txt`.
Exploit and feature credits belong to their original authors as listed there.

## License

[AGPL-3.0](LICENSE). If you distribute a modified version, you must provide its source under the same license.

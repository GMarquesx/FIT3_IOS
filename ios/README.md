# Elo (iOS app)

SwiftUI app for the Galaxy Fit3. See the [main README](../README.md) for what it does and
[`docs/ARCHITECTURE.md`](../docs/ARCHITECTURE.md) for how it's built.

## Build

The Xcode project isn't committed: [XcodeGen](https://github.com/yonaskolb/XcodeGen) generates it from `project.yml`.

**In CI (no Mac needed):** every push runs `.github/workflows/ios.yml` on a macOS runner and uploads `Elo.ipa`
as an artifact. The app is built unsigned, then ad-hoc signed only to embed the HealthKit entitlement.

**Locally on a Mac:**

```sh
brew install xcodegen
cd ios && xcodegen
open Elo.xcodeproj
```

## Install on an iPhone (free Apple ID)

1. Download `Elo.ipa` from the latest Actions run.
2. Sideload it with [Impactor](https://github.com/khcrysalis/Impactor). Keep **Only Register Main Bundle** checked
   and leave the entitlements file empty, so the embedded HealthKit entitlement is registered.
3. Trust the developer certificate in Settings → General → VPN & Device Management.
4. Free signing lasts 7 days; reinstall to renew.

Other sideloading tools may strip the HealthKit entitlement. Elo detects that and shows a Shortcuts-based fallback
on its Apple Health screen.

## Layout

```
Elo/
  EloApp.swift, RootView.swift      App entry and tab navigation
  Fit3Client.swift, FrameCodec.swift Bluetooth link and frame codec
  HealthSync.swift, HealthWriter.swift, HealthShortcutIntents.swift
  MusicBridge.swift, BandFaces.swift
  *View.swift, MusicCard.swift      Screens
  Band3D.swift, Theme.swift, SVGPath.swift
  Intents.swift                     Shortcuts actions
  en.lproj/, pt-BR.lproj/           English and Portuguese strings
  Fonts/, Assets.xcassets/          Inter, Space Grotesk, JetBrains Mono (OFL); app icon
project.yml                         XcodeGen project
design/gerar_icone.py               App icon generator
```

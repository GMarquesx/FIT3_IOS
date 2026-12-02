<p align="center">
  <img src="docs/media/icon.png" width="96" alt="Elo app icon">
</p>

<h1 align="center">Elo: a Galaxy Fit3 on an iPhone</h1>

<p align="center">
  Reverse engineering the Bluetooth protocol of an Android-only fitness band, and building the iOS app Samsung never made.
</p>

<p align="center">
  <img alt="Swift" src="https://img.shields.io/badge/Swift-SwiftUI-orange">
  <img alt="iOS 17+" src="https://img.shields.io/badge/iOS-17%2B-black">
  <img alt="Bluetooth LE" src="https://img.shields.io/badge/Bluetooth-LE-blue">
  <img alt="Python" src="https://img.shields.io/badge/tools-Python%20%2B%20bleak-3776AB">
  <img alt="CI" src="https://github.com/GMarquesx/FIT3_IOS/actions/workflows/ios.yml/badge.svg">
</p>

---

**I bought a Samsung Galaxy Fit3 without noticing it only works with Android. I have an iPhone.** 🤦

Instead of returning it, I reverse-engineered the band's Bluetooth protocol and wrote my own iOS app. Elo talks to
the band directly, speaking Samsung's own protocol. It does what the official app does on Android, and it also
writes the band's data to Apple Health.

<!-- Demo: add docs/media/demo.gif and uncomment
<p align="center"><img src="docs/media/demo.gif" width="320" alt="Elo demo"></p>
-->

<p align="center">
  <img src="docs/media/elo-today.jpg" width="230" alt="Today screen with a 3D model of the band">
  <img src="docs/media/shortcuts-automation.jpg" width="230" alt="Shortcuts automation forwarding notifications to the band">
  <img src="docs/media/elo-v0.1-prototype.jpg" width="230" alt="First prototype">
</p>

## What it does

| | |
|---|---|
| 🔔 **Notifications** | WhatsApp, Messages and Instagram notifications reach the band (through an iOS Shortcuts automation), with a short buzz, a cooldown and a sleep mode |
| ❤️ **Health sync** | Answers the band's health handshake the way Samsung Health would, receives its sync data and acknowledges each batch |
| 🍎 **Apple Health** | Writes heart rate, steps, distance, active energy and SpO₂, with **Galaxy Fit3** as the source. Re-syncs replace samples instead of duplicating them |
| 🎵 **Music** | The band's music screen shows the current Apple Music track; play/pause and skip on the band control the Music app |
| ⌚ **Watch faces and widgets** | List and switch watch faces; turn widgets on and off, reorder and restore them |
| 💓 **Live heart rate** | On demand or every 15/30/60 min, to save battery on both devices |
| 🛠️ **Developer console** | Every frame in and out, labelled, filterable and exportable. This was the main reverse-engineering tool |

The UI is SwiftUI, in English and Portuguese, with an interactive 3D model of the band.

## How it was done

There's no public documentation for this protocol. I treated the band like unknown hardware on a test bench:
observe, guess, test on the device, repeat.

```mermaid
flowchart LR
    A[BLE explorer<br/>Python + bleak] --> B[Frame format<br/>LEN · CRC16 · payload · CRC16]
    B --> C[Hand-crafted frames<br/>tested one by one]
    C --> D[Time, battery, buzz,<br/>notifications, language]
    D --> E[Static analysis of the<br/>official Android plugin]
    E --> F[Health handshake,<br/>music, faces, widgets]
    F --> G[iOS app + Apple Health]
```

1. **Check-up.** A Python explorer listed the band's GATT services and found a vendor service `0x1A1A`: Samsung
   Accessory Protocol (SAP).
2. **Pairing.** The SAP channel answered *Insufficient Authentication* until the PC paired with numeric comparison
   on the same connection.
3. **Frame format.** `LEN | CRC16(LEN) | payload | CRC16(payload)` with CRC-16/ARC. The codec was validated against
   97 captured frames before anything was built on it.
4. **Testing frames by hand.** Time sync, battery, the "find my band" buzz, notifications, finishing setup and the
   band language were decoded by sending one guess at a time and watching the band.
5. **Reading the official plugin.** Decompiling it gave the real channel map, the health sub-protocol and a
   surprise: timestamps count seconds since **1990**.
6. **Closing the loop.** Elo answers the band's capability exchange, reassembles fragmented messages and
   acknowledges each sync. That evening the band's heart-rate history showed up in Apple Health.

📖 **The full story, with real terminal logs:** [`docs/JOURNEY.md`](docs/JOURNEY.md)

### Protocol at a glance

```
00 05 03 C0 | 01 40 1F 1F 0D | 33 D0        ← "find my band": buzz
└LEN┘ └CRC┘   │  │  └ch┘ └cmd   └CRC16┘
              │  └ flags
              └ 01 phone → band, 00 band → phone
```

| Channel | Service | Used for |
|---|---|---|
| `0x01` | OOBE | Identity, time sync, finishing setup |
| `0x06` | Watch faces | List, switch |
| `0x07` | Notifications | Title, body, app |
| `0x09` | Music | Track info, playback state, buttons |
| `0x0A` | Health | Handshake, capability, sync data |
| `0x0B` | Settings | Battery, language |
| `0x0F` | Widgets | List and order |
| `0x1F` | Find | Buzz |

📖 **Full reference:** [`docs/PROTOCOL.md`](docs/PROTOCOL.md)

## Tech stack

- **iOS app:** Swift and SwiftUI (iOS 17), CoreBluetooth with state restoration, HealthKit, App Intents (Shortcuts),
  MediaPlayer, CoreLocation
- **Reverse-engineering tools:** Python + bleak (BLE sniffer and frame codec), jadx (static analysis),
  Android HCI snoop parsing
- **Build:** XcodeGen and GitHub Actions on macOS. No Mac needed: CI produces the `.ipa`, which is sideloaded with a
  free Apple ID

📖 **App architecture:** [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md)

## Repository

```
ios/              Elo, the iOS app (SwiftUI) + XcodeGen project
tools/            Python BLE sniffer and frame codec
  history/        Every earlier sniffer version, v1 → v10
android/          Helpers to pull and parse an Android Bluetooth HCI log
docs/
  JOURNEY.md      The reverse-engineering story
  PROTOCOL.md     Protocol reference (English)
  PROTOCOLO.pt-BR.md  Detailed working notes (Portuguese)
  ARCHITECTURE.md How the app is organised
  logs/           Sanitized terminal and app logs
  media/          Screenshots
```

## Build and install

Download `Elo.ipa` from the latest [Actions run](https://github.com/GMarquesx/FIT3_IOS/actions) and sideload it
with Impactor. Details and local builds: [`ios/README.md`](ios/README.md).

## Status

| | |
|---|---|
| ✅ Working | Pairing and session, notifications, buzz, battery, time, language, live heart rate, health sync of heart-rate history, Apple Health |
| 🧪 Implemented, being tested | Music control, steps, SpO₂ and calories parsing, watch faces, widgets |
| 🔜 Next | Sleep records, file transfer (custom wallpapers, album art) |

## Disclaimer

Personal, educational project. Not affiliated with or endorsed by Samsung or Apple. No Samsung code or binaries are
included in this repository.

---

<p align="center">
  Made by <b>Gabriel Marques</b>, a developer who likes building software that talks to hardware.<br>
  Computer Engineering student · São José dos Campos, Brazil<br>
  <a href="https://www.linkedin.com/in/gmarquesx">LinkedIn</a> · <a href="https://github.com/GMarquesx">GitHub</a>
</p>

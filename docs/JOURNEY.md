# Reverse-engineering journey

This is the log of how a Galaxy Fit3, a band that officially works only with Android, ended up syncing with an
iPhone through my own app. It took about a week of evenings (19–25 Nov 2026), done the way you'd approach unknown
hardware in a lab: observe, guess, test on the device, repeat.

Every terminal excerpt below is real. The device address, serial number, TWID and pairing PINs were removed before
publishing. The full sanitized logs are in [`logs/`](logs/).

---

## 0. The problem

The band arrived and the only iOS option, a third-party app, could connect but never got past the band's setup
screen. Its own log showed why: it didn't understand part of what the band was sending.

```
5:39:04 PM  SAP notify suscrito
5:39:04 PM  SAP write listo
5:39:04 PM  SAP ?: frame inválido (16 B)
```

So the plan became: make the band fully work from a PC first (Python), understand the protocol, and only then write
an iOS app.

## 1. Check-up: what does the band expose?

A small Python explorer built on [bleak](https://github.com/hbldh/bleak) listed every GATT service and
characteristic. Full output: [`logs/01-checkup-terminal.log`](logs/01-checkup-terminal.log).

```
PS> python fit3_sniffer.py explore --pair
[ok] encontrada: Galaxy Fit3 (466A)  74:19:0A:XX:XX:XX
[17:36:04] conectado: Galaxy Fit3 (466A) 74:19:0A:XX:XX:XX  MTU=512
[17:36:05] pair() falhou: Could not pair with device: FAILED
[17:36:05] SERVICO 0000180d-0000-1000-8000-00805f9b34fb (Heart Rate)
[17:36:05]    CHAR HR_MEAS   00002a37-...  props=notify
[17:36:05] SERVICO 00001a1a-0000-1000-8000-00805f9b34fb (Vendor specific)  <== canal SAP
[17:36:05]    CHAR SAP_797A  797ae4e9-2e58-4fe8-b48d-b5c79599fb9b  props=read,notify
[17:36:05]    CHAR SAP_63E3  63e30bad-4206-4596-839f-e47cbf7a4b5d  props=write,write-without-response
```

Two findings:

- A standard **Heart Rate** service (`0x180D`): an easy win for later.
- A vendor service **`0x1A1A`** with one notify and one write characteristic: Samsung Accessory Protocol (SAP),
  the pipe everything else goes through.

## 2. Locked door: pairing

Subscribing to the SAP characteristic failed every time
([`logs/02-sap-locked.log`](logs/02-sap-locked.log)):

```
[17:30:29] falha ao inscrever em SAP_797A: (5, 'GATT Protocol Error: Insufficient Authentication')
```

The band requires **numeric-comparison pairing with encryption and authentication**. While it's in setup mode, the
key doesn't survive a disconnect, so pairing and using the channel must happen on the same connection. Once the
sniffer drove Windows' pairing API itself, the door opened:

<img src="media/windows-pairing.png" width="320" alt="Windows pairing dialog: Your device is ready to go - Galaxy Fit3">

```
[18:00:50] pedido de pareamento: tipo=<DevicePairingKinds.CONFIRM_PIN_MATCH: 8>
[18:00:52] pareamento (<DevicePairingProtectionLevel.ENCRYPTION_AND_AUTHENTICATION: 3>) -> PAIRED
[18:00:53] SAP notify ativo
```

## 3. The frame format

With the channel open, the band started talking. Comparing dozens of frames gave the format:

```
00 05 03 C0 | 01 40 1F 1F 0D | 33 D0
└LEN┘ └CRC┘   │  │  └ch┘ │     └CRC16(payload)┘
              │  │       └ command
              │  └ flags (0x40)
              └ direction: 01 phone→band, 00 band→phone
```

- `LEN` is 2 bytes, big endian. Each CRC is **CRC-16/ARC**: one over the length, one over the payload.
- Responses set bit 6 of the command (`01 → 41`, `83 → 43`).
- The band acknowledges every frame with a 4-byte transport ACK, `88 40 80 00` / `88 50 80 00`. Bit `0x10` toggles.

The codec was checked against 45/45 frames from the third-party app's log and 52/52 frames from my own session
before anything else was built on top of it ([`tools/fit3_frame.py`](../tools/fit3_frame.py)).

## 4. First words: setup, time and the first buzz

Replaying the session handshake and trying commands one by one on each channel produced the first real results
([`logs/03-first-session-and-buzz.log`](logs/03-first-session-and-buzz.log)):

```
TX  00 0A 07 80 01 40 01 01 01 04 02 05 00 0E 66 D1      ch 01 cmd 01  → identify yourself
RX  00 7C E1 01 00 40 01 01 41 01 0C "R390XXU0AZA3" 02 0B "Galaxy Fit3" 03 "SM-R390" … (serial, TWID redacted)
TX  00 1C C9 01 01 40 01 01 83 01 53 … "1795122053" …     ch 01 cmd 83  → set the time (Unix time as text)
RX  00 0B C7 41 00 40 01 01 43 01 3A 02 00 03 01 10 A5    → OK, battery 0x3A = 58 %
TX  00 05 03 C0 01 40 1F 1F 0D 33 D0                      ch 1F cmd 0D  → find my band: buzz!
RX  00 09 06 C0 00 40 1F 1F 4E 10 01 12 3A 23 59          → buzzing
```

The command `01/84 01` turned out to be "setup finished". It took the band off its *"check your phone to finish"*
screen for the first time.

## 5. Notifications

Notifications live on channel `0x07`, command `0x80`, as a list of tag/value fields:

```
00 5B FB 41 | 01 40 07 07 80 0B 00 01 01 01 00 00 00 | 06 05 <id> | 02 <time ms, 8 B LE> | 03 <len> <title> | 04 <len 2 B> <body> | 0E <len> <app> | …
```

Titles and bodies are UTF-8, so accents and emoji work. The band renders a limited set of emoji in color and the rest
in monochrome.

<img src="media/elo-v0.1-prototype.jpg" width="260" alt="Elo v0.1: battery, heart rate, test notification form">

*Elo v0.1, the first iPhone build: connect, buzz, send a test notification.*

## 6. Band language: brute force

Language is `0B/01 04 <id> 00`. With no documentation, the sniffer simply walked through the IDs and I wrote down
what appeared on the band's screen ([`logs/04-language-scan.log`](logs/04-language-scan.log)):

```
[19:01:45] >> idioma id=48
[19:02:00] id 48 = spanish
[19:02:39] id 50 = ingles
[19:04:46] id 55 = portugues(pt)
...
```

The IDs follow alphabetical order of the language code. One of them (Persian, right-to-left) froze the band until a
restart.

## 7. Heart rate the easy way

The standard Heart Rate Measurement characteristic works as soon as the band is paired
([`logs/05-heart-rate.log`](logs/05-heart-rate.log)): `06 48` means flags `0x06` (sensor contact) and **72 bpm**.

```
[19:12:28] RX HR_MEAS   06 48
[19:12:30] RX HR_MEAS   06 47
```

## 8. Moving to the iPhone

With the basics understood, everything moved into **Elo**, a SwiftUI app built on GitHub Actions (no Mac) and
sideloaded. iOS Shortcuts forward notifications from WhatsApp, Messages and Instagram to the app:

<img src="media/shortcuts-automation.jpg" width="260" alt="Shortcuts automation: when I receive a notification, send Body from Title to the band">
<img src="media/elo-today.jpg" width="260" alt="Elo Today screen with a 3D model of the band">

## 9. Reading the official plugin

Steps, sleep and SpO₂ never showed up in the traffic, and trying commands at random was getting nowhere. Static
analysis of the official Android plugin (jadx) gave the missing map:

- **The SAP channel number is the service ID:** `0x06` watch faces, `0x07` notifications, `0x09` music,
  `0x0A` health, `0x0F` widgets.
- **Earlier guesses were wrong:** what I thought was the "watch faces" channel was actually widgets.
- **Health uses its own tag/value sub-protocol** with sequence numbers and a capability exchange with
  "Samsung Health" before any data flows.
- **Timestamps count seconds since 1 January 1990**, not 1970.

Every finding from the APK still had to be confirmed against a live capture before it went into the app.

## 10. The health handshake

The band asks `0A/A2` (who are you?) every 20 seconds until it gets the right answer. Once Elo answered it, the
band sent its health capability: 875 bytes, split into **two SAP fragments**. Elo didn't know about fragments yet,
so it labelled them "Invalid CRC". The CRCs were fine
([`logs/06-iphone-capability-fragments.log`](logs/06-iphone-capability-fragments.log)):

```
RX  01 EE DC 81 | 02 40 0A 0A A0 17 E0 12 29 A0 01 A1 04 33 A3 11 "Galaxy Fit3(466A)" A4 0B "Galaxy Fit3" A5 07 "SM-R390" …
RX  01 83 31 40 | 06 41 00 00 18 27 00 00 19 27 …
                  └ 02 = first fragment (carries the channel), 06 = last fragment
```

After Elo learned to reassemble fragments and answer the capability the way Samsung Health would, the band
started sending data ([`logs/07-iphone-health-sync.log`](logs/07-iphone-health-sync.log)):

```
RX  Health sync (147 B)  … 82 03 E0 43 29 0A 01 36 00 00 00 01 D0 AE 68 45 02 A4 BC 68 45 … 20 44 21 44 22 46 … 24 08 00 00 00 0B 44 44 46 0E 45 45 45 …
TX  Sync ACK             42 02 E0 43 29 04 02 01 01
```

That's a heart-rate record: start `0x4568AED0` (seconds since 1990, 18:00 local time), average `0x44` = 68 bpm,
min 68, max 70, then per-minute bins. On the first try every sample was dated **November 2006** and filtered out
as old. That was the 1970/1990 epoch at work.

## 11. Apple Health and the missing entitlement

Writing to Apple Health needs the HealthKit entitlement. The first sideloading tool silently dropped it, and iOS
refused to even show the permission prompt:

<img src="media/healthkit-missing-entitlement.jpg" width="260" alt="Elo's Apple Health screen showing: Missing com.apple.developer.healthkit entitlement">

The fix was to embed the entitlement in CI with an ad-hoc signature, then sideload with a tool that requests
capabilities from the binary's entitlements instead of dropping them:

<img src="media/impactor.png" width="420" alt="Impactor sideloading tool with Only Register Main Bundle option">

The same evening the band's heart-rate history showed up in Apple Health, with **Galaxy Fit3** as the source.

---

## What's left

- **Sleep records:** the data already arrives in the sync; the parser just isn't written yet.
- **File transfer:** needed for custom wallpapers and album art.
- **Volume from the band:** iOS has no public API for an app to set the system volume.

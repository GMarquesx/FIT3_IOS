# Elo architecture

Elo is a single-target SwiftUI app (iOS 17). One object, `Fit3Client`, owns the Bluetooth link and the protocol
state. The screens observe it, and small bridges connect it to iOS services: Apple Health, Shortcuts and the Music
app.

```mermaid
flowchart TB
    subgraph iOS
        SC[Shortcuts automation<br/>notification received] -->|App Intent| IN[Intents.swift]
        MU[Music app<br/>MPMusicPlayerController]
        HK[(Apple Health<br/>HealthKit)]
    end

    subgraph Elo
        UI[SwiftUI screens<br/>Today · Health · Workout · Alerts · Console]
        IN --> FC
        UI <--> FC[Fit3Client<br/>CoreBluetooth · session · routing]
        FC <--> CODEC[FrameCodec<br/>LEN · CRC-16/ARC · fragments]
        FC --> HS[HealthSync<br/>handshake · large data · SYNC_DATA parser]
        FC --> MB[MusicBridge<br/>channel 0x09]
        FC --> BF[BandFaces / widgets<br/>channels 0x06 · 0x0F]
        HS --> HW[HealthWriter]
        HW --> HK
        MB <--> MU
    end

    CODEC <-->|BLE GATT 0x1A1A| BAND[Galaxy Fit3]
```

## Modules

| File | Responsibility |
|---|---|
| `Fit3Client.swift` | Scan, connect and reconnect by saved UUID, with state restoration so iOS can relaunch the app for BLE events. Opens the SAP session, queues writes, reassembles fragments and routes each frame by channel. Also handles live heart rate, notifications, sleep mode and the console log |
| `FrameCodec.swift` | Builds and parses frames: length + CRC, payload, CRC. Recognises ACKs, handshakes and fragments |
| `HealthSync.swift` | Health sub-protocol: GM capability and capability replies, large-data reassembly, the `SYNC_DATA` parser (steps, heart rate, SpO₂, calories, day summary) and the 1990 epoch |
| `HealthWriter.swift` | Writes to HealthKit with `HKMetadataKeySyncIdentifier` / `SyncVersion`, so a re-sync replaces samples instead of duplicating them. Reads the provisioning profile to detect a missing HealthKit entitlement |
| `HealthShortcutIntents.swift` | Fallback for builds without HealthKit: Shortcuts actions that hand new values to "Log Health Sample" |
| `MusicBridge.swift` | The band's music screen: track metadata and playback state out, buttons in |
| `BandFaces.swift`, `WidgetsView.swift` | Watch-face list and switching, widget order |
| `Intents.swift` | App Intents for Shortcuts: send a notification, buzz, call alert, battery, sleep mode |
| `Band3D.swift` | 3D model of the band. CSS-style 3D transforms ported to a 4×4 matrix and rendered with `projectionEffect` and painter's-algorithm face sorting |
| `Theme.swift`, `SVGPath.swift` | Design tokens (colors, Inter / Space Grotesk / JetBrains Mono), localization helper `L()`, and an SVG path parser for the icons |

## Design decisions

- **One owner for the link.** BLE callbacks, protocol state and the frame log all live in `Fit3Client`, so there is
  one place to look when something goes wrong, and the console sees every byte.
- **Battery first.** Heart rate is measured on demand or on a schedule (15/30/60 min), not continuously. Notification
  buzzes have a cooldown, and RSSI polling only runs in the foreground.
- **Idempotent health writes.** Every HealthKit sample carries a sync identifier derived from the band's own
  timestamp, so syncing the same data twice is harmless.
- **Answer like the official stack.** The band only releases data to something that behaves like Samsung Health.
  Elo mirrors the plugin's handshake instead of inventing its own.
- **No Mac required.** XcodeGen generates the project in CI; GitHub Actions builds an unsigned `.ipa` with the
  HealthKit entitlement embedded through an ad-hoc signature.

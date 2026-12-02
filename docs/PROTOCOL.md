# Galaxy Fit3 protocol reference

What's known about the Galaxy Fit3 (SM-R390) Bluetooth LE protocol, from live captures and static analysis of
the official Android plugin. The more detailed working notes are in Portuguese:
[`PROTOCOLO.pt-BR.md`](PROTOCOLO.pt-BR.md).

Status: ✅ implemented in Elo and confirmed on the band · 🧪 implemented, not fully confirmed · 📄 known from the
plugin only.

## Transport

| | |
|---|---|
| GATT service | `0x1A1A` (Samsung Accessory Protocol, SAP) |
| Band → phone | notify `797AE4E9-2E58-4FE8-B48D-B5C79599FB9B` |
| Phone → band | write `63E30BAD-4206-4596-839F-E47CBF7A4B5D` |
| Pairing | Numeric comparison, encryption + authentication. In setup mode, pair and use the link on the same connection |
| Also exposed | Standard Heart Rate (`0x180D`), Device Information (`0x180A`) |

The first frame in each direction is the SAP handshake (`68 15 …` from the phone, `68 14 … "SAMSUNG_ACCESSARY__" …`
from the band).

## Frame ✅

| Field | Size | Content |
|---|---|---|
| LEN | 2 B, big endian | payload length |
| CRC(LEN) | 2 B, big endian | CRC-16/ARC of the 2 LEN bytes |
| PAYLOAD | LEN | `dir 40 ch ch cmd data…` |
| CRC(PAYLOAD) | 2 B, big endian | CRC-16/ARC of the payload |

- `dir`: `01` phone → band, `00` band → phone. The channel byte is repeated.
- `cmd & 0x3F` is the command ID; the top two bits are the type. Responses set `0x40`.
- **Transport ACK** from the band: payload `88 40 80 00` / `88 50 80 00` (bit `0x10` toggles).
- **Fragments**: large messages are split. Payload `02 4x ch ch …` is the first fragment, `06 4x …` the last
  (it doesn't repeat the channel). Concatenate the bodies.

## Channels

The channel number is the SAP service ID, taken from `hmaccessoryservices_new.xml` in the plugin.

| ID | Service | Status |
|---|---|---|
| `01` | OOBE: identity, features, time, setup | ✅ |
| `04` | lbs-server | 📄 |
| `05` | Weather | 📄 |
| `06` | Watch faces | 🧪 |
| `07` | Notifications | ✅ |
| `08` | Calendar / time zone | ✅ time zone |
| `09` | Music | ✅ |
| `0A` | Health | ✅ |
| `0B` | Settings: battery, language | ✅ |
| `0F` | Widgets | 🧪 |
| `18` | Apps list | 📄 |
| `1E` | OTA transfer | 📄 |
| `1F` | Find my band | ✅ |

## Setup and identity (`01`) ✅

| Command | Meaning |
|---|---|
| `01` → `41` | Identity: firmware, model, serial, TWID, battery capacity |
| `02` → `42` | Feature list |
| `83 01 53 00 02 00 03 0A "<unix time>" 04 01 30 2A 05 00` → `43` | Set the time; the response carries the battery % |
| `84 01` | Setup finished. The band leaves its *"check your phone"* screen |

Minimal sequence that brings a fresh band up: SAP handshake → `01/01` → `01/02` → `01/83` (time) → `08/4C`
(time zone) → `0A/A1` (config) → `0B/02` → `07/0D` → `07/0E` → `01/84 01`.

## Notifications (`07`, command `80`) ✅

Tag/value fields: `06` notification ID (text), `02` time in ms (8 B LE), `03` title (1-byte length), `04` body
(2-byte LE length), `0E` app name, `09` icon name. UTF-8 throughout.

## Settings (`0B`) ✅

- `02` → `42 06 00 05 <battery %>`. The band also sends `0B/02` by itself when the battery changes.
- Language: `01 04 <id> 00` → `41 20 01`. IDs follow alphabetical order of the language code (`50` English,
  `55` Portuguese, …).

## Find (`1F`) ✅

`0D` starts the buzz (→ `4E 10 01`), `0F` stops it (→ `50 10 01`).

## Health (`0A`) ✅

One-byte header: bit 7 frame type, bit 6 request/response, bits 0–5 message ID. Integers are little endian.
**Timestamps are seconds since 1990-01-01** (add `631152000` to get Unix time).

| Msg ID | Message |
|---|---|
| 2 | `SYNC_DATA`: the band sends `82 …`, the phone confirms with `42 02 E0 <seq> 04 02 01 01` |
| 3 | `REQUEST_DATA`: `03 E0 <seq>` asks the band to sync now; the band can also ask (`03 …`), answered with `43 E0 <seq> 04 02 01 01` |
| 32 | Capability (`A0`, 875 B in 2 fragments), repeated every ~20 s until answered |
| 34 | `GM_REQUEST_CAPABILITY` (`A2 02 E0 <seq> E1 <version>`), repeated every ~20 s until answered |
| 62 / 63 | Large-data ACK / chunk |

**Handshake**

1. Band: `A2 02 E0 <seq> E1 2D 01`.
2. Phone: `E2 04 E0 <seq> E1 <min(version, 301)> D0 02 D2 <Samsung Health versionCode, 4 B>`.
   Answering "Samsung Health not installed" (`D0 01`) means the band never syncs.
3. Band: capability `A0 …`.
4. Phone: `E0 <n> A1 <protocol> C0 02 C1 00 A0 01 C2 02 A2 <S Health version>`, plus the band's own feature (`A9`),
   binning (`AE`), protocol (`AF`), address (`B1`), data manifest (`B2`) and message (`C3`) blocks echoed back.
5. The band starts sending `SYNC_DATA`.

**SYNC_DATA body**: `82 <n params>`. Each parameter starts with a type:

| Type | Content | Layout |
|---|---|---|
| `E0` | sequence | 2 B |
| `04` / `05` | message info / device info | 1-byte length + bytes |
| `07` | steps | `[more][tag value] × 12` |
| `0A` | heart rate | `[more][len 4 B][body]`: `01` start, `20` avg, `21` min, `22` max, `24` per-minute bins (minute, avg, min, max) |
| `17` | calories | `[more][tag value] × 7`: `70` day, `71` active, `72` resting (float) |
| `70` | SpO₂ | `[more][len 4 B][body]`: `01` start, `A9` SpO₂, `AA` bpm, `AB` min, `AC` max |
| `7E` | day summary | `[more][len 4 B][body]`: `2C` day, `31` steps, `32` calories, `33` distance, `34` goal |

**Large data**: `3F <flag> <chunk 4 B> <body>` (flag low bits: `0` first, `1` middle, `2` last). After the last
chunk the phone sends `3E 09 <chunk count 4 B>`.

## Music (`09`) ✅

Byte 0 = format (`0x80`) | response (`0x40`) | message ID. Format 1 has a parameter count in byte 1. Text is
`id, 1-byte length, UTF-8`.

| Band asks | Phone answers |
|---|---|
| `01 01 <0/1/2>` wants updates | `57 01 01 <same value>`, then `D1`/`D2` on every change |
| `02` metadata | `D1 05 01 <duration ms 8 B> 02 <title> 03 <artist> 04 <art file> 05 <app id>` |
| `03` state | `D2 04 01 <03 playing / 02 paused> 02 <position ms 8 B> 04 <item 8 B> 03 <app id>` |
| `04 01 <key> 02 <action>` button | key `2` play/pause, `3` previous, `4` next |
| `05` capability / `06` volume | `54 …` / `55 …` |

## Watch faces (`06`) 🧪 and widgets (`0F`) 🧪

- Faces: `00` (`GET_ALL_INFO`) → `40 00 <current> 01 <max> 02 <count> 03 <n> {18 <k> params…}`.
  Switch with `03 04 <id> 1D <sampler>`.
- Widgets: the band sends `0F/00 01 <n> {03 <id> 02 <position>}` (`FF` = hidden).
  Set with `0F/01 01 <n> {03 <id> 02 <position>}`, sorted by ID.

## Still open

- Sleep record parsing (types `10`, `11`, `89`)
- File transfer (`safiletransfer`) for wallpapers and album art
- Reconnecting with a stored key without re-pairing while the band is in setup mode

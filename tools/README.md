# Tools (Python)

The PC side of the reverse engineering. Everything here was used on Windows with a built-in Bluetooth adapter.

```sh
pip install bleak
python fit3_sniffer.py scan          # find the band
python fit3_sniffer.py explore --pair # list GATT services and characteristics
python fit3_sniffer.py vibrar        # pair, open the SAP session, buzz the band
python fit3_sniffer.py notificar --de "Elo" --texto "Hello" --app "WhatsApp"
python fit3_sniffer.py idioma --de 48 --ate 65   # walk through language IDs
python fit3_sniffer.py bpm           # live heart rate (standard 0x2A37)
python fit3_sniffer.py enviar <hex payload> ...  # send raw payloads after opening the session
```

Each run writes a `.jsonl` log (one event or frame per line) to `logs/`. That folder is git-ignored because raw
logs contain the band's serial number and notification content. Sanitized excerpts are in
[`docs/logs/`](../docs/logs/).

| File | |
|---|---|
| `fit3_sniffer.py` | BLE explorer / sniffer / test bench (latest version) |
| `fit3_frame.py` | Frame codec: LEN, CRC-16/ARC, direction, ACK detection |
| `history/` | Every earlier version (v1 → v10), kept to show how the decoding evolved one step at a time |

The script messages are in Portuguese; it started as a quick lab tool.

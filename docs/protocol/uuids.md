# BLE UUID map

Every 128-bit UUID referenced in the dex of `Exwayboard_1.8.1_vc38.apk`.

**Extraction is confirmed** — these strings are present in the app's compiled code, read
directly out of `classes.dex`, `classes2.dex` and `classes3.dex`. **Role assignment is
mostly inferred** and is marked as such per row. Nothing here has been verified against a
physical board.

See [method.md](method.md) for how to reproduce this list.

## Custom services

| UUID | Role | Confidence |
| --- | --- | --- |
| `0000F1F0-0000-1000-8000-00805F9B34FB` | Custom service #1 | inferred |
| `0000F1F1-0000-1000-8000-00805F9B34FB` | Characteristic under F1F0 | inferred |
| `0000F1F2-0000-1000-8000-00805F9B34FB` | Characteristic under F1F0 | inferred |
| `0000F2F0-0000-1000-8000-00805F9B34FB` | Custom service #2 | inferred |
| `0000F2F1-0000-1000-8000-00805F9B34FB` | Characteristic under F2F0 | inferred |
| `0000F2F2-0000-1000-8000-00805F9B34FB` | Characteristic under F2F0 | inferred |

The `F1Fx` / `F2Fx` shape — one service with two characteristics, twice — is the
conventional layout for a paired write/notify channel. Two such groups suggests two
separate endpoints, most likely board and remote.

> **TODO (Phase B)** — from the decompiled source, determine for each: which is service vs.
> characteristic, which characteristic is write and which is notify, and which group talks
> to the board vs. the remote. Then change these rows to **confirmed**.

## Firmware update

| UUID | Role | Confidence |
| --- | --- | --- |
| `0000FEE8-0000-1000-8000-00805F9B34FB` | OTA service | inferred |
| `0000FEE9-0000-1000-8000-00805F9B34FB` | OTA characteristic | inferred |

`FEE8`/`FEE9` is the well-known Telink BLE OTA service pair, which would imply a Telink
SoC in the board or remote.

> **TODO (Phase B)** — confirm against the decompiled OTA code path, and note the chunking
> and acknowledgement scheme. Also cross-check against the FCC internal photos once
> archived — if the radio SoC is visibly Telink, that corroborates it from the hardware side.

## Unidentified

| UUID | Notes | Confidence |
| --- | --- | --- |
| `d44bc439-abfd-45a2-b575-925416129600` | Paired with `…9601`; service/characteristic pair | unidentified |
| `d44bc439-abfd-45a2-b575-925416129601` | Paired with `…9600` | unidentified |
| `258EAFA5-E914-47DA-95CA-C5AB0DC85B11` | Single UUID, no obvious pair | unidentified |
| `003784cf-f7e3-55b4-6c4c-9fd140100a16` | Paired with `01…`; note the leading-byte increment | unidentified |
| `013784cf-f7e3-55b4-6c4c-9fd140100a16` | Paired with `00…` | unidentified |

> **TODO (Phase B)** — identify these. Some are likely to belong to bundled third-party
> libraries rather than to Exway's own protocol; the app ships Netty and a PDF renderer
> among others, so not every UUID in the dex is part of the board interface. Determining
> which are Exway's and which are library noise is part of the work, and rows that turn out
> to be irrelevant should be marked as such rather than deleted — knowing a UUID is a dead
> end is useful too.

## Standard

| UUID | Role | Confidence |
| --- | --- | --- |
| `00002902-0000-1000-8000-00805F9B34FB` | Client Characteristic Configuration Descriptor | confirmed |
| `00000000-0000-1000-8000-00805F9B34FB` | Bluetooth SIG base UUID | confirmed |

The presence of the CCCD confirms the app subscribes to notifications, i.e. the board
pushes telemetry rather than only answering polls.

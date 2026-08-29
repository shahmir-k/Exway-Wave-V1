# Exway Wave BLE protocol

How the board, the remote, and the phone app talk to each other — recovered from the
archived app rather than from any Exway documentation, because none exists.

**Why this matters:** the app that speaks this protocol is delisted and Exway's backend is
already partly unreachable. A written protocol reference outlives both. Tools rot; notes
don't.

## Status

| Section | State |
| --- | --- |
| [UUID map](uuids.md) | Extracted from the APK; roles largely inferred |
| [Method](method.md) | Extraction reproducible; decompilation pending |
| Packet framing | Not started — Phase B |
| Command set | Not started — Phase B |
| Telemetry fields | Not started — Phase B |
| OTA behaviour | Not started — Phase B |

## Confidence convention

Every claim in these documents carries one of:

- **confirmed** — read directly out of decompiled code or captured bytes, with the source
  named in [method.md](method.md)
- **inferred** — deduced from naming, structure, or convention, but not directly evidenced
- **unidentified** — recorded because it exists, with no claim made about it

A public protocol reference that blurs these is worse than no reference at all, because the
next person builds on it. Nothing here has been verified against a physical board.

## Scope

This documents the protocol. It deliberately does **not** include code that connects to or
writes to a board. Writing malformed packets to an ESC or an OTA endpoint on hardware that
can no longer download replacement firmware is not a recoverable mistake.

## Transport

> **TODO (Phase B)** — establish the topology. The app appears to expose two similar
> service groups, which suggests it speaks to the board and the remote separately rather
> than routing everything through one. Confirm:
> - What the board advertises, and under what name
> - Whether the phone connects to the board, the remote, or both
> - MTU and whether the app negotiates a larger one
> - Connection interval, if the app requests one

## Packet framing

> **TODO (Phase B)** — the wire format: start-of-frame marker, length field and what it
> counts, opcode, payload, checksum type and coverage, byte order. Include annotated hex
> examples for at least one command and one response.

## Command set

> **TODO (Phase B)** — table of opcode, direction, payload layout, and meaning. The app's
> internal constants are a strong lead: strings such as `S_UPDATE_FIRMWARE_INFO`,
> `S_UPDATE_FIRMWARE_ALL`, `S_UPDATE_FIRMWARE_FORCE`, `A_UPDATE_FIRMWARE_PERCENT`,
> `A_UPDATE_FIRMWARE_SUCCESS` and `A_UPDATE_FIRMWARE_FAIL` are already visible in the dex,
> and the `S_` / `A_` prefixes look like a send/acknowledge naming scheme worth confirming.

## Telemetry

> **TODO (Phase B)** — the notification payloads: field offsets, widths, scaling factors,
> and units for speed, battery percentage, voltage, current, per-cell voltages,
> temperatures, odometer, and error codes.
>
> This section is the one that feeds [the BMS notes](../bms/README.md) — whatever the app
> displays about the pack is a view onto what the BMS reports, so decoding it constrains
> what the BMS must be sending upstream.

## Firmware update

> **TODO (Phase B)** — the OTA path: how a session starts, chunk size, acknowledgement and
> retry, how completion is signalled, and any version or model gating.
>
> Note the practical reality: the update *download* is dead because
> `api.exwayboard.com` no longer answers on HTTPS. The on-device transfer protocol is still
> worth documenting — it's the path by which a firmware image recovered from anywhere else
> could ever be applied.

## Related

- [UUID map](uuids.md)
- [Method](method.md)
- [BMS reverse engineering](../bms/README.md)
- [The archived app this was derived from](../../archive/README.md)

# Pairing an Exway Wave with Android

The board will not pair with the app you get by searching the Play Store today. You need
the original Exway app — see [the app archive](../archive/README.md), and install
[1.8.1](../archive/android/Exwayboard_1.8.1_vc38.apk) unless you have a reason not to.

## Before you start

- **Use the archived app, not ExSkate.** ExSkate (`com.exwaydd.android`) only supports R3
  remotes and third-generation hardware. It will not talk to this board.
- **Grant Location as well as Nearby devices.** The app targets SDK 32, but older archived
  builds target SDK ≤ 30 and lean on the legacy permission model, where Android gates BLE
  scanning behind location access. If the app never finds the board, an ungranted Location
  permission is the first thing to check.
- **Expect to power cycle a lot.** The procedure below is not superstition — each
  connection attempt genuinely needs a fresh boot on the board and a fresh start of the app.

## Procedure

For each connection attempt you have to ensure that you have power cycled the board and
restarted the app.

1. Press the power button 7 times fast. The back light will turn red and the circle lights
   will flash in clockwise manner.
2. Do any necessary firmware updates. If you cannot connect at this stage then this could
   signal a hardware problem.
3. Power cycle the board, but this time turn it on by holding the power button for 8
   seconds. You should see the backlight turn blue and the circle lights flash in an
   anti-clockwise pattern.
4. Hold the button on the remote for 5 seconds.
5. Go into the first option. Re-pair to connection 1.
6. The remote and board should now be connected.
7. Power cycle the board. Turn it on normally this time.
8. Now that the board is turned on normally, restart your phone app and connect. It should
   connect and give you all options.
9. After disconnecting you have to power cycle the board into normal boot before it will
   connect again.

## What the light patterns mean

| Boot method | Backlight | Circle lights | Mode |
| --- | --- | --- | --- |
| 7 fast presses | Red | Clockwise flash | Firmware update / service mode |
| Hold 8 seconds | Blue | Anti-clockwise flash | Pairing mode |
| Normal press | Normal | Normal | Normal operation — the only mode the app fully connects in |

> **TODO** — confirm the exact button-press timing tolerances, and whether the 7-press
> count is strict or a range. Also note what the board does if you overshoot.

## Firmware updates no longer work

Step 2 is worth a caveat. The app fetched firmware from `api.exwayboard.com` over HTTPS,
and **that host no longer answers on 443** (see the [archive notes](../archive/README.md)).
If the app offers you a firmware update it may fail at the download stage regardless of
what the board is doing. A failure there is not necessarily a hardware fault.

> **TODO** — record what the firmware update screen actually does now: does it error, hang,
> or report "up to date"? And what firmware version does this board report?

## Troubleshooting

> **TODO** — fill from experience. Specifically:
> - Which step this most often fails at, and what recovers it
> - Whether Bluetooth cache clearing / forgetting the device in Android settings helps
> - Whether a different archived app version behaves better on modern Android
> - Android version(s) this procedure has been confirmed working on

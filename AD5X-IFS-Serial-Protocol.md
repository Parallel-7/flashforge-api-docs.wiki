# AD5X IFS Serial Protocol

## Overview

The Intelligent Filament Station (IFS) on the AD5X talks to the main printer controller over a dedicated UART. This document describes the hardware interface and the complete command protocol. It covers IFS firmware 3.0.6 and 3.0.7.

## Hardware Interface

| Property | Value |
|----------|-------|
| Device | `/dev/ttyS4` |
| Baud Rate | 230400 |
| Data Bits | 8 |
| Parity | None |
| Stop Bits | 1 |
| Flow Control | None |

## Wire Conventions

**Opcode echo:** Every reply starts with `F<n> ok.` and repeats the request opcode. Match a reply to its request by this prefix. Discard a stale or unsolicited line instead of parsing it as the latest answer.

**Trailing space and `0xFF` byte:** The stock host sends a trailing space and a `0xFF` byte about 200 ms after every command. The IFS accepts commands with or without both on firmware 3.0.6 and 3.0.7. Do not send the `0xFF` byte. It adds a hard 200 ms delay per command.

## Command Reference

### F10 — Feed Filament

Feed filament from a slot toward the nozzle. The IFS reports the channel as `feeding`.

**Format:** `F10 C<slot> L<length> S<speed>`

| Parameter | Description |
|-----------|-------------|
| `C<slot>` | Slot number (1–4) |
| `L<length>` | Feed length in mm |
| `S<speed>` | Feed speed in mm/min |

**Example:** `F10 C2 L20 S600` → `F10 ok. FFS channel 2 feeding.`

The IFS sets FFS_state to 10, 21, 32, or 43 for slots 1 to 4. The state then changes as the feed advances. A status query right after the command can show 22 for slot 2.

**Replies:**

| Reply | Condition |
|-------|-----------|
| `F10 ok. FFS channel <n> feeding.` | The feed started |
| `F10 ok. FFS not ready.` | FFS_state is not 5 |
| `F10 ok. FFS channel not exist.` | The slot number is not 1–4 |
| `F10 ok. No channel selected.` | The command has no `C` parameter |

**Precondition, IFS 3.0.6:** FFS_state must equal 5. If it does not, the IFS refuses the command. A driver can use this refusal as a free precondition check.

**IFS 3.0.7:** F10 runs even when no channel is clamped. Do not rely on the refusal as a safety check.

**Host usage:** The FourToOne panel sends `F10 C<slot> L1000 S<speed>`. It clamps the slot with F24 first, then polls F13 field 3 until it equals 5. It waits 1 second between polls.

### F11 — Exit Filament

Move filament out of the station. This command is the reverse of F10. The IFS reports the channel as `exiting`.

**Format:** `F11 C<slot> L<length> S<speed>`

The parameters match F10. The IFS negates the length value, so the motor runs in reverse.

**Example:** `F11 C2 L20 S600` → `F11 ok. FFS channel 2 exiting.`

The IFS sets FFS_state to 14, 25, 36, or 47 for slots 1 to 4. The replies match the F10 set, with `exiting` in place of `feeding`.

**Note:** The IFS accepts only the `C`, `L`, and `S` parameters for F11. Do not send a color code.

**Load Operation Flow (host):**
1. Send `F11 C<slot> L<length> S<speed>`
2. Poll `F13` to monitor progress
3. If field 3 returns 0x7F → send `F15` to continue
4. Wait for field 3 = 5 (complete)
5. Check filament sensor
6. Send `F112` to stop the IFS motors

**Unload Operation Flow (host):**
1. Send `F11 C<slot> L<length> S<speed>`
2. Send `M400` (wait for motion buffer clear)
3. Poll `F13` to monitor progress
4. If field 3 returns 0x7F → send `F15` to continue
5. Wait for field 3 = 5 (complete)
6. Verify the slot bit is clear in F13 field 5 (silk_state)

### F112 — Halt Movement

Stop all IFS motor movement at once. The command also sets FFS_state to 5 (idle). It stops a feed or an exit in progress.

**Format:** `F112`

**Replies:**

| IFS firmware | Reply | Meaning |
|--------------|-------|---------|
| 3.0.6 | `F112 ok.` | The halt always runs |
| 3.0.7 | `F112 ok. yes.` | The halt ran, FFS_state is now 5 |
| 3.0.7 | `F112 ok. error.` | A driver error is pending, the halt did not run |

**The IFS error latch:**

The IFS keeps an internal error latch. No wire command can read, set, or clear it. The latch marks a motor driver error.

If a driver fails, the IFS stops all motors and resets both drivers. It sets FFS_state to 1 and sets the latch. The state machine then walks through states 1 to 4. At state 4, it reads the latch. If the latch is set, it sets FFS_state to 0x7F and clears the latch in the same step. This walk takes less than one second. The first visible sign is FFS_state 0x7F in the F13 reply. The latch is already clear at that point.

F15 stops the TMC motion and sets FFS_state to 5. It does not touch the latch.

Firmware 3.0.6 and 3.0.7 handle the latch in the same way. Only F112 differs. On 3.0.6, F112 always halts. On 3.0.7, F112 halts only when the latch is clear. If the latch is set, it replies `F112 ok. error.` and does not halt. The error routine has already stopped the motors.

If this happens, poll F13. If FFS_state is 0x7F, send F15. Send F112 again if needed.

The reply selection is not yet verified on hardware. Match the `F112 ok` prefix, not the full string. A driver that matches the exact 3.0.6 reply fails on 3.0.7.

**Usage:** The printer sends F112 when an error occurs during a load or an unload. The FourToOne panel also sends it from a debug button. This command does not finalize a load. It has no link to F13 field 3 = 5.

### F13 — Query IFS Status

Returns the complete IFS state. This is the primary polling command.

**Format:** `F13`

**Wire Reply:**
```
F13 ok. FFS_state: <d> silk_state: <d> chan: <d> ffs_channels_insert: <d> stall_state: <d> jinsi_GCONF: <8 hex digits> qiehuan_GCONF: <8 hex digits>
```

**Fields:**

| Field | Meaning |
|-------|---------|
| FFS_state | State machine state. See the status codes below |
| silk_state | Filament presence bitmask (bits 0–3 = slots 1–4) |
| chan | Active channel |
| ffs_channels_insert | Insert flag per channel |
| stall_state | Movement indication for the active channel |
| jinsi_GCONF | TMC GCONF register of the feed driver, 4 bytes hex |
| qiehuan_GCONF | TMC GCONF register of the switch driver, 4 bytes hex |

**Field Indexes:** Split the reply on spaces and colons to get numbered sections. Use this mapping:

| Section | Field |
|---------|-------|
| 3 | FFS_state |
| 5 | silk_state |
| 7 | chan |
| 9 | ffs_channels_insert |
| 11 | stall_state |

**FFS_state — Status Codes:**

| Code | Meaning |
|------|---------|
| 5 | Idle, or the last operation is complete |
| 0x7F (127) | The operation needs `F15` to continue |
| 0x7E (126) | Error state |

**silk_state — Filament Presence Bitmask:**

| Bit | Slot |
|-----|------|
| 0 | Slot 1 |
| 1 | Slot 2 |
| 2 | Slot 3 |
| 3 | Slot 4 |

**stall_state — Stall Detection:**

The value shows movement of the odometer roller. If the value stays 0 for the active channel during a print, a stall counter grows. After **200** consecutive reads with no movement, error E0109 fires and the print pauses.

**Polling Intervals:**

| State | Interval |
|-------|----------|
| Idle | 200 ms |
| Printing | 1000 ms |
| IFS offline | 1000 ms (with retry) |

**Special:** F13 bypasses the IFS online check. Send it even when the IFS status flag is false.

### F15 — Return to Idle

Force the IFS back to the idle state. The command stops the TMC motion and sets FFS_state to 5.

**Format:** `F15`

The IFS ignores any text after the opcode. The stock host sends `F15`, `F15 C`, and `F15 L1500 S<speed>` at different call sites. All three have the same effect.

**Recovery use:** Send F15 when F13 field 3 returns 0x7F. The IFS returns to idle. Then resend the command that failed (F11, F24, or F39).

### F19 — IFS Version/Probe (Heartbeat)

Query IFS firmware version and verify the module is alive.

**Format:** `F19`

**Response:** `ok ... version:<version_string>`

**Special Properties:**
- Bypasses IFS online check (like F13)
- Used after firmware update to verify new firmware is running
- Retried up to 3 times after firmware update

### F23 — Clear Channel Status

Reset the status of a specific IFS channel after a load/unload/change operation.

**Format:** `F23 C<slotId>`

| Parameter | Description |
|-----------|-------------|
| `C<slotId>` | Channel number (1–4) |

Typically called after load/unload operations, followed by `F39` (release channel).

### F24 — Clamp Channel

Clamp the filament of a slot. Send this command before a feed, an exit, or a slot change.

**Format:** `F24 C<slot>`

**Example:** `F24 C2` → `F24 ok. chan 2.` — FFS_state 7.

**Replies:**

| Reply | Condition |
|-------|-----------|
| `F24 ok. chan <n>.` | The clamp ran |
| `F24 ok. FFS channel not exist.` | The slot number is not 1–4 |
| `F24 ok. No channel selected.` | The command has no `C` parameter |

**Operation Flow:**
1. Send `F24 C<slot>`
2. Poll `F13` field 3:
   - 5 → complete, exit
   - 0x7F → send `F15 C`, re-send `F24 C<slot>`, reset retry counter
   - 0x7E → error, exit
   - Retry count > 20 → timeout, exit
3. Otherwise: increment retry, wait 1 s

### F37 — Enter Firmware Update Mode

Puts the IFS module into bootloader mode for firmware flashing.

**Format:** `F37`

**Firmware Update Sequence:**
1. Send `F37` to enter bootloader
2. Close serial port
3. Execute: `/usr/prog/PROGRAM/control/IFSCommand /usr/prog/PROGRAM/control/ifs.hex /dev/ttyS4`
4. Sleep 5 seconds
5. Reopen serial port
6. Send `F19` (up to 3 retries) to verify IFS is alive
7. Parse version from response

**Recovery:** If you send F37 by accident, run the IFS firmware update from the printer screen. The update restores normal operation.

### F39 — Release Channel

Release the clamp of a slot. The command also clears the insert flag of the channel.

**Format:** `F39 C<slot>`

**Example:** `F39 C2` → `F39 ok. FFS channel 2 release.` — FFS_state 23 for slot 2.

The IFS sets FFS_state to 12, 23, 34, or 45 for slots 1 to 4.

**Operation Flow:** Same poll flow as F24, with a maximum of **10** retries.

**Typical Sequence:**
```
F11 C<slot> L<length> S<speed>   → Load filament
[poll F13 until done]
F23 C<slot>                      → Clear channel status
F39 C<slot>                      → Release channel
[poll F13 until done]
```

### F44 — Query TMC DRV_STATUS

Query the TMC stepper motor driver status register from the IFS module. Diagnostic command shown in Status screen UI.

**Format:** `F44`

**Response:** `ok DRV_STATUS:<hex_value>`

Only sent when the IFS present flag is true. The firmware displays the raw hex value without parsing individual bits.

### F45 — Query TMC GSTAT

Query the TMC stepper motor general status register (GSTAT). Reports over-temperature, short-to-ground, and driver error flags.

**Format:** `F45`

**Response:** `ok GSTAT:<hex_value>`

Only sent when the IFS present flag is true. The firmware displays the raw hex value without parsing individual bits.

**Note on TMC registers:** DRV_STATUS and GSTAT are standard Trinamic TMC stepper driver registers (likely TMC2209 or similar). The IFS firmware returns the raw register values — refer to the [TMC2209 datasheet](https://www.trinamic.com/products/integrated-circuits/details/tmc2209-la/) for bit-level definitions of these registers.

## Command Summary

| Command | Purpose | Parameters | Polls F13 |
|---------|---------|------------|-----------|
| F10 | Feed filament (toward nozzle) | `C<slot> L<length> S<speed>` | Yes |
| F11 | Exit filament (reverse) | `C<slot> L<length> S<speed>` | Yes |
| F112 | Halt movement | (none) | No |
| F13 | Query IFS status | (none) | N/A |
| F15 | Return to idle | (none; extra text ignored) | No |
| F19 | IFS version/probe | (none) | No |
| F23 | Clear channel status | `C<slot>` (1–4) | No |
| F24 | Clamp channel | `C<slot>` | Yes (max 20) |
| F37 | Enter firmware update mode | (none) | No |
| F39 | Release channel | `C<slot>` | Yes (max 10) |
| F44 | TMC DRV_STATUS query | (none) | No |
| F45 | TMC GSTAT query | (none) | No |

## IFS Firmware Version Differences

| Topic | IFS 3.0.6 | IFS 3.0.7 |
|-------|-----------|-----------|
| F112 reply | `F112 ok.` | `F112 ok. yes.` or `F112 ok. error.` |
| F10 or F11 on an empty lane | Refused with `FFS not ready.` | Runs with no channel clamped |
| F19 version string | `version: 3.0.6` | `version: 3.0.7` |

Drivers that depend on the 3.0.6 refusal lose that safety net on 3.0.7. Check the lane state with F13 before you send F10 or F11.

## Error Codes

| Code | Description | Trigger |
|------|-------------|---------|
| E0100 | Channel 1 feeding timeout | Slot 1 load timeout |
| E0101 | Channel 2 feeding timeout | Slot 2 load timeout |
| E0102 | Channel 3 feeding timeout | Slot 3 load timeout |
| E0103 | Channel 4 feeding timeout | Slot 4 load timeout |
| E0104 | Channel 1 retracting timeout | Slot 1 unload timeout |
| E0105 | Channel 2 retracting timeout | Slot 2 unload timeout |
| E0106 | Channel 3 retracting timeout | Slot 3 unload timeout |
| E0107 | Channel 4 retracting timeout | Slot 4 unload timeout |
| E0108 | Failed to feed filament to extruder | Filament sensor timeout |
| E0109 | IFS odometer roller not moving | Stall count > 200 |
| E0114 | IFS homing error | `fourInOneLoadFristStep` returns 10 |

## Channel Change Sequence

The core filament swap routine (`changeChannel`) during multi-material printing:

1. `M400` — Wait for all moves to complete
2. Save current state (crash recovery)
3. `M114` — Get current position
4. Move nozzle to purge position
5. `doLoadAndUnload()` — Physical filament swap (unload old, load new via F11)
6. Calculate flush volume via `getFlushVol()`
7. Run `cleanFilamentBox()` 1–2 times (2× if flush volume > 400)
8. Set fan speed: `SET_FAN_SPEED FAN=fanM106 SPEED=<value>`
9. Move nozzle back to print position
10. `G92 E0` — Reset extruder position
11. `SDCARD_CLEAR_REFUELLING` — Clear refuelling flag

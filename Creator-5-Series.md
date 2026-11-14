# Creator 5 Series (Creator 5 / Creator 5 Pro)

The Creator 5 and Creator 5 Pro are **4-head CoreXY tool-changers** in the 5M/AD5X firmware family. Unlike every other modern FlashForge, the Creator 5 is **HTTP-only**. Its inbound services are the HTTP API on port 8898, the camera MJPEG server on 8080, and UDP discovery. It exposes **no legacy TCP command server on 8899**. There is no raw G-code / M-code passthrough.

## Overview

| Feature | Creator 5 | Creator 5 Pro |
|---------|-----------|---------------|
| HTTP API (8898) | Yes | Yes |
| TCP API (8899) | **No** | **No** |
| Discovery PID | 40 (`0x28`) | 41 (`0x29`) |
| Tool heads (extruders) | 4 | 4 |
| Material station (4-slot) | Yes | Yes |
| Built-in camera | Yes | Yes |
| Chamber LED (`lightControl_cmd`) | Yes | Yes |
| Heated chamber | **No** | **Yes** (set/read, API-controllable — see [Chamber Heater](#chamber-heater)) |
| Chamber fans / filtration | No | Yes. The printer controls them itself. **No API control** |
| `tvoc` field in `/detail` | Always `0` | Always `0` |
| Door sensors | **No** — `doorStatus` is not meaningful | **Yes** — front door + top lid |

> **TVOC:** the `/detail` `tvoc` field is always `0` on both models. The printer reports no air-quality reading over the API. Do not build a TVOC display on this field.
>
> **Door:** both models run the same two-sensor `doorStatus` logic. The field reports `"close"` only when both sensors read closed. The base Creator 5 ships no door sensors, so treat its value as not meaningful. The Pro sensors sit on the front door and the top lid.

> **Camera:** the MJPEG stream on port 8080 works on both models, but it cannot be started or stopped through the API — `streamCtrl_cmd` is a no-op across the whole series.

Both models share productType `0x5A02`; the **PID is the only reliable family discriminator** (see [Printer PIDs](Printer-PIDs)). Build volume reported by `/detail` `measure` is **256×256×256** (the `310x260x270` value seen in the update-checker JSON is stale — trust the on-device value).

> **Model identification:** each model runs its own firmware build. The printer holds no Pro/non-Pro switch at runtime. Use the PID (40 vs 41) or the `/detail` `model` string to tell the models apart. Every shared endpoint behaves the same on both models, except the chamber heater described below.

## Firmware Coverage

| Version | Model | Endpoint Reference |
|---------|-------|--------------------|
| 1.7.8 (base) | Creator 5 | `endpoints_creator5_1.9.2.yaml` |
| 1.9.2 | Creator 5 Pro | `endpoints_creator5_1.9.2.yaml` |
| 1.9.4 | Creator 5 / Creator 5 Pro | Same as 1.9.2 |
| 1.9.6 / 1.9.8 | Creator 5 / Creator 5 Pro | Same as 1.9.2 — verified against both binaries |
| 2.0.0 (third-party build) | Creator 5 / Creator 5 Pro | Same as 1.9.2, with the changes in [Firmware 2.0.0](#firmware-200-third-party-build) |

Architecture: MIPS32 LE (Ingenic), Klipper-based. Firmware is distributed via **VoxelShare only** (not sz3dp).

## Firmware 2.0.0 (Third-Party Build)

A third party built firmware 2.0.0 for FlashForge from the Creator 5 code base. The endpoints, field names and error codes are the same as in stock firmware. These items are different:

| Item | Stock firmware | Firmware 2.0.0 |
|------|----------------|----------------|
| HTTP API in cloud mode | Every request except `/notifyWanBind` returns `{code:-2,"Lan mode error"}` | Available. The normal serial number and check code check applies |
| Cloud in LAN-only mode | Off | Off |
| Check code | Shown on the network-mode screen | Made automatically if none exists (8 lowercase letters and digits). Shown on the network-mode screen |
| Discovery byte `0x90` | `0` = LAN-only mode, `1` = cloud mode | `1` only while the cloud session is connected |
| `/gcodeList` | `gcodeList` only | `gcodeList` and `gcodeListDetail` (see [HTTP REST API](HTTP-REST-API)) |
| Online firmware update check | On | Off until the user turns on "Online upgrade" |

With firmware 2.0.0, a client can use the HTTP API and the FlashForge cloud at the same time. "LAN-only mode" only turns the cloud off.

> **Note:** The firmware 2.0.0 behaviour is not yet verified on hardware.

## HTTP-Only Architecture

The Creator 5 runs the same HTTP API stack as the 5M/AD5X, but it is the **only modern model with no TCP control channel**:

- Inbound listeners are limited to **HTTP 8898**, **camera MJPEG 8080**, and **UDP discovery**. All other sockets are outbound (MQTT/HTTPS cloud).
- There is **no port 8899**, so any "TCP-first" connection flow fails. Clients must connect over HTTP only — see [Connection Model](#connection-model).
- Moonraker exists as a separate process but is **disabled by default**.

> **Content-Type quirk:** the firmware returns the misspelled header `appliation/json` (missing the `c`). Parse responses as JSON regardless of the header.

## Authentication & Discovery

Identical model to the rest of the 5M family (see [Authentication](Authentication) and [Discovery Protocol](Discovery-Protocol)):

- On stock firmware, every handler except `/notifyWanBind` gates on **LAN mode** (`{code:-2,"Lan mode error"}` if disabled). `/getThum` is also gated, although it needs no credentials. Firmware 2.0.0 has no LAN-mode gate (see [Firmware 2.0.0](#firmware-200-third-party-build)). The handler then validates `serialNumber` + `checkCode`. Credentials are sent on **every** request — there is no session token.
- Credential failures return precise codes: wrong serial number → `{code:1,"SN is different"}`; wrong check code → `{code:1,"Access code is different"}`; missing fields or a body that is not valid JSON → `{code:-1,"Parameters is error"}`. A field that is not a string counts as an empty string, so it gives `SN is different` or `Access code is different`.
- UDP discovery uses the standard 276-byte FlashForge packet with the PID at offset `0x88`, so the printer is discoverable without an IP scan.
- **The discovery datagram still advertises TCP port 8899.** The Creator 5 has no TCP service. Do not use that field to pick a transport. Use the HTTP port field (8898) and the model PID instead.

## HTTP Endpoints

For the full request/response schema see the endpoint YAML. Available endpoints:

| # | Endpoint | Method | Auth |
|---|----------|--------|------|
| 1 | `/checkCode` | POST | SN + checkCode |
| 2 | `/detail` | POST | SN + checkCode |
| 3 | `/product` | POST | SN + checkCode |
| 4 | `/uploadGcode` | POST (multipart) | SN + checkCode (headers) |
| 5 | `/control` | POST | SN + checkCode |
| 6 | `/gcodeList` | POST | SN + checkCode |
| 7 | `/gcodeThumb` | POST | SN + checkCode |
| 8 | `/printGcode` | POST | SN + checkCode |
| 9 | `/getThum` | GET | LAN-mode only |
| 10 | `/notifyWanBind` | POST | serialNumber only |

Unmatched paths return "page not found" (no catch-all handler).

> **On stock firmware, `/gcodeList` returns file names only** (firmware 2.0.0 adds `gcodeListDetail`) — no per-file metadata and no per-tool material data, unlike the AD5X. See [`/gcodeList` — File Names Only](#gcodelist--file-names-only).

## `/gcodeList` — File Names Only

The Creator 5 answers `/gcodeList` with a bare array of names:

```jsonc
{
  "code": 0,
  "message": "Success",
  "gcodeList": ["anchor knauf 3.3mf", "dark angels heraldry.3mf", "..."]
}
```

There is **no `gcodeListDetail`**. The AD5X is older hardware, but it returns `gcodeListDetail`. The detail includes `printingTime`, `totalFilamentWeight`, `useMatlStation`, and the `gcodeToolDatas[]` array. The `gcodeToolDatas[]` array describes each tool's material name and color. The Creator 5 returns none of it.

Live-confirmed on a Creator 5 Pro (firmware 1.9.x, 2026-08-05). It is the printer's behavior, not a parsing artifact. Every file on the list comes back as a name and nothing else. This includes files sliced for the Creator 5 with embedded thumbnails. Thumbnails are unaffected — those come from `/gcodeThumb`, keyed by file name, and work normally.

**Consequences for clients:**

| Want | Creator 5 | AD5X |
|------|-----------|------|
| File names | ✅ `/gcodeList` | ✅ `/gcodeList` |
| Print time / filament weight per file | ❌ not reported | ✅ `gcodeListDetail` |
| Per-tool material name + color per file | ❌ not reported | ✅ `gcodeToolDatas[]` |
| Thumbnail per file | ✅ `/gcodeThumb` | ✅ `/gcodeThumb` |
| Material Station slot contents | ✅ `/detail` → `matlStationInfo` | ✅ `/detail` → `matlStationInfo` |

**The printer does not say what a stored file needs.** The printer knows what is loaded in each slot (`/detail`), but it won't say which filaments a *file* uses. Material matching needs both halves. Do not synthesize the missing half. If you derive tools from the slot report or the file name, you create a mapping the printer never described. A client then sends that mapping to the printer as fact.

The file half must come from the client's own copy of the `.3mf`. The client reads the filaments from the `.3mf` and sends `materialMappings` with the print request. `/printGcode` applies mappings to **any** file on the printer, not only the most recent upload. So a client that still has the `.3mf` can map a file that is already on the printer. Without that copy, the client can't offer material matching for the file. See [Print Workflow](#print-workflow).

## `/control` Command Set

`/control` dispatches on the `payload.cmd` string. The Creator 5 firmware has a dispatch branch for **12 commands**. The 7 AD5X motion/material commands listed below are **absent**. An absent command is **silently ACKed** with `{code:0,"Success"}`. For this reason, a success response is **not proof** a command did anything.

### Accepted commands (12)

| `cmd` | Args | Notes |
|-------|------|-------|
| `temperatureCtl_cmd` | `platform, rightNozzle, leftNozzle, chamber, nozzles[4]` | Per-tool temps — see [Temperature Control](#temperature-control) |
| `printerCtl_cmd` | `zAxisCompensation` (float), `speed`, `chamberFan`, `coolingFan` | Partial update; sentinel `-200`. For `zAxisCompensation`, send `-100` to reset the offset to `0.0` |
| `lightControl_cmd` | `status: open/close` | Chamber LED |
| `circulateCtl_cmd` | `internal, external: open/close` | Accepted but **does not actuate any fan on either model**. On the Pro the printer drives its chamber fans itself. Read `chamberFanSpeed` in `/detail` if you need the state |
| `jobCtl_cmd` | `action: pause/continue/cancel` | Print job control |
| `stateCtrl_cmd` | `action` (e.g. `setClearPlatform`) | |
| `msConfig_cmd` | `{slot, mt, rgb}` | Slot **metadata only** — see note |
| `calibration_cmd` | leveling / vibration | Cloud/app-originated |
| `reName_cmd` | `name` | Cloud/app-originated |
| `streamCtrl_cmd` | camera open/close | Cloud/app-originated. **No-op across the whole Creator 5 series** — the stream is always served on :8080 and cannot be gated |
| `delayClose_cmd` | auto-shutdown + time | Cloud/app-originated |
| `userProfile_cmd` | account mgmt | Not printer control |

> **`msConfig_cmd`** wire keys are **`{slot, mt, rgb}`**. Do **not** send `materialName` / `materialColor` (those are the internal C++ parameter names, not wire keys). Unlike the AD5X there is **no `ms_cmd`** — the Creator 5 has no slot load/unload command.
>
> **`rgb` must carry the leading `#`.** Send one of the 24 palette strings from [Creator-5-Filament-Palette](Creator-5-Filament-Palette) exactly, for example `"#4CAAF8"`. The printer compares the whole string against its palette. It does not strip the `#`, and the comparison is exact. Lower-case hex does not match. A value that matches no palette entry still succeeds, and the printer stores color index 0 (`#FFFFFF`) instead. The same rule applies to `mt`: send a material name from the palette page exactly. The printer stores the palette index, not the text you send. Not yet verified on hardware.

### Absent commands (7) — silently no-op

`moveCtrl_cmd`, `homingCtrl_cmd`, `extrudeCtrl_cmd`, `ms_cmd`, `ipdMs_cmd`, `ipdMsConfig_cmd`, `errorCodeCtrl_cmd`.

These are the commands the AD5X firmware dispatches and the Creator 5 does not. None of the seven strings exists in the Creator 5 firmware at all.

This means **no axis home/jog/move, no manual extrude, no slot load/unload, and no error-clear command** over the API. These are a permanent limitation unless you root the printer and use Moonraker directly.

## Temperature Control

Send via `/control` with `temperatureCtl_cmd`. The body is `{ serialNumber, checkCode, payload: { cmd, args } }`.

```jsonc
{
  "cmd": "temperatureCtl_cmd",
  "args": {
    "platform":    60,                 // heated bed
    "rightNozzle": -200,               // legacy scalar — not used by the Creator 5
    "leftNozzle":  -200,               // legacy scalar — not used by the Creator 5
    "chamber":     -200,               // chamber heater (max 80 °C)
    "nozzles":     [220, -200, -200, -200]  // per-tool targets — the only path that drives the tools
  }
}
```

The Creator 5 drives its tool heads **only** through the `nozzles` array — one entry per head, in order (index 0 is the first head; the printer UI numbers the heads **T1–T4**). The `rightNozzle` / `leftNozzle` scalars are not used. The bed (`platform`) and `chamber` use their scalar fields.

### Sentinels

The "off" value differs between the scalar fields and the per-tool `nozzles` array:

| Field | No change | Off | Set target |
|-------|-----------|-----|------------|
| `platform`, `chamber` | `-200` | `-100` | target °C |
| each `nozzles[]` element | any negative value (`-200`, `-100`, …) | **`0`** | target °C |

> **To turn a tool head off, set its `nozzles[]` element to `0`** — not `-100`. The printer applies any negative value in the array as "no change". A tool that heats keeps its target. (`-100` turns off the scalar `platform` / `chamber` fields only.)

### Hard constraint

`nozzles` must be an array of **exactly 4 elements** or the per-tool block is ignored. Always send 4 entries, using `-200` for tools you are not changing — even on a bed- or chamber-only command.

Read back per-tool temperatures from `/detail` `nozzleTemps[4]` / `nozzleTargetTemps[4]` (current / target). The `rightTemp` / `leftTemp` scalars are legacy.

## Chamber Heater

Only the **Creator 5 Pro** has a heated chamber, and chamber heating is **verified working and API-controllable** on the Pro. The **base Creator 5 has no chamber heater at all**.

- **Creator 5 Pro:** set / clear the target with the `chamber` field of `temperatureCtl_cmd` — a target up to 80 °C to heat, `-100` to turn off, or `-200` to leave unchanged. Read the live temperature from `/detail` `chamberTemp` and the current target from `chamberTargetTemp`.
- **Base Creator 5:** no heater. `/detail` `chamberTemp` reports the sentinel **`-108`** (no sensor), and the `chamber` control field is silently ACKed with no effect.

### Pro chamber behavior details

- The rated chamber limit is **80 °C**. The API itself applies no limit. Send targets within the rated range. Behavior above 80 °C is not yet verified on hardware.
- When you set a chamber target, the printer also starts its chamber heat fan and chamber loop fan. When you clear the target, the printer stops both fans. You cannot control these fans yourself.
- When a print starts, the printer sets the chamber fans by material. If any tool uses ABS or ASA, it runs the chamber heat fan. Otherwise it runs the chamber circulation fan.
- After a pause, the printer resumes only when the chamber is back near its target. The resume window is about 3 °C below the target. A Pro with a hot chamber can hold a resume for several minutes.

## Print Workflow

**TLDR:** send a material mapping for every tool when you start a `.3mf` print. The recommended path has two steps: upload the file with `printNow: "false"`, then start it with `/printGcode` and `materialMappings`. You can also upload and start in one request, with `printNow: "true"` and a `materialMappings` header. **Never send mappings on an upload that doesn't start the print.**

A *material mapping* tells the printer which material-station slot feeds each tool in the file.

### Mapping rules

- **Mappings take effect only for `.3mf` files.** The printer reads each filament's slot from the slice information inside the `.3mf`. For a plain `.gcode` file, the printer ignores mappings.
- **Send a mapping for every tool, including single-tool prints.** Without a mapping, each tool prints from the slot that matches its slicer filament number (filament 1 → slot 1, filament 2 → slot 2, and so on). The printer uses whatever is loaded in that slot.
- Send a maximum of 4 mappings, one for each tool the plate uses.
- `/printGcode` accepts mappings in the JSON body. `/uploadGcode` accepts them as a Base64-encoded header. Both use the same 5-field element (see [`materialMappings[]` element](#materialmappings-element-5-fields--same-shape-as-the-ad5x)).

### Option A (recommended): upload, then start

1. Send `POST /uploadGcode` with `printNow: "false"`. Do not send a `materialMappings` header.
2. Send `POST /printGcode` with the file name and `materialMappings`.

Step 2 works for any file on the printer. You can also use it alone to start a file that you uploaded earlier.

### Option B: upload and start in one request

Send `POST /uploadGcode` with `printNow: "true"` and a `materialMappings` header. The printer stores the file and starts the print with those mappings.

> **Warning — do not send mappings on an upload that doesn't start the print.** The printer keeps upload mappings in memory until the next print ends. If an upload with `printNow: "false"` carries mappings, those mappings can apply to a later, unrelated print.

### Upload — `POST /uploadGcode`

`multipart/form-data`, field name `gcodeFile`, streamed. Accepts `.gcode` and `.3mf` (a `.3mf` is unzipped on-device to its embedded `.gcode`).

Request headers:

```
serialNumber, checkCode, fileSize, printNow, levelingBeforePrint,
flowCalibration, timeLapseVideo, useMatlStation, gcodeToolCnt,
materialMappings, Expect: 100-continue
```

- **Booleans are the strings `"true"` / `"false"`** (not `"1"` / `"0"`).
- `materialMappings` is a **Base64-encoded JSON array** of mapping elements. The format is the same as the AD5X upload header (see [AD5X Multi-Material Printing Workflow](AD5X-IFS-Material-Station#multi-material-printing-workflow)). The printer applies it only when the same upload starts the print (`printNow: "true"`). Send it only in that case.
- The printer ignores `useMatlStation` and `gcodeToolCnt`. They have no effect on the Creator 5. Clients can still send them for compatibility with the AD5X.
- There is **no `firstLayerInspection` header** (the field doesn't exist on the C5).

Files are saved to **`/usr/data/gcodes`**. Pre-flight gates: LAN mode (`{code:-2}`), a cache drop, then a busy check (`{code:2,"Printer is busy"}`).

### Start print — `POST /printGcode`

```jsonc
{
  "serialNumber": "...",
  "checkCode": "...",
  "fileName": "model.3mf",       // required
  "levelingBeforePrint": true,   // required
  "flowCalibration": false,      // always sent, default false
  "timeLapseVideo": false,       // always sent, default false
  "materialMappings": [ /* one element per tool, single-tool prints included */ ]
}
```

`/printGcode` does **not** read `useMatlStation`, `gcodeToolCnt`, or `firstLayerInspection`. The printer ignores these fields on the upload request too.

#### `materialMappings[]` element (5 fields — same shape as the AD5X)

```jsonc
{
  "toolId": 0,                    // slicer filament number minus 1, 0-based (0..3)
  "slotId": 1,                    // physical material slot, 1-based (1..4)
  "materialName": "PLA",
  "toolMaterialColor": "#2E54DD", // #RRGGBB
  "slotMaterialColor": "#2E54DD"  // #RRGGBB
}
```

**`toolId` is the slicer filament number minus 1.** Filament 1 is `toolId` 0, filament 2 is `toolId` 1, and so on. `toolId` is **not** the position in the list of filaments that the plate uses. For example, a plate that uses filaments 1 and 3 has the `toolId` values 0 and 2, not 0 and 1.

**`slotId` is 1-based (1–4).** Don't confuse it with the 0-based `toolId`.

Send a maximum of 4 mappings. Send one for every tool, also for a single-tool print (see [Mapping rules](#mapping-rules)).

`/printGcode` response codes: `0` = print started; `2` = `"Printer is Busy."` (the printer must be idle); `3` = `"File does not exist."`; `-1` = `fileName` or `levelingBeforePrint` missing or malformed.

### Job control

`POST /control` with `jobCtl_cmd` and `action` = `pause` / `continue` / `cancel`.

## `/detail` Schema Additions

The Creator 5 `/detail` is the AD5X schema plus these additions (full live example modeled in the endpoint YAML):

| Field | Description |
|-------|-------------|
| `nozzleTemps[4]` / `nozzleTargetTemps[4]` | Per-tool current / target temperatures (read these, not `rightTemp`/`leftTemp`) |
| `lidar` | First-layer scanner capability flag |
| `model` | Model name, e.g. `"Creator 5 Pro"` |
| `nozzleModel`, `name`, `macAddr`, `location` | Identity fields |
| `estimatedLeftWeight` / `estimatedRightWeight` | Filament weight estimates |
| `chamberFanSpeed` / `coolingFanSpeed` | Chamber fan and cooling fan speed states. Read-only |
| `zAxisCompensation` | Current Z-offset |

> **Print time fields:** `estimatedTime` (remaining, seconds) and `printDuration` (elapsed, seconds) are part of the standard `/detail` schema, not Creator 5 additions. Their semantics and correct ETA derivation are documented in [HTTP REST API > Print Time Fields](HTTP-REST-API#print-time-fields-estimatedtime-and-printduration).
>
> **Print progress:** `printProgress` is the fraction of the file that the printer has read, by byte position. It is not a time estimate or a layer count. The printer reports no per-tool filament usage.

`matlStationInfo.slotInfos[]` = `{ slotId (1-based), materialName, materialColor (#RRGGBB), hasFilament }`; `currentSlot` / `currentLoadSlot` use **0 = idle** (real slots are 1–4); `slotCnt = 4`.

> **`hasMatlStation` is AD5X-only.** The raw firmware `hasMatlStation` field is **omitted on the Creator 5 Pro** even when the 4-slot station is present. Derive material-station capability from `slotCnt` / `slotInfos`, **never** from `hasMatlStation`.
>
> The `/product` capability flags (`chamberTempCtrlState`, `lightCtrlState`, `internalFanCtrlState` / `externalFanCtrlState`) are **fixed values, not hardware readings**. Both models return the same set: `nozzleTempCtrlState=1`, `chamberTempCtrlState=1`, `platformTempCtrlState=1`, `lightCtrlState=1`, `internalFanCtrlState=0`, `externalFanCtrlState=0`. Decide features from the model/PID, never from these flags.
>
> **`/detail` fan fields are fixed too.** `internalFanStatus` and `externalFanStatus` always report `"close"` on both models. Treat them as unused.
>
> **`doorStatus` comes from two sensors.** The field reports `"close"` only when both door sensors read closed. If either reads open, the field reports `"open"`. Both models use the same logic. The base Creator 5 ships no door sensors, so treat its value as not meaningful.
>
> When `errorCode` is `E0162`, `E0163`, or `E0164`, `/detail` reports `status` as `"error"`.

> **Active toolhead has no confirmed HTTP signal.** The firmware tracks the active extruder internally, but it is not exposed in `/detail` and no `/control` command selects a tool. `matlStationInfo.currentSlot` is an *unconfirmed* candidate proxy — label any UI built on it as "derived," not authoritative.

## Connection Model

Because there is no TCP 8899, the Creator 5 breaks any TCP-first connection flow. Clients must use an HTTP-only path:

- The `@ghosttypes/ff-api` `FiveMClient` auto-enables `httpOnly` mode for Creator 5 PIDs; `initControl` skips the TCP control channel.
- FlashForgeUI routes Creator 5 PIDs through an HTTP-only short-circuit and never prompts for a LAN/TCP password.
- HTTP-only models can **never** use legacy mode — any per-printer transport flag must be gated by an `isHttpOnlyModel()` check.

## Filament Palette

The Creator 5 has its **own** 24-color palette and 21-material list, firmware-confirmed and **different** from the AD5X palette — do not reuse the AD5X swatch values. See **[Creator 5 Filament Palette](Creator-5-Filament-Palette)** for the full tables.

## See Also

- [Creator 5 Filament Palette](Creator-5-Filament-Palette) — 24-color palette + 21-material list
- [Creator 5 VDS Drying Box](Creator-5-VDS-Drying-Box) — serial accessory behind the printer
- [Printer PIDs](Printer-PIDs) — PID 40 / 41 model identification
- [HTTP REST API](HTTP-REST-API) — shared endpoint reference
- [Capability Matrix](Capability-Matrix) — cross-model feature support
- [AD5X](AD5X) — closest relative (material station, but TCP + load/unload)

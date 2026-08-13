# Capability Matrix

This document maps API support across FlashForge printer families. It shows which endpoints, commands, and features each model provides.

## Printer Family Overview

| Family | Firmware Focus | Primary API | Auth Model |
|--------|----------------|-------------|------------|
| Adventurer 5M / 5M Pro | 3.2.7 | HTTP 8898 + TCP 8899 | CheckCode |
| AD5X | 1.1.7, 1.2.1 | HTTP 8898 + TCP 8899 + IFS | CheckCode |
| Creator 5 / 5 Pro | 1.7.8 / 1.9.2 | HTTP 8898 only (no TCP) + material station | CheckCode |
| Adventurer 3 Series | 2023 lineage | TCP 8899 | None |
| Adventurer 4 Series | Pro: 1.2.1, Lite: 2.0.5 | TCP 8899 | None |

## API Protocol Support

| Feature | A3 Series | A4 Series | 5M | 5M Pro | AD5X |
|---------|-----------|--------|-----|--------|------|
| HTTP REST API (8898) | No | No | Yes | Yes | Yes |
| TCP Protocol (8899) | Yes | Yes | Yes | Yes | Yes |
| Authentication | None | None | CheckCode | CheckCode | CheckCode |
| UDP Discovery (Modern) | No | No | Yes | Yes | Yes |
| UDP Discovery (Legacy) | Yes | Yes | Yes | Yes | Yes |

## HTTP API Endpoints

| Endpoint | A3 Series | A4 Series | 5M | 5M Pro | AD5X |
|----------|-----------|--------|-----|--------|------|
| `/detail` | - | - | Yes | Yes | Yes |
| `/product` | - | - | Yes | Yes | Yes |
| `/control` | - | - | Yes | Yes | Yes |
| `/gcodeList` | - | - | Yes | Yes | Yes (extended) |
| `/gcodeThumb` | - | - | Yes | Yes | Yes |
| `/printGcode` | - | - | Yes | Yes | Yes |
| `/uploadGcode` | - | - | Yes | Yes | Yes |
| `/checkCode` | - | - | Yes | Yes | Yes |

"Yes (extended)" on `/gcodeList` means the response adds `gcodeListDetail` — per-file metadata including the per-tool material data (`gcodeToolDatas[]`). **The AD5X is the only model that returns it.** The 5M / 5M Pro return file names only, and so does the newer Creator 5 series (see [below](#creator-5--5-pro-http-only)).

## HTTP Control Commands

| Command | A3 Series | A4 Series | 5M | 5M Pro | AD5X |
|---------|-----------|--------|-----|--------|------|
| `lightControl_cmd` | - | - | Yes* | Yes | Yes* |
| `jobCtl_cmd` | - | - | Yes | Yes | Yes |
| `printerCtl_cmd` | - | - | Yes | Yes | Yes |
| `circulateCtl_cmd` | - | - | No | Yes | No |
| `streamCtrl_cmd` | - | - | No | Yes | No |
| `stateCtrl_cmd` | - | - | Yes | Yes | Yes |
| `temperatureCtl_cmd` | - | - | Yes | Yes | Yes |
| `reName_cmd` | - | - | Yes | Yes | Yes |
| `delayClose_cmd` | - | - | Yes | Yes | Yes |
| `calibration_cmd` | - | - | Yes | Yes | Yes |

*Works even if `lightCtrlState` reports 0 (aftermarket LEDs)

## AD5X Extended Commands

| Command | 5M | 5M Pro | AD5X |
|---------|-----|--------|------|
| `msConfig_cmd` | No | No | Yes |
| `ms_cmd` | No | No | Yes |
| `moveCtrl_cmd` | No | No | Yes |
| `extrudeCtrl_cmd` | No | No | Yes |
| `homingCtrl_cmd` | No | No | Yes |
| `errorCodeCtrl_cmd` | No | No | Yes |

## TCP Commands

### Session Control

| Command | A3 Series | A4 Series | 5M Series | AD5X |
|---------|-----------|--------|-----------|------|
| M601 (Connect) | Yes | Yes | Yes | Yes |
| M602 (Disconnect) | Yes | Yes | Yes | Yes |

### Information Queries

| Command | A3 Series | A4 Series | 5M Series | AD5X |
|---------|-----------|--------|-----------|------|
| M115 (Printer Info) | Yes | Yes | Yes | Yes |
| M27 (Print Status) | Yes | Yes | Yes | Yes |
| M105 (Temperatures) | Yes | Yes | Yes | Yes |
| M119 (Endstop Status) | Yes | Yes | Yes | Yes |
| M114 (Position) | Yes | Yes | Yes | Yes |
| M661 (File List) | Yes | Yes | Yes | Yes |
| M662 (Thumbnail) | Yes | Yes | Yes | Yes |

### Job Control

| Command | A3 Series | A4 Series | 5M Series | AD5X |
|---------|-----------|--------|-----------|------|
| M23 (Start Print) | Yes | Yes | Yes | Yes |
| M24 (Resume) | Yes | Yes | Yes | Yes |
| M25 (Pause) | Yes | Yes | Yes | Yes |
| M26 (Stop) | Yes | Yes | Yes | Yes |

### Motion

| Command | A3 Series | A4 Series | 5M Series | AD5X |
|---------|-----------|--------|-----------|------|
| G1 (Linear Move) | Yes | Yes | Yes | Yes |
| G28 (Home) | Yes | Yes | Yes | Yes |
| G90 (Absolute) | Yes | Yes | Yes | Yes |
| G91 (Relative) | Yes | Yes | Yes | Yes |
| G92 (Set Position) | Yes | Yes | Yes | Yes |

### Temperature

| Command | A3 Series | A4 Series | 5M Series | AD5X |
|---------|-----------|--------|-----------|------|
| M104 (Nozzle Temp) | Yes | Yes | Yes | Yes |
| M140 (Bed Temp) | Yes | Yes | Yes | Yes |

### Fan Control

| Command | A3 Series | A4 Series | 5M Series | AD5X |
|---------|-----------|--------|-----------|------|
| M106 (Fan On) | On/Off | On/Off | Variable | Variable |
| M107 (Fan Off) | Yes | Yes | Yes | Yes |

### LED Control

| Command | A3 Series | A4 Series | 5M Series | AD5X |
|---------|-----------|--------|-----------|------|
| M146 (RGB) | Yes | Yes | Yes | Yes |
| M144/145 (On/Off) | Yes* | Yes* | Yes* | Yes* |

*Avoid frequent use - writes to EEPROM

### Safety

| Command | A3 Series | A4 Series | 5M Series | AD5X |
|---------|-----------|--------|-----------|------|
| M112 (Emergency Stop) | Yes | Yes | Yes | Yes |

### File Upload

| Command | A3 Series | A4 Series | 5M Series | AD5X |
|---------|-----------|--------|-----------|------|
| M28 (Start Upload) | Yes | Yes | Yes* | Yes* |
| M29 (End Upload) | Yes | Yes | Yes* | Yes* |

*HTTP `/uploadGcode` preferred for modern printers

## Hardware Features

| Feature | A3 Series | A4 Series | 5M | 5M Pro | AD5X |
|---------|-----------|--------|-----|--------|------|
| Built-in Camera | Optional | Optional | No | Yes | No |
| Camera Port (8080) | Yes | Yes | No | Yes | No |
| Factory LEDs | Model-dependent | Model-dependent | No | Yes | No |
| Air Filtration | No | No | No | Yes | No |
| TVOC Sensor | No | No | No | Yes | No |
| Material Station (IFS) | No | No | No | No | Yes (4 slots) |
| Aftermarket Camera | Yes | Yes | Yes | Yes | Yes |
| Aftermarket LEDs | Yes | Yes | Yes | Yes | Yes |

## Discovery Protocol

| Feature | A3 Series | A4 Series | 5M Series | AD5X |
|---------|-----------|--------|-----------|------|
| Modern Discovery (276+ bytes) | No | No | Yes | Yes |
| Legacy Discovery (140 bytes) | Yes | Yes | Yes | Yes |
| Serial Number in Discovery | No | No | Yes | Yes |

## Detail Response Fields

### Standard Fields (All Modern Printers)

| Field | 5M | 5M Pro | AD5X |
|-------|-----|--------|------|
| status | Yes | Yes | Yes |
| printProgress | Yes | Yes | Yes |
| estimatedTime | Yes | Yes | Yes |
| printDuration | Yes | Yes | Yes |
| temperatures | Yes | Yes | Yes |
| firmwareVersion | Yes | Yes | Yes |
| lightStatus | Yes | Yes | Yes |

> `estimatedTime` (remaining) and `printDuration` (elapsed) are supported on all three families. Their semantics and ETA derivation are documented in [HTTP REST API > Print Time Fields](HTTP-REST-API#print-time-fields-estimatedtime-and-printduration).

### 5M Pro Exclusive Fields

| Field | Description |
|-------|-------------|
| tvoc | Total Volatile Organic Compounds level |
| internalFanStatus | Internal circulation fan state |
| externalFanStatus | External exhaust fan state |
| cameraStreamUrl | Camera stream URL |

### AD5X Exclusive Fields

| Field | Description |
|-------|-------------|
| hasMatlStation | Material station present flag |
| matlStationInfo | Material station status object |

## State Reporting

| Feature | A3 Series | A4 Series | 5M Series | AD5X |
|---------|-----------|--------|-----------|------|
| HTTP `/detail` status | No | No | Yes | Yes |
| TCP M27 status | Yes | Yes | Yes | Yes |
| TCP M119 status | Yes | Yes | Yes | Yes |

## Print Job Options

### /uploadGcode and /printGcode Parameters

| Parameter | 5M | 5M Pro | AD5X |
|-----------|-----|--------|------|
| levelingBeforePrint | Yes | Yes | Yes |
| flowCalibration | No | No | Yes |
| useMatlStation | No | No | Yes |
| gcodeToolCnt | No | No | Yes |
| materialMappings | No | No | Yes |
| firstLayerInspection | No | No | Yes* |
| timeLapseVideo | No | No | Yes* |

*Firmware dependent

## Creator 5 / 5 Pro (HTTP-Only)

The Creator 5 series is a 4-head CoreXY tool-changer. It does **not** fit the columns above. It includes **no TCP command server (8899)** and uses a distinct `/control` command set, so this wiki documents it separately. See **[Creator 5 Series](Creator-5-Series)** for full detail.

### Protocol Support

| Feature | Creator 5 | Creator 5 Pro |
|---------|-----------|---------------|
| HTTP REST API (8898) | Yes | Yes |
| TCP Protocol (8899) | **No** | **No** |
| Camera MJPEG (8080) | Yes | Yes |
| UDP Discovery (Modern) | Yes | Yes |
| Authentication | CheckCode | CheckCode |

### HTTP `/control` Commands

The firmware implements **12** commands. The **7** AD5X motion/material commands are **absent**. The printer silently ACKs an absent command with `{code:0}`, which is not a real success.

| Command | Creator 5 | Notes |
|---------|-----------|-------|
| `temperatureCtl_cmd` | Yes | Per-tool via `nozzles[4]` (set a tool to `0` to turn it off); `rightNozzle`/`leftNozzle` not used |
| `printerCtl_cmd` | Yes | speed / fans / z-offset |
| `lightControl_cmd` | Yes | chamber LED |
| `circulateCtl_cmd` | Yes* | filtration fans (Pro; present but **NOT API-controllable**) |
| `jobCtl_cmd` | Yes | pause / continue / cancel |
| `stateCtrl_cmd` | Yes | |
| `msConfig_cmd` | Yes | slot **metadata only** (`{slot, mt, rgb}`) |
| `calibration_cmd` / `reName_cmd` / `streamCtrl_cmd`† / `delayClose_cmd` / `userProfile_cmd` | Yes | cloud/app-originated |
| `ms_cmd` (load/unload) | **No** | no slot load/unload command |
| `ipdMs_cmd` / `ipdMsConfig_cmd` | **No** | AD5X independent-material commands |
| `moveCtrl_cmd` / `homingCtrl_cmd` / `extrudeCtrl_cmd` | **No** | no axis jog/home/extrude |
| `errorCodeCtrl_cmd` | **No** | no error-clear command |

*Accepted and ACKed, but does not actuate the filtration fans on the Pro. The base Creator 5 includes no filtration hardware at all. (TVOC is read-only, Pro only.)
†`streamCtrl_cmd` is accepted but is a **no-op across the whole Creator 5 series**. The MJPEG stream is always served on :8080. The API cannot start or stop it.

### Hardware Features

| Feature | Creator 5 | Creator 5 Pro |
|---------|-----------|---------------|
| Tool heads (extruders) | 4 | 4 |
| Material Station (4-slot) | Yes | Yes |
| Built-in Camera | Yes | Yes |
| Heated Chamber (reading) | No | Yes |
| Heated Chamber (control) | No | Yes (max 80 °C, controllable) |
| Air Filtration | No | Yes (present, not API-controllable) |
| TVOC Sensor | No | Yes (read-only) |
| Door Sensor | No (cosmetic) | Yes |

### File Listing & Material Matching

| Capability | Creator 5 / 5 Pro | AD5X |
|------------|-------------------|------|
| `/gcodeList` returns file names | Yes | Yes |
| `gcodeListDetail` (per-file metadata) | **No** | Yes |
| Per-tool material data (`gcodeToolDatas[]`) | **No** | Yes |
| Per-file thumbnail (`/gcodeThumb`) | Yes | Yes |
| Material Station slot contents (`/detail`) | Yes | Yes |
| Material matching for a file **already on the printer** | **Not possible** | Yes |
| Material matching **at upload** (client parses the 3mf) | Yes | Yes |

The Creator 5 reports **file names only**. It omits print time, filament weight, and per-tool materials. The older AD5X returns a full `gcodeListDetail` instead. Live-confirmed on a Creator 5 Pro (2026-08-05).

Matching a file already on the printer needs both halves: what the file requires and what the slots hold. The Creator 5 reports the second but not the first, so the dialog cannot be offered. Do not reconstruct the missing half from the slot report or the file name — that sends the printer a mapping it never described. See [Creator 5 Series → `/gcodeList`](Creator-5-Series#gcodelist--file-names-only).

### Print Job Parameters

| Parameter | Where sent | Notes |
|-----------|------------|-------|
| levelingBeforePrint | upload + print | required on `/printGcode` |
| flowCalibration | upload + print | |
| timeLapseVideo | upload + print | |
| useMatlStation | **upload only** | string `"true"`/`"false"` |
| gcodeToolCnt | **upload only** | tool count (≥1) |
| materialMappings | **`/printGcode` only** | 5-field shape (same as AD5X); omit for single-tool |
| firstLayerInspection | — | not supported on Creator 5 |

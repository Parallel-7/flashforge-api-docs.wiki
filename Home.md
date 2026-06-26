# FlashForge API Documentation

Welcome to the unofficial FlashForge API documentation wiki. This repository serves as a comprehensive, technically focused resource for interfacing with FlashForge 3D printers over the network.

The documentation covers the internal networking protocols, HTTP REST APIs, TCP fallback mechanisms, M-Code extensions, and hardware states used by modern FlashForge printers, with a particular focus on the Adventurer 5M series and AD5X models.

## What's Documented Here

### Core Networking & Protocols

* **[Discovery & Identification](Discovery-Protocol)**: How to detect FlashForge printers on the local network via UDP broadcasts.
* **[Authentication](Authentication)**: The JSON-based authentication mechanism required to interact with the HTTP API.
* **[HTTP REST API](HTTP-REST-API)**: The primary mechanism for monitoring printer status, controlling operations, and managing files (Port 8898).
* **[TCP Protocol](TCP-Protocol)**: The lower-level socket protocol (Port 8899) used for direct motion control, homing sequences, and legacy support.

### Printer Models & Capabilities

* **[Adventurer 5M Series](Adventurer-5M-Series)**: Architectural overview and HTTP/TCP API implementation details specific to the AD5M hardware.
* **[Adventurer 5M Pro Features](Adventurer-5M-Pro-Features)**: Additional commands and state fields unique to the Pro model (e.g., camera control, air filtration, TVOC sensors).
* **[AD5X Integration](AD5X)**: Details regarding the Adventurer 5X model and its extended API commands.
* **[AD5X IFS Material Station](AD5X-IFS-Material-Station)**: Complete integration guide for the Intelligent Filament Station, outlining multi-material command structures and state monitoring.
* **[Creator 5 Series](Creator-5-Series)**: The 4-head CoreXY tool-changer (Creator 5 / 5 Pro). HTTP-only (no TCP), per-tool temperatures, material station, and a distinct command surface.
  * **[Creator 5 Filament Palette](Creator-5-Filament-Palette)**: The Creator 5's own 24-color palette and 21-material list (distinct from the AD5X).
* **[Adventurer 3 Series](Adventurer-3-Series)**: Legacy TCP-only protocol and communication references.
* **[Adventurer 4 Series](Adventurer-4-Series)**: TCP-only protocol reference for the A4 Pro and A4 Lite.

### Command References

* **[M-Code Reference](M-Code-Reference)**: FlashForge-specific M-Code extensions used within TCP payloads and G-code files.
* **[G-Code Reference](G‐Code-Reference)**: Information on standard and extended G-code commands supported by the firmware.

### State & Error Management

* **[State Machines](State-Machines)**: Detailed breakdowns of the internal state machine (Printer Status, Print Status, Error Status) indicating how the printer transitions between operations.
* **[Capability Matrix](Capability-Matrix)**: Feature and command support matrix across all printer families.
* **[Error Codes](Error-Codes)**: Exhaustive lists of HTTP API errors, TCP communication errors, and IFS failure states, coupled with standard software recovery strategies.

### Advanced / Hardware

* **[AD5X Root Access](AD5X-Root-Access)**: Root SSH and ADB access via USB firmware update mechanism.
* **[AD5X Maintenance Console](AD5X-Maintenance-Console)**: Hidden touchscreen maintenance UI with debug, calibration, and test functions.
* **[5M Maintenance Console](Adventurer-5M-Maintenance-Console)**: Hidden maintenance UI for 5M/5M Pro series.
* **[AD5X IFS Serial Protocol](AD5X-IFS-Serial-Protocol)**: Raw UART protocol for the Intelligent Filament Station.
* **[AD5X Platform Notes](AD5X-Platform-Notes)**: Hardware, SoC, kernel modules, and filesystem analysis.

## Getting Started

If you are developing integrations or custom control software, the typical entry point is the **[Discovery Protocol](Discovery-Protocol)** to locate devices, followed by **[Authentication](Authentication)** to establish a secure session with the **[HTTP REST API](HTTP-REST-API)**.

For direct control of physical hardware (such as custom homing or manual extrusion), refer to the **[TCP Protocol](TCP-Protocol)** after ensuring no active print job is running.

---
*Note: This documentation focuses strictly on API, protocol, and command-level interactions. End-user troubleshooting or physical maintenance is outside the scope of this wiki.*

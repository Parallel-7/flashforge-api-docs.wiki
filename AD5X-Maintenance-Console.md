# AD5X Maintenance Console

> **Note:** These features are accessible ONLY via the printer's touchscreen UI, not through any network API.

## Access

| Method | Path |
|--------|------|
| Primary | Settings > Long press printer name (top left corner) |
| Entry Point | `MachineInfo::slot_debug()` → opens `MoreInfo` dialog |
| Secondary (Waster) | Status screen > Long press "Waster" label → `PositonEndStopCalib` |
| Secondary (Cutter) | Status screen > Long press "Cutter" label → `SetCutOffset` |

## Tab Layout

The `MoreInfo` dialog has **105 Qt slots** organized across 5 tabs:

| Tab | Purpose | Key Functions |
|-----|---------|---------------|
| **Debug** | Hardware I/O testing | LED on/off, fan toggles (chamber, extruder, PCB, filter, level pin), servo angle control |
| **Manual** | Direct G-code entry | Keypad (0–9, G/M/E/F/S/T/X/Y/Z, decimal, negative), emergency stop (M112) |
| **Test** | Stress testing | XY motion pattern (square loop), Z motion pattern (5↔200mm), thermal cycling (bed/nozzle) |
| **Shaper** | Input shaper calibration | X-axis, Y-axis, or combined XY calibration |
| **TOOL** | Calibration tools | PID autotuning (bed/nozzle), probe calibration, Z-offset adjustment, heater idle timeout |

## Internal G-Code Reference

### Fan Commands

| Fan | G-Code |
|-----|--------|
| Chamber | `SET_FAN_SPEED FAN=chamber_fan SPEED=[0\|1]` |
| Extruder (part cooling) | `M106 S[0\|255] T0` |
| Internal filter | `SET_FAN_SPEED FAN=internal_fan SPEED=[0\|1]` |
| External filter | `SET_FAN_SPEED FAN=external_fan SPEED=[0\|1]` |
| PCB | `SET_FAN_SPEED FAN=pcb_fan SPEED=[0\|1]` |
| Level pin | `SET_FAN_SPEED FAN=level_pin SPEED=[0\|1]` |

### LED Commands

| Action | G-Code |
|--------|--------|
| LED off | `SET_LED LED=chamber_led WHITE=0` |
| LED on | `SET_LED LED=chamber_led WHITE=1` |

### Servo Commands

| Action | G-Code |
|--------|--------|
| Set angle | `SET_SERVO SERVO=my_servo ANGLE=<value>` |

### Motion / Test Commands

| Action | G-Code |
|--------|--------|
| Home | `G28` |
| XY test pattern | `G1 X220 Y220 F<rate>` → `G1 X220 Y0` → `G1 X0 Y0` → `G1 X0 Y220` (looped) |
| Z test pattern | `G1 Z5 F<value>` → `G1 Z200 F<value>` (looped) |
| Wait for completion | `M400` |
| Get position | `M114` |

### Shaper Calibration

| Action | G-Code |
|--------|--------|
| Calibrate X | `SHAPER_CALIBRATE AXIS=X` |
| Calibrate Y | `SHAPER_CALIBRATE AXIS=Y` |
| Calibrate XY | `SHAPER_CALIBRATE` |
| Apply shaper | `SET_INPUT_SHAPER <params>` |

### PID and Probe Commands

| Action | G-Code |
|--------|--------|
| PID calibrate bed | `PID_CALIBRATE HEATER=heater_bed TARGET=60` |
| Probe calibrate | `PROBE_CALIBRATE` |
| Apply Z offset | `Z_OFFSET_APPLY_PROBE` |
| Set gcode offset | `SET_GCODE_OFFSET Z=<value> MOVE=1` |

### Temperature Test Commands

| Action | G-Code |
|--------|--------|
| Bed heat | `M140 S<target>` |
| Bed off | `M140 S0` |
| Nozzle heat | `M104 S<target> T0` |
| Nozzle off | `M104 S0 T0` |
| Set idle timeout | `SET_IDLE_TIMEOUT TIMEOUT=<seconds>` |

### Config Commands

| Action | G-Code |
|--------|--------|
| Save config | `SAVE_CONFIG` |
| Emergency stop | `M112` |

## UART7 H-Command Protocol (Weight Sensor)

The AD5X has a dedicated weight sensor MCU connected via `/dev/ttyS7`. This firmware is factory-programmed and not included in OTA packages.

**Transport:** 5 attempts, 200ms delay between retries, 1 second read timeout.

| Command | Function |
|---------|----------|
| `H1` | Initialize/clear leveling sensor state |
| `H7` | Query weight value (field 4 = integer weight reading) |
| `H2 S500` | High-precision calibration mode (500ms integration) |
| `H3 S200` | Medium-precision calibration (200ms) |
| `H3 S100` | Fast calibration mode (100ms) |

**H7 Response:** Space-separated fields; field index 4 contains the weight/sensor value as integer. Validation: `abs(value) < 31` → success.

## Config Backup/Restore

The maintenance console can backup/restore config files to USB media:

**Backup** (`on_getCfg_clicked`):
- `printer.cfg` → USB
- `printer.base.cfg` → USB
- `levelPrint.cfg` → USB

**Restore** (`on_putCfg_clicked`):
- USB → `printer.cfg`
- USB → `printer.base.cfg`

## Additional Dialogs

| Dialog | Purpose |
|--------|---------|
| `WeightAdjust` | Bed weight sensor calibration via UART7 H-commands |
| `FanAdjust` | Fan calibration and testing |
| `PositonEndStopCalib` | Endstop offset calibration (via long press Waster on Status screen) |
| `SetCutOffset` | Cutter offset calibration (via long press Cutter on Status screen) |
| `FourToOne` | IFS material station calibration |

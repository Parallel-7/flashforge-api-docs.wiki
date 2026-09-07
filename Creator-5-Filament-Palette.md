# Creator 5 Filament Palette

The Creator 5 / 5 Pro ships with its **own** 24-color filament palette and a 21-material list, which differs from the AD5X. This page documents those values. Clients use them to map user-entered colors and materials to the printer's known set. One example is the [`msConfig_cmd`](Creator-5-Series#control-command-set) slot-metadata command.

> **The Creator 5 does _not_ reuse the AD5X palette.** The hue progression is the same position-for-position, but almost every swatch differs by a few RGB units (e.g. AD5X "Blue" `#45A8F9` vs Creator 5 "Blue" `#4CAAF8`). If you match a Creator 5 color against the AD5X palette, the result will be slightly wrong. Use the values below.

## 24-Color Palette 


| # | Name | Creator 5 hex | AD5X hex | Differs |
|--:|------|---------------|----------|:-------:|
| 1 | White | `#FFFFFF` | `#FFFFFF` | — |
| 2 | Yellow | `#FFF245` | `#FEF043` | ● |
| 3 | Light Green | `#DEF578` | `#DCF478` | ● |
| 4 | Green | `#21CC3D` | `#0ACC38` | ● |
| 5 | Dark Green | `#167A4B` | `#067749` | ● |
| 6 | Teal | `#156682` | `#0C6283` | ● |
| 7 | Cyan | `#24E4A0` | `#0DE2A0` | ● |
| 8 | Light Blue | `#7BD9F0` | `#75D9F3` | ● |
| 9 | Blue | `#4CAAF8` | `#45A8F9` | ● |
| 10 | Dark Blue | `#2E54DD` | `#2750E0` | ● |
| 11 | Purple | `#48358C` | `#46328E` | ● |
| 12 | Violet | `#A341F7` | `#A03CF7` | ● |
| 13 | Magenta | `#F435F6` | `#F330F9` | ● |
| 14 | Pink | `#D5B4DE` | `#D4B0DC` | ● |
| 15 | Coral | `#FA6173` | `#F95D73` | ● |
| 16 | Red | `#F82D29` | `#F72224` | ● |
| 17 | Brown | `#805003` | `#7C4B00` | ● |
| 18 | Orange | `#F9903B` | `#F98D33` | ● |
| 19 | Cream | `#FCEBD7` | `#FDEBD5` | ● |
| 20 | Tan | `#D5C5A1` | `#D3C4A3` | ● |
| 21 | Dark Brown | `#B17C38` | `#AF7836` | ● |
| 22 | Gray | `#8C8C89` | `#898989` | ● |
| 23 | Light Gray | `#BEBEBE` | `#BCBCBC` | ● |
| 24 | Black | `#1B1B1B` | `#161616` | ● |

The table numbers start at 1. The printer stores colors as zero-based indexes internally. `msConfig_cmd` matches the `rgb` text against this table and stores the index. It keeps index 0 (White) when the text matches no entry. Send the hex string with the `#`. See [`msConfig_cmd`](Creator-5-Series#control-command-set).

### Matching a Custom Color

If the user's color is not in the table, do not send it as-is. The printer stores index 0 (White) instead. Snap the color to its nearest palette entry before you send it. A perceptual method such as CIEDE2000 gives a better match than plain RGB distance.

## 21-Material List 

```
PLA, PETG, PLA-CF, PETG-CF, ABS, ASA, SILK, PET-CF, PAHT-CF, S-PAHT,
S-Multi, PA-CF, HIPS, PVA, TPU-90A, TPU-95A, TPU-64D, PC, PA, PC-ABS, PPS-CF
```

**New vs the AD5X 14-material set:** `ASA`, `S-PAHT`, `S-Multi`, `HIPS`, `PVA`, and three TPU durometers (`TPU-90A` / `TPU-95A` / `TPU-64D`). 
The AD5X's single generic `TPU` is **absent** here; all other AD5X materials remain.

# Villpo-KiCAD-Library

KiCad symbols, footprints and 3D models for ready-made modules.

**Requires KiCad 10 or newer.** Older versions cannot open these files.

**All parts are in one library.** You only add it to KiCad once, and every symbol is already linked to its footprint and 3D model.

| File | What it is |
|---|---|
| `Villpo-KiCAD-Library.kicad_sym` | All schematic symbols |
| `Villpo-KiCAD-Library.pretty` | All footprints, with the 3D models built in |

| Part | Name to search for |
|---|---|
| ESP32-C3 Super Mini dev board | `ESP32-C3_SuperMini` |
| TP4056 USB-C Li-ion charger | `TP4056_USB-C_Module` |
| TTP223 touch sensor | `TTP223_Touch_Module` |
| 1.3" OLED display, 128x64, I2C (SH1106) | `OLED_1.3in_SH1106_I2C` |
| 0.96" OLED display, 128x64, I2C (SSD1315) | `OLED_0.96in_SSD1315_I2C` |
| 1.8" TFT colour display, 128x160, SPI (ST7735), SD slot | `TFT_1.8in_ST7735_SPI` |
| 1.28" round TFT colour display, 240x240, SPI (GC9A01) | `TFT_1.28in_Round_GC9A01_SPI` |
| ESP32-S3 Super Mini board, with bottom pads and B+/B- | `ESP32-S3_SuperMini` |

There is also a folder for each part, if you only want one of them. Each folder contains:

| File | What it is |
|---|---|
| `*.kicad_sym` | Schematic symbol |
| `*.pretty` | Footprint library, with the 3D model built in |
| `*.3dshapes` | The 3D model as a separate STEP file, for CAD programs |
| `preview_*.png` | Pictures of the footprint and 3D model |

## How to use

### 1. Download

Clone this repository, or choose **Code > Download ZIP** on GitHub and unzip it.
Put the folder somewhere permanent. If you move or rename it later, KiCad will lose the parts.

### 2. Add the symbols

1. Open KiCad and go to **Preferences > Manage Symbol Libraries**.
2. Open the **Global Libraries** tab.
3. Click the folder icon below the table and select `Villpo-KiCAD-Library.kicad_sym`.
4. Check that the nickname is exactly `Villpo-KiCAD-Library`.
5. Click **OK**.

### 3. Add the footprints

1. Go to **Preferences > Manage Footprint Libraries**.
2. Open the **Global Libraries** tab.
3. Click the folder icon below the table and select the `Villpo-KiCAD-Library.pretty` folder (the folder itself, not the files inside it).
4. Check that the nickname is exactly `Villpo-KiCAD-Library`.
5. Click **OK**.

If the nickname is different, the symbols will not find their footprints.

### 4. Use the parts

1. In your schematic, press **A** and search for a part name from the table above.
2. Place it and wire up your circuit.
3. In the PCB Editor, press **F8** (Update PCB from Schematic). The footprint and 3D model come in automatically.

If you add a single part from its own folder instead, the nickname must be the same as the part's name in the table above.

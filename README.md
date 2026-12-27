# MY_KICAD_LIBRARY

KiCad symbols, footprints and 3D models for ready-made modules.

**Requires KiCad 10 or newer.** Older versions cannot open these files.

| Part | Folder | Library nickname |
|---|---|---|
| [ESP32-C3 Super Mini dev board](#esp32-c3-super-mini) | `ESP32-C3-mini-dev-board` | `ESP32-C3_SuperMini` |
| [TP4056 USB-C Li-ion charger with protection](#tp4056-usb-c-charger-module) | `TP4056-USB-C-charger-module` | `TP4056_USB-C_Module` |

Each folder contains:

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

### 2. Add the symbol

1. Open KiCad and go to **Preferences > Manage Symbol Libraries**.
2. Open the **Global Libraries** tab.
3. Click the folder icon below the table and select the part's `.kicad_sym` file.
4. Check that the nickname matches the table above exactly.
5. Click **OK**.

### 3. Add the footprint

1. Go to **Preferences > Manage Footprint Libraries**.
2. Open the **Global Libraries** tab.
3. Click the folder icon below the table and select the part's `.pretty` folder (the folder itself, not the file inside it).
4. Check that the nickname matches the table above exactly.
5. Click **OK**.

If a nickname is different, the symbol will not find its footprint.
Repeat steps 2 and 3 for each part you want.

### 4. Place it in your project

1. Open your schematic, press **A** and search for `SuperMini` or `TP4056`.
2. Select the part, click **OK** and click to place it.
3. Wire up your circuit.
4. Open the PCB Editor and press **F8** (Update PCB from Schematic). The footprint is already linked.
5. Choose **View > 3D Viewer** to see the 3D model. There is nothing else to install.

### Check the fit before ordering a PCB

These parts were drawn from product photos and published sizes, not from official drawings, and modules differ between sellers.
Print your PCB at 1:1 (100%) scale, place the real module on the paper, and check that every hole lines up.

### Problems?

- **Part not found when searching:** repeat step 2, then restart KiCad.
- **Footprint not found:** check the nickname in step 3.

---

## ESP32-C3 Super Mini

16-pin development board with USB-C. [Product page](https://robu.in/product/esp32-c3-development-board-with-soldering/)

![Footprint](ESP32-C3-mini-dev-board/preview_footprint.png)
![3D model](ESP32-C3-mini-dev-board/preview_3D.png)

Seen from above, with the USB port at the top:

| Pin | Left side | Pin | Right side |
|---|---|---|---|
| 1 | GPIO5 | 16 | 5V |
| 2 | GPIO6 | 15 | GND |
| 3 | GPIO7 | 14 | 3V3 |
| 4 | GPIO8 (LED) | 13 | GPIO4 |
| 5 | GPIO9 (BOOT) | 12 | GPIO3 |
| 6 | GPIO10 | 11 | GPIO2 |
| 7 | GPIO20 (RX) | 10 | GPIO1 |
| 8 | GPIO21 (TX) | 9 | GPIO0 |

Pin numbers belong to this library. They are not printed on the board.

| Dimension | Value |
|---|---|
| Pin spacing along each row | 2.54 mm |
| Spacing between the rows | 15.24 mm (**not confirmed**: photos suggest about 15.5 mm) |
| Board size | about 18 x 22.5 mm |
| Hole size | 1.1 mm |

To check the row spacing, measure from the center of the `5` hole to the center of the `5V` hole.

- Made for header pins, not for soldering the board flat.
- GPIO pins are 3.3 V only. Do not connect 5 V signals to them.
- Do not power the board from USB and the 5V pin at the same time.
- GPIO2, GPIO8 and GPIO9 affect start-up. Avoid them if you can.
- Put the antenna end (opposite the USB port) at the edge of your PCB and keep copper away from it.

---

## TP4056 USB-C charger module

1 A charger for one 3.7 V Li-ion cell, with battery protection. [Product page](https://robu.in/product/tp4056-1a-li-ion-lithium-battery-charging-module-with-current-protection-type-c/)

![Footprint](TP4056-USB-C-charger-module/preview_footprint.png)
![3D model](TP4056-USB-C-charger-module/preview_3D.png)

| Pin | Name | Connect to |
|---|---|---|
| 1 | IN+ | 5 V input (4.5 to 5.5 V), if you are not using the USB-C port |
| 2 | IN- | Input ground |
| 3 | B+ | Battery positive |
| 4 | B- | Battery negative |
| 5 | OUT+ | Load positive |
| 6 | OUT- | Load ground |

Pin numbers belong to this library. They are not printed on the module.

| Dimension | Value (measured from photos) |
|---|---|
| IN pads to OUT/B pads | 23.0 mm |
| IN+ to IN- | 14.2 mm |
| OUT+ to OUT- | 14.2 mm |
| B+ to B- | 7.4 mm |
| Board size | about 28 x 17 mm |
| Hole size | 1.2 mm (the module's own holes are about 1.5 mm) |

- **Use OUT- as your circuit's ground, not B-.** The protection circuit switches the battery off between B- and OUT-, so joining them bypasses it.
- Connect the battery the right way round. The module has no reverse-polarity protection.
- The module charges at up to 1 A, so use a cell rated for that. The seller recommends 1 Ah or more.
- The seller says to disconnect the load while charging.
- OUT+ follows the battery voltage (up to 4.2 V). It is not a regulated 5 V or 3.3 V supply.
- The USB-C port sticks out about 1 mm past the board. Place that end at the edge of your PCB.
- The solder pads are not on a 2.54 mm grid, so use single header pins or short wires.

---

The 3D models are simplified. Measure the real module before designing a case.

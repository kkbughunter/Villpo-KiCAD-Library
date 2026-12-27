# MY_KICAD_LIBRARY

KiCad symbols, footprints and 3D models for ready-made modules.

**Requires KiCad 10 or newer.** Older versions cannot open these files.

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

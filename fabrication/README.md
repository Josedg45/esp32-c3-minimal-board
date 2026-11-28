# Fabrication files

Exported from KiCad 10 for PCBWay.

| File | Content |
|---|---|
| `gerbers/` | Gerber layers (F/B copper, mask, silkscreen, paste, Edge.Cuts) and drill files |
| `ESP32_C3_gerbers.zip` | The same files, zipped for upload |
| `bom.csv` | Bill of materials, grouped by value, with manufacturer part numbers for the active parts |
| `cpl.csv` | Component placement (pick-and-place), SMD parts only. The pin headers are hand-soldered. |

Gerbers use Protel file extensions, with solder mask subtracted from silkscreen. Drill files are Excellon, in mm, with separate PTH and NPTH files.

# ESP FX Matrix 40 Rev15

Matrix 40 is a 40 × 40 mm flight controller PCB for a 1S brushed FPV whoop. This revision uses a Seeed Studio XIAO ESP32-S3, an MPU-6050 IMU, and an AT7456E analog OSD.

## Rev15 files

| File | Use |
| --- | --- |
| [Robu Gerbers and drill files](ESP_FC_Robu_Rev15_4Layer_Gerbers.zip) | Upload this ZIP to Robu.in for PCB fabrication. |
| [Brochure and user manual](ESP_FC_Rev15_Brochure.pdf) | Board overview, external wiring, GPIO assignments, and setup. |
| [Placement and assembly reference](ESP_FC_Rev15_Component_Placement_Guide.pdf) | Front and back component maps, connector pads, and pin-1 markings. |
| [Purchase BOM](ESP_FC_Rev15_Purchase_BOM.xlsx) | Component list and sourcing notes. C14 is 10 µF and C18 is 22 µF. |
| [Complete manufacturing package](Matrix40_Rev15_Robu_Package_Verified.zip) | Download all four files together. |

## Robu fabrication settings

| Setting | Value |
| --- | --- |
| Board size | 40 × 40 mm |
| Material | FR-4 TG135 |
| Layer count | 4 |
| Finished thickness | 1.0 mm |
| Copper weight | 1 oz outer, 0.5 oz inner |
| Solder mask | Green |
| Surface finish | Leaded HASL |

Review Robu's CAM proof for the 0.20, 0.25, and 0.30 mm plated via drills, the fine-pitch mask openings around U3 and U4, and the legibility of the connector and polarity markings. The white PCB renders in the PDFs are placement references.

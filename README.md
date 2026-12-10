# 12V-to-5V DC-DC Buck Converter (SMPS) — Custom 2-Layer PCB Design

A complete two-layer printed circuit board (PCB) project designed in **Altium Designer** for a **12V-to-5V step-down (Buck) switching power supply**. The repository includes the master Altium project file, schematic diagram, two-layer PCB layout, custom schematic symbol library, and 2D/3D hardware renders.

---

## Design Status

* **Verification:** Passes all **Altium Designer Design Rule Checks (DRC)** with zero clearance, silkscreen, or un-routed net errors.
* **Fabrication Stage:** **Design-only prototype (not yet fabricated or bench-tested).** Physical assembly, output voltage ripple measurements, and thermal/load testing remain pending prior to manufacturing.

---

## Repository Structure

```text
buck-converter-12v-to-5v-pcb/
├── buck_smpsdevresi.PrjPcb     # Master Altium Designer PCB project file
├── Sheet1_buck.SchDoc          # Complete Altium schematic diagram
├── buck_smpsdevresi.PcbDoc     # Two-layer PCB layout, polygon pours & via stitching
├── Schlib1_buck.SchLib         # Custom Altium schematic symbol library
├── buck-schematic.png          # Schematic capture render
├── pcb-2d.png                  # 2D top/bottom copper & silkscreen layout view
├── pcb-3d.png                  # 3D mechanical & component placement render
└── README.md                   # Project documentation
```

---

## Hardware & Power Electronics Highlights

* **Switching Topology:** 12V DC input to regulated 5V DC step-down switching converter featuring input/output bulk and ceramic decoupling capacitors, power inductor, catch diode, and feedback network.
* **Custom Component Library:** Created dedicated schematic symbols (`Schlib1_buck.SchLib`) with verified pin mappings and embedded PCB footprints.
* **2-Layer PCB Layout & EMI Considerations:** Designed with minimized high-frequency switching loop area, wide power traces, solid ground polygon pours, and via stitching for low-impedance return paths and thermal dissipation.

---

## Schematic & PCB Renders

### Schematic Capture
![Buck Converter Schematic](buck-schematic.png)

### 2D & 3D Board Layout
![2D PCB Layout](pcb-2d.png)

![3D PCB Render](pcb-3d.png)

---

## Design Tools

* **ECAD Software:** Altium Designer (Project Hierarchy, Schematic Capture, 2-Layer PCB Layout, Custom Libraries, DRC)

---

## Author

**Mehmet Tosun**  
Electronics and Communications Engineering — Yıldız Technical University  
[LinkedIn](https://www.linkedin.com/in/mehmet-tosun-850849379)

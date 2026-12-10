# 12V to 5V Buck SMPS PCB Design (LM2596)

A custom 2-layer 12V-to-5V step-down (buck) Switching Mode Power Supply (SMPS) PCB designed in **Altium Designer**, built around the **LM2596** monolithic switching regulator.

---

## Technical Specifications

| Parameter | Specification |
| :--- | :--- |
| **Topology** | Step-Down (Buck) Switching Regulator |
| **Regulator IC** | LM2596 (150 kHz Fixed-Frequency Oscillator) |
| **Input Voltage ($V_{in}$)** | 12V DC |
| **Output Voltage ($V_{out}$)** | 5V DC |
| **Output Current Capability** | Up to 3A |
| **PCB Layer Stackup** | 2-Layer (Top & Bottom Copper) |
| **EDA Software** | Altium Designer |

---

## Circuit & Board Previews

### Schematic
![Schematic](buck-schematic.png)

### 3D PCB View
![3D PCB View](pcb-3d.png)

### 2D PCB Layout
![2D PCB Layout](pcb-2d.png)

---

## PCB Design & Layout Highlights

* **Switching Loop Optimization:** Input decoupling capacitors, the freewheeling Schottky diode, and the power inductor are placed close to the LM2596 pins to minimize high-$di/dt$ switching loop area and reduce electromagnetic interference (EMI).
* **Polygon Pours & Grounding:** Dedicated copper polygon pours (`GND`) are implemented to ensure a low-impedance current return path and improve heat dissipation from the regulator package.
* **Via Stitching:** Ground via stitching connects the top and bottom copper pours to minimize ground impedance and enhance thermal performance.
* **Custom Design Rules:** Configured track width constraints for high-current power nets alongside custom clearance rules for polygon pours and silkscreen layers.

---

## Repository Structure

```text
12v-to-5v-buck-converter-lm2596/
├── buck_smpsdevresi.PrjPcb   # Altium Designer project file
├── Sheet1_buck.SchDoc        # Main buck converter schematic
├── buck_smpsdevresi.PcbDoc   # 2-layer PCB layout file
├── Schlib1_buck.SchLib       # Custom schematic component library
├── buck-schematic.png        # Circuit schematic capture
├── pcb-2d.png                # 2D PCB layout render
├── pcb-3d.png                # 3D PCB board render
└── README.md                 # Project documentation
```

---

## Author

**Mehmet Tosun**  
Electronics and Communications Engineering — Yıldız Technical University  
[LinkedIn](https://www.linkedin.com/in/mehmet-tosun-850849379)

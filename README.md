# Automatic Vehicle Headlight Dipper (LDR & NPN Transistor)

An analog, non-microcontroller automatic high-beam dipping system designed and prototyped on a breadboard and verified through DC Operating Point (`.op`) simulation in LTspice.

---

## Project Overview

High-beam headlights blind oncoming drivers at night. This circuit automatically switches a vehicle's high-beam light OFF when oncoming headlights hit the light sensor, while keeping the low-beam light continuously ON for safe road visibility.

* **Low-Beam Indicator (White LED `D2`):** Remains **ON** continuously whenever the main power switch (`SW1`) is closed.
* **High-Beam Light (Red LED `D1`):** Automatically turns **ON** on dark roads (no oncoming traffic) and turns **OFF** when bright oncoming light hits the LDR.

---

## Simulation Schematic

![LTspice Simulation Schematic](./automatic-headlight-dipper.png)

---

## Hardware Prototype & Testing

### Breadboard Layout
![Breadboard Circuit Layout](./breadboard-layout.jpeg)

### Live Testing: Dark Road vs. Oncoming Bright Light

| Case 1: Dark Road (LDR Covered — High Beam ON) | Case 2: Bright Light (LDR Uncovered — High Beam OFF) |
| :---: | :---: |
| ![Case 1 Dark Road](./case1-dark-road.jpeg) | ![Case 2 Bright Light](./case2-bright-light.jpeg) |
| **Red High-Beam LED:** ON \| **White Low-Beam LED:** ON | **Red High-Beam LED:** OFF \| **White Low-Beam LED:** ON |

---

## Circuit Components & Specifications

| Component | Value / Part Number | Role in Circuit |
| :--- | :--- | :--- |
| **Power Supply (`V1`)** | `9V` DC Battery + Switch (`SW1`) | Main circuit power source |
| **Sensitivity Potentiometer (`R1`)** | `10 kΩ` Trimpot (`103`) | Upper leg of voltage divider; adjusts switching threshold |
| **Light Sensor (`R2` / `LDR`)** | 5mm Photoresistor (`~1 kΩ` bright / `~50 kΩ` dark) | Lower leg of voltage divider; senses oncoming light intensity |
| **Base Resistor (`R3`)** | `1 kΩ` | Limits base current into the NPN transistor |
| **Switching Transistor (`Q1`)** | `2N2222` / `BC547` (NPN) | Controls high-beam LED current based on control node voltage |
| **High-Beam LED (`D1`)** | 5mm Red LED | Simulates vehicle high-beam headlight (auto-dipped) |
| **High-Beam Resistor (`R4`)** | `220 Ω` | Limits current through the Red high-beam LED |
| **Low-Beam LED (`D2`)** | 5mm White LED | Simulates vehicle low-beam headlight (always ON) |
| **Low-Beam Resistor (`R5`)** | `680 Ω` | Limits current through the White low-beam LED |

---

## Working Principle

The `10 kΩ` potentiometer (`R1`) and the `LDR` (`R2`) form a voltage divider connected between `+9V` and `GND`:

$$V_{\text{control}} = 9\text{V} \times \frac{R_{\text{LDR}}}{R_1 + R_{\text{LDR}}}$$

1. **Case 1 — Dark Road (No Oncoming Vehicle):**
   * The LDR resistance increases to **`~50 kΩ`**.
   * Control voltage $V_{\text{control}}$ rises to **`6.53 V`**, forward-biasing transistor `Q1` ($I_B \approx 116.6\ \mu\text{A}$).
   * Transistor `Q1` conducts, turning **ON** the **Red High-Beam LED (`D1`)** at **`22.43 mA`**.
2. **Case 2 — Bright Oncoming Headlights:**
   * Light hitting the LDR drops its resistance to **`~1 kΩ`**.
   * Control voltage $V_{\text{control}}$ drops to **`0.82 V`**, which is below the threshold required to turn on `Q1` and `D1`.
   * Transistor `Q1` turns **OFF**, dipping (turning **OFF**) the **Red High-Beam LED (`D1`)** (`0 mA`), while the **White Low-Beam LED (`D2`)** stays **ON** at **`12.18 mA`**.

---

## LTspice Simulation Results (`.op` Analysis)

Verified in LTspice using a `9V` DC source and `2N2222` NPN transistor model:

| Measured Parameter | Case 1: Dark Road (`R_LDR = 50 kΩ`) | Case 2: Bright Light (`R_LDR = 1 kΩ`) |
| :--- | :--- | :--- |
| **Divider Control Voltage `V(n002)`** | `6.53 V` | `0.82 V` |
| **Transistor Base Current `Ib(Q1)`** | `116.62 µA` | `0.35 nA` (`~0 A`) |
| **Transistor Collector Current `Ic(Q1)`** | `22.31 mA` | `76.73 nA` (`~0 A`) |
| **High-Beam Red LED Current `I(D1)`** | **`22.43 mA` (ON)** | **`0.00 mA` (OFF)** |
| **Low-Beam White LED Current `I(D2)`** | **`12.18 mA` (ON)** | **`12.18 mA` (ON)** |
| **Total Supply Current `I(V1)`** | `34.73 mA` | `13.00 mA` |

---

## Repository Files

* [automatic-headlight-dipper.asc](./automatic-headlight-dipper.asc) — LTspice schematic file
* [automatic-headlight-dipper.png](./automatic-headlight-dipper.png) — LTspice circuit schematic and simulation screenshot
* [breadboard-layout.jpeg](./breadboard-layout.jpeg) — Top-down hardware breadboard wiring layout
* [case1-dark-road.jpeg](./case1-dark-road.jpeg) — Live hardware test in dark condition (Red High-Beam LED ON)
* [case2-bright-light.jpeg](./case2-bright-light.jpeg) — Live hardware test under bright light (Red High-Beam LED OFF)
---

## PCB Design & Future Permanent Build

![PCB Layout](PCB.png)

This is the custom PCB design for the automatic headlight dipper circuit. It will be used for building a permanent, soldered version of the circuit.
---

## Future Improvements

* Replace the single-transistor threshold stage with an **LM358**

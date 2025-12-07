# All-Analog CC–CV Buck Converter Battery Charger

This repo contains the design files for an all-analog battery charger based on a buck converter.  
The charger is intended to:

- charge a battery from a DC input source
- operate in **constant-current (CC)** and **constant-voltage (CV)** regions
- provide a path toward **automatic trickle-charge** and **mode indication** using only analog circuitry

> ⚠️ **Disclaimer:** This project is for learning and experimentation.  
> Do **not** use it as-is for safety-critical or commercial battery-charging applications.

---

## Problem Statement

> Design an all-analog battery charger that automatically switches from constant-current to constant-voltage to trickle-charge modes as the battery charges, prevents overcharging, and visually indicates each charging phase.

Our current implementation focuses on a buck-converter-based CC/CV charger, with manual control of the PWM duty cycle. Automatic mode switching and feedback control are documented as future work.

---

## Design Overview

Initially, we considered an **LM317** linear regulator-based charger.  
However, we could not complete a suitable feedback circuit for clean CC–CV control, and the power dissipation in linear mode was undesirable.

We then moved to a **buck converter** approach:

- Switching element: N-channel MOSFET (Q2)
- Driver: IR2113 high-/low-side gate driver (U1)
- PWM Generation: NE555 timer (U2)
- Output filter: Inductor (L1) and capacitor (C2)
- Freewheel diode: D2
- Manual duty-cycle control: Potentiometer RV1
- Protection and rectification: D1, D3, etc.
- Connectors for input supply, battery, and measurement points

The **555 timer** generates a PWM signal whose duty cycle is set by RV1.  
The buck converter output voltage (and therefore the battery charging current) is controlled by this duty cycle.

At this stage:

- **Constant-current region** is approximated by manually increasing duty cycle until desired charge current is achieved.
- **Constant-voltage region** is obtained by leaving the duty cycle fixed so the output voltage stays at the desired battery float/charge voltage (under load).
- **Automatic transition** from CC → CV → trickle is **not yet implemented**; it is part of the planned improvements.

---

## Hardware Implementation

- Fully designed from scratch using concepts from **power electronics** and **analog electronics**.
- Schematic and PCB laid out in **KiCad**.
- PCB fabricated and assembled manually:
  - We soldered all components ourselves and gained hands-on experience in soldering and rework.
- Testing performed in the lab using:
  - DC bench supply as input
  - Oscilloscope to observe gate drive signals and inductor current/voltage waveforms
  - Battery / dummy load for output

All KiCad source files are in [`hardware/kicad_project`](hardware/kicad_project).

---

## Block Diagram

1. **Input Stage**
   - DC input (e.g. lab supply) connected via J1/J3.
   - Reverse-polarity / protection diodes where required.

2. **Control Stage (PWM)**
   - NE555 configured to generate PWM.
   - RV1 controls charge/discharge timing of timing capacitor → changes duty cycle.
   - 555 output drives the IR2113 gate driver IC.

3. **Power Stage (Buck Converter)**
   - Q2: N-MOSFET as the main high-side/low-side switch (depending on configuration).
   - L1 + C2: output LC filter to smooth the switching waveform into DC.
   - D2: freewheel diode to maintain inductor current during MOSFET off-time.

4. **Battery Interface**
   - Output terminals connect to the battery.
   - Voltage and current are indirectly controlled by PWM duty cycle.

(See [`hardware/schematic.pdf`](hardware/schematic.pdf) for the exact implementation.)

---

## Current Capabilities

- **Manual CC / CV control**:
  - Turn RV1 to set PWM duty cycle.
  - Monitor battery current on a meter and adjust to desired **CC** charging current.
  - Once battery voltage approaches target, keep duty cycle fixed to approximate **CV** behaviour.
- **Basic protection**:
  - Diodes for freewheeling and input/output protection.
- **Lab validation**:
  - Verified MOSFET gate drive and buck operation with oscilloscope waveforms.

---

## Limitations & Future Work

This project is intentionally left with some open ends as learning/future work:

1. **Automatic feedback for CC/CV**
   - Sense battery current (using shunt + amplifier) and battery voltage.
   - Use an analog comparator / op-amp error amplifier to dynamically adjust the PWM duty cycle.
   - Implement proper control loop compensation.

2. **Automatic mode transition**
   - Logic to switch:
     - High-current CC mode when battery voltage is low.
     - CV mode as battery approaches target voltage.
     - Trickle-charge (very low current or pulsed charging) once current drops below threshold.

3. **Visual indications**
   - LED indicators (or a simple analog bar graph) for:
     - CC mode
     - CV mode
     - Trickle / fully charged
     - Fault / over-voltage / over-current

4. **Safety and robustness**
   - Add over-temperature protection, fuses, and better fault detection.
   - Support for different chemistry (Li-ion, lead-acid, etc.) with configurable set-points.


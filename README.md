# ⚡ Synchronized Dual-Switch High-Gain DC-DC Converter

**Cubic-order voltage step-up using only two synchronized switches — no transformer, no magnetic coupling.**

![Patent Status](https://img.shields.io/badge/Patent-Application%20Published-blue)
![Application No](https://img.shields.io/badge/IN-202641037148-informational)
![Simulation](https://img.shields.io/badge/Simulated%20in-MATLAB%2FSimulink-orange)
![PCB](https://img.shields.io/badge/PCB-Altium%20Designer-red)
![Status](https://img.shields.io/badge/Status-Hardware%20Validated-success)

---

### Synchronized-dual-switch-dc-dc-boost-converter

A synchronized dual-switch, non-isolated high-gain DC-DC converter that achieves cubic voltage amplification (Vout/Vin = 1/(1-D)³) using only two switches and a cascaded inductor-capacitor-diode multiplier network — no transformer or magnetic coupling required. Steps up 24V to 400V at a moderate duty cycle (~0.6-0.61), avoiding the extreme duty cycles conventional boost converters need. Designed, simulated in MATLAB, and validated on hardware (STM32-driven gate control, Altium PCB). Patent application filed (IN202641037148).

---

## Overview

Conventional boost converters need duty cycles approaching unity to hit high step-up ratios — that means brutal switch stress, huge inductor ripple, and poor efficiency. Quadratic boost converters (QBC) push that further but still hit a wall at high gains.

This converter breaks that trade-off. Two synchronously-switched devices (S1, S2) drive a cascaded network of **3 inductors, 3 capacitors, and 4 diodes** to achieve **cubic-order gain**:

```
Vout / Vin = 1 / (1 - D)³
```

At a moderate duty cycle of **D ≈ 0.61**, it steps **24 V → 400 V at 200 W** — a ratio that would need D ≈ 0.925 on a classical boost converter.

This topology is the subject of a **published Indian patent application (IN202641037148 A1)**, filed by VIT Chennai.

---

## Why It's Different

| Topology | Gain | Switches | Magnetics |
|---|---|---|---|
| Classical Boost (CBC) | 1/(1-D) | 1 | None |
| Quadratic Boost (QBC) | 1/(1-D)² | 1 | None |
| **This converter** | **1/(1-D)³** | **2 (synchronized)** | **None (no coupled inductors/transformers)** |

- **Only 12 discrete components** — 2 switches, 3 inductors, 4 diodes, 3 capacitors
- **No transformers or coupled inductors** — avoids core saturation, leakage inductance, and EMI issues
- **Distributed stress** — both switches operate simultaneously, sharing current stress instead of concentrating it on one device
- **Ripple-free input current** with fixed duty-ratio synchronized switching

---

## How It Works

The converter runs two modes per switching cycle, assuming continuous conduction mode (CCM):

### Mode 1 — Both switches ON (interval `DT`)
- L1 sits directly across `Vin`, storing energy
- C1 and C2 discharge into L2 and L3 (charging them from the previous cycle's stored energy)
- D1, D3, D4 reverse-biased — output isolated, C3 alone supplies the load

### Mode 2 — Both switches OFF (interval `(1-D)T`)
- Inductor polarities reverse, releasing stored energy
- D1, D3, D4 forward-bias, D2 reverse-biases
- Each inductor's released voltage adds to the previous stage: L1 → charges C1, L2 → charges C2, L3 → charges C3 (= `Vout`)
- Voltage is stacked progressively across the cascade

### Gain derivation (volt-second balance)

| Inductor | Balance equation | Result |
|---|---|---|
| L1 | `Vin·D + (Vin - VC1)(1-D) = 0` | `VC1 = Vin/(1-D)` |
| L2 | `VC1·D + (VC1 - VC2)(1-D) = 0` | `VC2 = Vin/(1-D)²` |
| L3 | `VC2·D + (VC2 - Vout)(1-D) = 0` | `Vout = Vin/(1-D)³` |

---

## Design Specifications

| Parameter | Value |
|---|---|
| Input Voltage (Vin) | 24 V |
| Output Voltage (Vout) | 400 V |
| Output Power (Pout) | 200 W |
| Switching Frequency (fs) | 50 kHz |
| Duty Cycle (D) | ≈ 0.61 |
| Assumed Efficiency (η) | 90% |
| ΔIL (inductor ripple) | 20% of IL |
| ΔVC (capacitor ripple) | 1% of VC |

## Bill of Materials (calculated values)

| Component | Role | Value |
|---|---|---|
| L1 | Input inductor — direct energy storage from Vin | 0.158 mH |
| L2 | Intermediate energy transfer inductor | 1.15 mH |
| L3 | Final-stage inductor, feeds output | 7.59 mH |
| C1 | Intermediate voltage storage / lift | 2.2 µF |
| C2 | Secondary voltage lift | 0.355 µF |
| C3 | Output filter capacitor | 100 µF |
| D1–D4 | Sequential rectification / current steering | Rated for reflected output voltage |
| S1, S2 | Synchronized active switches | Rated for input-side stress, standard duty |

*(Full ratings, part numbers, and voltage/current stress derivations are in `/hardware/BOM.xlsx`.)*

---

## Repository Structure

```
├── simulation/     MATLAB/Simulink model, scope captures, gain verification
├── hardware/        Altium schematic, PCB layout, Gerbers, BOM
├── docs/            Patent application, inventive disclosure, calculation notebook, working methodology
├── media/           Prototype photos, test bench setup, demo video
└── README.md
```

---

## Project Flow

1. Reviewed prior-art topologies (CBC, QBC, coupled-inductor and switched-capacitor converters) with Dr. M. Prabhakar
2. Derived a new dual-switch cascaded LC-diode topology and verified gain via volt-second balance
3. Finalized schematic, calculated L/C values from ripple and energy-balance constraints
4. Validated in MATLAB/Simulink against target specs (24V → 400V, 200W, 50kHz)
5. Built BOM from voltage/current stress ratings
6. Designed PCB in Altium Designer
7. Assembled and bench-tested hardware
8. Filed patent application → **published as IN202641037148 A1**

---

## Results

Simulation and hardware testing confirm:
- Stable ~400 V output from a 24 V input at D ≈ 0.61
- Triangular, ripple-bounded inductor and output currents matching design targets
- Confirms cubic gain law across the tested operating point

*(Scope captures and simulation plots in `/media` and `/simulation`.)*

---

## Patent

**Title:** Synchronized Dual-Switch High-Gain DC-DC Converter
**Application No:** 202641037148 | **Publication No:** IN202641037148 A1
**Filed:** 26 March 2026 | **Published:** 10 April 2026 (Journal No. 15/2026)
**Applicant:** Vellore Institute of Technology, Chennai

**Inventors:** Chada Sai Sravan, Dharani Barathi C D, Balaji S, Dr. M. Prabhakar

---

## Roadmap

- [x] Topology design & volt-second verification
- [x] MATLAB/Simulink simulation
- [x] BOM and component sizing
- [x] Altium PCB design
- [x] Assembly & bench testing
- [x] Patent application published
- [ ] Efficiency curve across load range
- [ ] Thermal characterization
- [ ] Higher-order (4th stage) gain variant

---

## License

MIT — see [LICENSE](LICENSE)

## Acknowledgments

Dr. M. Prabhakar, Centre for Smart Grid Technologies, VIT Chennai, for guidance throughout topology development and patent filing.

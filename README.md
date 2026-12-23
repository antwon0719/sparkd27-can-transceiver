# SPARKD27 CAN Transceiver Board

## Project Overview

A 2-layer CAN FD transceiver PCB designed in Altium Designer for Northeastern Electric Racing (NER) as part of the SPARKD27 electrical onboarding project.

The board takes a 5 V input, regulates it down to 3.3 V, and converts logic-level CAN TX/RX signals from a microcontroller into a protected, filtered, and terminated differential CAN bus. This was my first PCB design, completed from schematic capture through layout and routing.

## Features

- CAN FD transceiver (TI TCAN3414)
- On-board 5 V to 3.3 V linear regulation
- ESD protection on the CAN bus lines
- Common-mode choke for EMI filtering
- Split bus termination
- Test points on all power rails and logic signals
- Routed differential pairs for the CAN lines
- Hierarchical schematic design with harnesses
- Four M4 plated mounting holes

## Hardware Components

| Designator | Component | Purpose |
|---|---|---|
| U1 | Diodes Inc. AZ1117IH-3.3TRG1 | 5 V to 3.3 V linear regulator (1 A) |
| U2 | TI TCAN3414DDFR | 3.3 V CAN FD transceiver |
| L1 | TDK B82787C0513H002 | 51 µH common-mode choke for EMI filtering |
| D1 | ST ESDCAN24-2BLY | Dual-line ESD protection for CAN_H / CAN_L |
| C1 | Murata GRM188R6YA106MA73D | 10 µF 35 V input capacitor (5 V) |
| C2 | Murata GRM32ER71E226KE15L | 22 µF 25 V output capacitor (3.3 V) |
| C3 | Murata GCJ188R71H104KA12D | 0.1 µF 50 V transceiver decoupling capacitor |
| C4 | Murata GRT1885C1H220JA02D | 22 pF 50 V C0G termination capacitor |
| R1, R2 | Panasonic ERJ-3EKF60R4V | 60.4 Ω 1% split termination resistors |
| J1, J2, J3 | Harwin M20-9990246 | 2-pin 2.54 mm headers for power, logic, and CAN bus |
| TP1–TP5 | Keystone 5029 | Test points for debugging and bring-up |
| H1–H4 | M4 plated mounting holes | Board mounting |

### Hardware Links

- [TI TCAN3414](https://www.ti.com/product/TCAN3414)
- [ST ESDCAN24-2BLY](https://www.st.com/en/protections-and-emi-filters/esdcan24-2bly.html)
- [Harwin M20-9990246](https://octopart.com/m20-9990246-harwin-2590635)

## Software and Technologies

- Altium Designer
- Altium 365 (NER workspace)
- Hierarchical schematic design
- Signal harnesses
- Differential pair routing
- CAN / CAN FD

## System Architecture

```text
   J1 (5V / GND)
         |
   AZ1117 Regulator (5V -> 3.3V)
         |
        3V3
         |
J2 (CAN_TX / CAN_RX) <---> TCAN3414 CAN FD Transceiver
                                    |
                           XCVR_CAN_P / XCVR_CAN_N
                                    |
                           Common-Mode Choke
                                    |
                             CAN_P / CAN_N
                                    |
                      ESD Protection + Split Termination
                                    |
                           J3 (CAN_H / CAN_L)
```

## How It Works

1. 5 V power enters the board through J1.
2. The AZ1117 regulator steps 5 V down to 3.3 V to power the transceiver.
3. A microcontroller connects to J2 and sends and receives logic-level CAN_TX and CAN_RX signals.
4. The TCAN3414 transceiver converts those signals into a differential CAN signal.
5. The common-mode choke filters noise on the differential pair.
6. The ESD diode protects the bus lines from voltage spikes.
7. The split termination network terminates the bus to reduce signal reflections.
8. The differential CAN bus exits the board through J3.

## Schematic Structure

| Sheet | Contents |
|---|---|
| Top.SchDoc | Top-level sheet linking the Power, CAN, and Connectors sheets |
| Power.SchDoc | Voltage regulator, input/output capacitors, power test points |
| CAN.SchDoc | Transceiver, decoupling, choke, ESD protection, termination, signal test points |
| Connectors.SchDoc | Headers and mounting holes |
| CAN.Harness / Connectors.Harness | Groups CAN_P and CAN_N into a single CAN harness |

## Connector Pinout

| Connector | Pin 1 | Pin 2 | Purpose |
|---|---|---|---|
| J1 | 5V | GND | Power input |
| J2 | CAN_TX | CAN_RX | Microcontroller interface |
| J3 | CAN_N (CAN_L) | CAN_P (CAN_H) | CAN bus |

## Test Points

| Test Point | Net |
|---|---|
| TP1 | 5V |
| TP2 | 3V3 |
| TP3 | GND |
| TP4 | CAN_TX |
| TP5 | CAN_RX |

## Challenges and Lessons Learned

### Learning Altium Designer

As my first PCB, this project required learning the full Altium workflow, including schematic capture, footprint assignment, syncing the schematic to the PCB, and routing.

### Hierarchical Design

Splitting the design into separate Power, CAN, and Connectors sheets taught me how to organize a schematic using sheet symbols, ports, and harnesses so that signals connect correctly across sheets.

### Designing a CAN Interface

Selecting parts for the CAN interface required understanding the role of each component, including the transceiver, common-mode choke, ESD protection, and bus termination, and reading datasheets to choose appropriate parts.

### Differential Pair Routing

Routing the CAN lines as differential pairs and setting up design rules for track width, clearance, and pair spacing improved my understanding of signal integrity in PCB layout.

## Technical Specifications

| Parameter | Configuration |
|---|---|
| Layers | 2 |
| Board size | 2720 × 2295 mil (≈ 69.1 × 58.3 mm) |
| Copper weight | 1 oz |
| Board material | FR-4 |
| Input voltage | 5 V |
| Logic voltage | 3.3 V |
| Component placement | Top side |
| Default track width | 10 mil |
| Minimum clearance | ~7.9 mil |
| Differential pair width / gap | 10 mil / 10 mil |
| Termination | 2 × 60.4 Ω split termination |

## Opening the Project

1. Install Altium Designer.
2. Download or clone this repository.
3. Open `Anthony_SantanaOrtega_Sparkd27.PrjPcb` in Altium Designer.
4. Open the schematic sheets to view the circuit design.
5. Open `ANTHONY_SANTANAORTEGA_SPARKD27.PcbDoc` to view the board layout.

Component libraries come from the NER Altium 365 workspace. Without workspace access, the design files still open, but library links will not resolve.

## Skills Demonstrated

- PCB design
- Schematic capture
- Altium Designer
- Hierarchical schematic design
- Component selection
- Datasheet reading
- Differential pair routing
- CAN bus hardware design
- Power regulation
- ESD and EMI protection
- Design for testability

## Future Improvements

- Fabricate and assemble the board
- Perform bring-up and power rail testing
- Test CAN communication with a microcontroller
- Add LED status indicators
- Add a ground pour for improved noise performance

## Author

Anthony Santana Ortega

Computer Engineering Student  
Northeastern University

GitHub: https://github.com/antwon0719

# EXPERIMENT NO. 5 – ZENER DIODE AS VOLTAGE REGULATOR

| **Name:** | Rakesh J | **Reg. No.:** | 26011138 |
|---|---|---|---|
| **Date:** | 11/12/2026 | **Batch / Section:** | 19EE305 |

---

## AIM

To study the Zener diode as a voltage regulator and to obtain its line regulation and load regulation characteristics.

## APPARATUS REQUIRED

| S. No. | Name of the apparatus | Range | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Zener diode | 1N4735A | 1 |
| 2 | Resistors | 1 kΩ, 10 kΩ | 1 each |
| 3 | Regulated power supply | (0–30) V DC | 1 |
| 4 | Breadboard | — | 1 |
| 5 | Digital ammeter | (0–200) mA | 1 |
| 6 | Digital voltmeter | (0–20) V DC | 1 |
| 7 | Decade resistance box (load RL) | — | 1 |
| 8 | Connecting wires | — | As required |
| 9 | Simulation software | Proteus Design Suite | 1 |

## THEORY

A Zener diode is a heavily doped p-n junction diode, specially made to operate in the breakdown region. When reverse biased beyond a particular voltage, called the Zener breakdown voltage (Vz), it starts conducting heavily. Once it conducts, it maintains an almost constant voltage across its terminals whatever the current through it, i.e. it has a very low dynamic resistance. A series resistor Rs is connected to limit the current, since a high current can permanently damage the device.

In a Zener voltage regulator, the Zener diode is connected in reverse bias in parallel with the load, and the series resistor Rs is connected between the supply and the load. Any change in input voltage or load current changes the Zener current, while the output voltage across the load stays nearly constant at Vz.

**Line regulation:** the ability of the regulator to keep the output voltage constant when the input voltage varies, with the load kept constant.

**Load regulation:** the ability of the regulator to keep the output voltage constant when the load resistance (load current) varies, with the input voltage kept constant.

## PRECAUTIONS

1. While doing the experiment, do not exceed the ratings of the Zener diode; this may damage the diode.
2. Connect the voltmeter and ammeter in correct polarities as shown in the circuit diagram.
3. Do not switch ON the power supply unless the circuit connections have been checked as per the circuit diagram.

## PROCEDURE

### A. Line regulation

1. Connections are made as per the line regulation circuit diagram, with a fixed load resistance RL.
2. Vary the regulated power supply (input) voltage Vin in steps.
3. For each input voltage, note the output voltage Vo across the load and tabulate the readings.
4. Plot a graph of input voltage Vin (x-axis) versus output voltage Vo (y-axis).

### B. Load regulation

1. Connections are made as per the load regulation circuit diagram.
2. Set the input voltage Vin to a constant value above the Zener voltage.
3. Note the no-load output voltage VNL with the load disconnected.
4. Connect the load and vary the load resistance RL in steps; note the output voltage Vo for each value and tabulate the readings.
5. Plot a graph of load resistance RL (x-axis) versus output voltage Vo (y-axis).

## CIRCUIT DIAGRAM

### A. Line regulation

<img width="1007" height="671" alt="WhatsApp Image 2026-12-15 at 4 22 03 PM" src="https://github.com/user-attachments/assets/7316688f-f8a3-412c-877d-e56eadf2ebf5" />

**Figure 1:** Zener voltage regulator – line regulation

### B. Load regulation

<img width="991" height="666" alt="WhatsApp Image 2026-12-15 at 4 22 21 PM" src="https://github.com/user-attachments/assets/7e49068f-00b1-44b9-90cb-19b43b2c36e6" />

**Figure 2:** Zener voltage regulator – load regulation

## SIMULATION USING PROTEUS

Build the Zener regulator circuit in Proteus using the 1N4735A, the series resistor and the load. Vary the input voltage (line regulation) and the load resistance (load regulation), and paste screenshots showing the meter readings.

### A. Line regulation – simulation

<img width="587" height="252" alt="WhatsApp Image 2026-12-15 at 4 22 39 PM" src="https://github.com/user-attachments/assets/f28bac6e-cdd8-43de-9e47-c1356e640572" />

**Figure 3:** Proteus simulation – line regulation

### B. Load regulation – simulation

<img width="572" height="237" alt="WhatsApp Image 2026-12-15 at 4 23 06 PM" src="https://github.com/user-attachments/assets/c4bd8d73-a653-40cc-ace6-cda1ced21617" />

**Figure 4:** Proteus simulation – load regulation

## TABULATION

### A. Line regulation (RL = ___100_____ Ω, constant)

| S. No. | Input voltage Vin (V) | Output voltage Vo (V) |
|:---:|:---:|:---:|
| 1 |- |- |
| 2 |12 |5.14 |
| 3 |13 |5.15 |
| 4 |14 | 5.16|
| 5 |15 |5.17 |
| 6 |16 |5.18 |
| 7 |17 | 5.19|
|8| 18 |5.20|

### B. Load regulation (Vin = ____17____ V, constant; VNL = __5.20______ V)

| S. No. | Load resistance RL (Ω) | Output voltage Vo (V) |
|:---:|:---:|:---:|
| 1 | 100 |5.19|
| 2 |200 |5.20|
| 3 |300 | 5.20|
| 4 |400 |5.20 |
| 5 |500 |5.20|
| 6 |600 |5.21 |

## FORMULAE

- **% Line regulation = (ΔVo / ΔVin) × 100**
- **% Load regulation = (VNL − VFL) / VFL × 100**
- **Series resistance Rs = (Vin − Vz) / (Iz + IL)**

ΔVo – change in output voltage; ΔVin – change in input voltage; VNL – no-load output voltage; VFL – full-load output voltage; Vz – Zener voltage; Iz – Zener current; IL – load current.

## MODEL GRAPH

### A. Line regulation (Vin vs Vo)

<img width="990" height="247" alt="WhatsApp Image 2026-12-15 at 4 23 23 PM" src="https://github.com/user-attachments/assets/d2907340-f302-43a7-8cbe-5fdc7b585586" />

**Figure 5:** Line regulation characteristics

### B. Load regulation (RL vs Vo)
<img width="1012" height="312" alt="WhatsApp Image 2026-12-15 at 4 23 50 PM" src="https://github.com/user-attachments/assets/14bf77d5-390d-4ad4-9e3b-71906b9aa280" />


**Figure 6:** Load regulation characteristics

## RESULT

Thus, the Zener diode was used as a voltage regulator, and its line regulation and load regulation characteristics were obtained.

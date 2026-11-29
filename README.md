# EXPERIMENT NO. 5 – ZENER DIODE AS VOLTAGE REGULATOR

| **Name:** |M SRI SATHIYA| **Reg. No.:** |26018933|
|---|---|---|---|
| **Date:** |29.11.2026| **Batch / Section:** | |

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

<img width="1600" height="791" alt="WhatsApp Image 2026-11-29 at 16 05 19 (1)" src="https://github.com/user-attachments/assets/a7e71cd8-cdc2-405b-b172-dceaa72b66b8" />


**Figure 1:** Zener voltage regulator – line regulation

### B. Load regulation

<img width="1600" height="850" alt="WhatsApp Image 2026-11-29 at 16 05 19" src="https://github.com/user-attachments/assets/80d09a24-7795-4faf-83cc-ff4d9d7385bf" />

**Figure 2:** Zener voltage regulator – load regulation

## SIMULATION USING PROTEUS

Build the Zener regulator circuit in Proteus using the 1N4735A, the series resistor and the load. Vary the input voltage (line regulation) and the load resistance (load regulation), and paste screenshots showing the meter readings.

### A. Line regulation – simulation

<img width="897" height="427" alt="Screenshot 2026-11-29 153735" src="https://github.com/user-attachments/assets/ce095a0e-7256-4d18-890f-ec8d88892d4f" />

<img width="895" height="410" alt="Screenshot 2026-11-29 153913" src="https://github.com/user-attachments/assets/11cbc096-f88c-445d-b059-c3b6f9dc79ac" />

**Figure 3:** Proteus simulation – line regulation

### B. Load regulation – simulation

<img width="841" height="412" alt="Screenshot 2026-11-29 154526" src="https://github.com/user-attachments/assets/206354c4-60f6-4793-bb5e-a604c53d78da" />

<img width="892" height="416" alt="Screenshot 2026-11-29 154256" src="https://github.com/user-attachments/assets/8e504688-f4c0-40b2-83e9-475637ea71af" />

**Figure 4:** Proteus simulation – load regulation

## TABULATION

### A. Line regulation (RL =3kΩ, constant)

| S. No. | Input voltage Vin (V) | Output voltage Vo (V) |
|:---:|:---:|:---:|
| 1 |10.0|9.90|
| 2 |11.0|10.1|
| 3 |12.0|10.1|
| 4 |13.0|10.1|
| 5 |14.0|10.1|
| 6 |15.0|10.1|

### B. Load regulation (Vin = 10V, constant; VNL = 9.96 V)

| S. No. | Load resistance RL (Ω) | Output voltage Vo (V) |
|:---:|:---:|:---:|
| 1 |3000|9.90|
| 2 |4000|9.93|
| 3 |5000|9.94|
| 4 |6000|9.95|
| 5 |7000|9.96|
| 6 |8000|9.96|
| 7 |9000|9.95| 

## FORMULAE

- **% Line regulation = (ΔVo / ΔVin) × 100**
- **% Load regulation = (VNL − VFL) / VFL × 100**
- **Series resistance Rs = (Vin − Vz) / (Iz + IL)**

ΔVo – change in output voltage; ΔVin – change in input voltage; VNL – no-load output voltage; VFL – full-load output voltage; Vz – Zener voltage; Iz – Zener current; IL – load current.

## MODEL GRAPH

### A. Line regulation (Vin vs Vo)

<img width="1600" height="903" alt="WhatsApp Image 2026-11-29 at 16 05 20" src="https://github.com/user-attachments/assets/f9390660-fd74-4382-96df-b862db63f606" />


**Figure 5:** Line regulation characteristics

### B. Load regulation (RL vs Vo)

<img width="1600" height="869" alt="WhatsApp Image 2026-11-27 at 21 21 18 (1)" src="https://github.com/user-attachments/assets/ef07f2b7-cdb6-422e-8939-60467903fd0a" />

**Figure 6:** Load regulation characteristics

## RESULT

Thus, the Zener diode was used as a voltage regulator, and its line regulation and load regulation characteristics were obtained.

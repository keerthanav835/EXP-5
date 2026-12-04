# EXPERIMENT NO. 5 – ZENER DIODE AS VOLTAGE REGULATOR

| Name: keerthana V | | Reg No:26011011 | |
|---|---|---|---|
| Date:4/12/2026 | 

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
<img width="1600" height="871" alt="image" src="https://github.com/user-attachments/assets/b6a921eb-8f00-4a15-a965-4dabf4bd0d21" />

### B. Load regulation

<img width="1600" height="1062" alt="image" src="https://github.com/user-attachments/assets/cf0f0a74-ab2d-4637-8d27-619b0d5ce1a5" />

## SIMULATION USING PROTEUS

Build the Zener regulator circuit in Proteus using the 1N4735A, the series resistor and the load. Vary the input voltage (line regulation) and the load resistance (load regulation), and paste screenshots showing the meter readings.

### A. Line regulation – simulation
<img width="1045" height="423" alt="Screenshot 2026-12-04 210931" src="https://github.com/user-attachments/assets/d6c59b6a-03e9-4137-bd42-4217de6bdaff" />

### B. Load regulation – simulation

<img width="1045" height="423" alt="Screenshot 2026-12-04 210931" src="https://github.com/user-attachments/assets/37dd49c1-293e-4b90-99c1-4a8efc035736" />

## TABULATION
line regulation

<img width="1600" height="1044" alt="image" src="https://github.com/user-attachments/assets/79d904e0-0dd0-4802-9346-fcbcfd7fde08" />

 load regulation
 
 <img width="1600" height="1239" alt="image" src="https://github.com/user-attachments/assets/5b777287-c0b6-4af4-9642-3aa0cac56e74" />


## FORMULAE

- **% Line regulation = (ΔVo / ΔVin) × 100**
- **% Load regulation = (VNL − VFL) / VFL × 100**
- **Series resistance Rs = (Vin − Vz) / (Iz + IL)**

ΔVo – change in output voltage; ΔVin – change in input voltage; VNL – no-load output voltage; VFL – full-load output voltage; Vz – Zener voltage; Iz – Zener current; IL – load current.

## MODEL GRAPH

### A. Line regulation (Vin vs Vo)

<img width="1600" height="996" alt="image" src="https://github.com/user-attachments/assets/890e10d4-991c-4437-a650-7f10c6ca9937" />

### B. Load regulation (RL vs Vo)

<img width="1600" height="1041" alt="image" src="https://github.com/user-attachments/assets/182a24e1-5540-448e-9c32-1dbaf76d1f1e" />


## RESULT

Thus, the Zener diode was used as a voltage regulator, and its line regulation and load regulation characteristics were obtained.

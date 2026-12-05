# EXPERIMENT NO. 5 – ZENER DIODE AS VOLTAGE REGULATOR

| **Name:** | | **Reg. No.:** | |
|---|---|---|---|
| **Date:** | | **Batch / Section:** | |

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


<img width="832" height="527" alt="image" src="https://github.com/user-attachments/assets/7c3ed342-e71b-4510-8771-40e3341bfc7d" />


**Figure 1:** Zener voltage regulator – line regulation

### B. Load regulation

<img width="830" height="550" alt="image" src="https://github.com/user-attachments/assets/f487d437-3b54-4139-949f-13cf4d27e73d" />

**Figure 2:** Zener voltage regulator – load regulation

## SIMULATION USING PROTEUS

Build the Zener regulator circuit in Proteus using the 1N4735A, the series resistor and the load. Vary the input voltage (line regulation) and the load resistance (load regulation), and paste screenshots showing the meter readings.

### A. Line regulation – simulation

<img width="657" height="847" alt="image" src="https://github.com/user-attachments/assets/b0b529eb-645c-4f7f-a23e-f265e32b8b14" />

**Figure 3:** Proteus simulation – line regulation

### B. Load regulation – simulation

<img width="495" height="637" alt="image" src="https://github.com/user-attachments/assets/ca8080dd-8d89-43de-a1a5-2ddc0d30e6f4" />

**Figure 4:** Proteus simulation – load regulation

## TABULATION

### A. Line regulation (RL = ___2000_____ Ω, constant)
<img width="336" height="332" alt="Screenshot 2026-12-05 141357" src="https://github.com/user-attachments/assets/c00838c7-a8b9-43c3-a504-67d02d4ba764" />


### B. Load regulation (Vin = ___30_____ V, constant )

<img width="357" height="323" alt="Screenshot 2026-12-05 141406" src="https://github.com/user-attachments/assets/1d9279ff-36eb-4dcb-8580-c79594a0aaea" />

## FORMULAE

- **% Line regulation = (ΔVo / ΔVin) × 100**
- **% Load regulation = (VNL − VFL) / VFL × 100**
- **Series resistance Rs = (Vin − Vz) / (Iz + IL)**

ΔVo – change in output voltage; ΔVin – change in input voltage; VNL – no-load output voltage; VFL – full-load output voltage; Vz – Zener voltage; Iz – Zener current; IL – load current.

## MODEL GRAPH

### A. Line regulation (Vin vs Vo)


<img width="641" height="387" alt="Screenshot 2026-12-05 140914" src="https://github.com/user-attachments/assets/8a1a92dd-d601-4195-bdb9-0ab6714c0ea7" />

**Figure 5:** Line regulation characteristics

### B. Load regulation (RL vs Vo)

<img width="656" height="395" alt="Screenshot 2026-12-05 141049" src="https://github.com/user-attachments/assets/b14f1781-6c25-430b-b748-d55ac0f491d4" />

**Figure 6:** Load regulation characteristics

## RESULT

Thus, the Zener diode was used as a voltage regulator, and its line regulation and load regulation characteristics were obtained.

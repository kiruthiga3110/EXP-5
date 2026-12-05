# EXPERIMENT NO. 5 – ZENER DIODE AS VOLTAGE REGULATOR

| **Name:** |Kiruthiga B | **Reg. No.:** |26018327 |
|---|---|---|---|
| **Date:** |28/11/2026 | **Batch / Section:** |26ODJ166 |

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

<img width="1536" height="642" alt="WhatsApp Image 2026-12-05 at 9 29 18 PM" src="https://github.com/user-attachments/assets/c43ae471-76b1-4d5f-8310-27c1bbbf782f" />


**Figure 1:** Zener voltage regulator – line regulation

### B. Load regulation

<img width="1536" height="653" alt="WhatsApp Image 2026-12-05 at 9 29 28 PM" src="https://github.com/user-attachments/assets/4c11e954-67c0-4bd2-b31b-2d285c55da78" />


**Figure 2:** Zener voltage regulator – load regulation

## SIMULATION USING PROTEUS

Build the Zener regulator circuit in Proteus using the 1N4735A, the series resistor and the load. Vary the input voltage (line regulation) and the load resistance (load regulation), and paste screenshots showing the meter readings.

### A. Line regulation – simulation

<img width="1283" height="902" alt="Screenshot 2026-11-30 101501" src="https://github.com/user-attachments/assets/af7a4cac-1226-4bd9-965d-4a1f04762efd" />


**Figure 3:** Proteus simulation – line regulation

### B. Load regulation – simulation

<img width="1255" height="842" alt="Screenshot 2026-11-30 102817" src="https://github.com/user-attachments/assets/bd3b2c23-aaa1-4065-808b-bd9302b6a076" />


**Figure 4:** Proteus simulation – load regulation

## TABULATION

<img width="1536" height="723" alt="WhatsApp Image 2026-12-05 at 9 29 38 PM" src="https://github.com/user-attachments/assets/93828e09-4c0f-4801-8736-ec2ff374c38d" />

<img width="1536" height="663" alt="WhatsApp Image 2026-12-05 at 9 29 49 PM" src="https://github.com/user-attachments/assets/5d9b55a6-d557-4fbf-8aa5-dc11846e5c63" />


## FORMULAE

- **% Line regulation = (ΔVo / ΔVin) × 100**
- **% Load regulation = (VNL − VFL) / VFL × 100**
- **Series resistance Rs = (Vin − Vz) / (Iz + IL)**

ΔVo – change in output voltage; ΔVin – change in input voltage; VNL – no-load output voltage; VFL – full-load output voltage; Vz – Zener voltage; Iz – Zener current; IL – load current.

## MODEL GRAPH

### A. Line regulation (Vin vs Vo)
<img width="1200" height="544" alt="WhatsApp Image 2026-11-28 at 9 59 21 PM (1)" src="https://github.com/user-attachments/assets/8571c5f6-69cd-44d3-9c58-a2c54dda29ad" />




**Figure 5:** Line regulation characteristics

### B. Load regulation (RL vs Vo)
<img width="1200" height="462" alt="WhatsApp Image 2026-11-28 at 10 00 08 PM" src="https://github.com/user-attachments/assets/9ff69615-316b-4ed9-9b3b-5db3e8d00155" />



**Figure 6:** Load regulation characteristics

## RESULT

Thus, the Zener diode was used as a voltage regulator, and its line regulation and load regulation characteristics were obtained.

# Design

## Precharge
The purpose of the Precharge module is to charge an output capacitance (e.g. DC-Link capacitor) up to the bus voltage while limiting current draw. To achieve this, a **current controlled Buck converter** is implemented. The following design parameters were defined:
-  Nominal DC voltage: V<sub>DC</sub> = 48V
-  Maximum Precharge Current: I<sub>PC</sub> = 5A
-  Maximum Bypass Current: I<sub>BP</sub> = 30A
-  Switching Frequency: f<sub>s</sub> = 1MHz
### Inductor
To minimize inductor size, the Buck converter should operate in **Continuous Conduction Mode (CCM)**. To achieve this, the following condition has to be met:

$$
\Delta i_{\text{pp,max}} = 2\cdot I_{PC} = 10A
$$

$$
\Delta i_{pp} = \max_{D}\left(\dfrac{DT_\text{s}(V_{in}-V_{out})}{L}\right) =  \max_{D}\left(\dfrac{D(1-D)}{f_\text{s}L}V_{in}\right) = \dfrac{0.5(1-0.5)}{f_sL}V_{in}
$$

$$
\iff L_{\text{min}} = \dfrac{0.25}{f_\text{s}\Delta i_{\text{pp,max}}}V_{in} = 1.2\mu H
$$

A 2.2μH coil was used ([74439324022](https://www.we-online.com/components/products/datasheet/74439324022.pdf?srsltid=AfmBOopu9dpYInbgitDAxGzem45oWsTCEGY7fX9r436iU5Aej6WE8H7A)). Its saturation current is I<sub>SAT,30%</sub> = 4.8A.

### Power Switches
For the Bucks rectifier, a Schottky diode with the following parameters was used ([MBR15200S](https://www.smc-diodes.com/propdf/MBR15200S%20N1338%20REV.B.pdf)):
| Parameter | Symbol | Value |
| --------- | ------ | ----- |
| DC Blocking Voltage | V<sub>R</sub> | 200V |
| Average Forward Current | I<sub>F(AV)</sub> | 15A |
| Peak Forward Current | I<sub>FSM</sub> | 250A |

For the Bucks High side switch, who back-to-back GaN-HEMTs were used, to enable reverse blocking. The HEMT used is the [EPC2304](https://epc-co.com/epc/Portals/0/epc/documents/datasheets/EPC2304_datasheet.pdf)
| Parameter | Symbol | Value |
| --------- | ------ | ----- |
| DC Blocking Voltage | V<sub>DS</sub> | 200V |
| Repetitive Peak Voltage | V<sub>DS,PK</sub> | 240V |
| Average Forward Current | I<sub>D</sub> | 133A |
| Peak Forward Current | I<sub>D,PK</sub> | 260A |

### Overcurrent Protection (OCP) 

The design of the OCP focuses on protecting the Power Transistors from permanent damage due to an over current condition. According to EPCs [Reliability Test Report](https://epc-co.com/epc/portals/0/epc/documents/product-training/Reliability%20Report%20Phase%2011.pdf), all tested devices have short circuit withstand times of **>5µs**.
> **Note:** Even though the EPC2304 was not tested, a minimum short circuit withstand time of 5µs is assumed.

The maximum delay between the over current condition occurring and the Transistors turning off has to be  t<sub>pd</sub> < 5µs. The Delay consists of:
| Component | Bandwidth / Spec | Delay (t<sub>pd</sub>) |
|------------|------------------|------------|
| Current Sensor | 1 MHz | 0.8 µs (5τ) |
| Differential Amplifier | GBW = 1 MHz | 0.8 µs |
| Non-Inverting Amplifier | BW = 10 MHz | 80 ns |
| Comparator | With deglitch capacitor | 1 µs |
| D-FF | CLK → Q | 7 ns |
| 2× OR-Gate | — | 12 ns |
| Programmable Gate | — | 6 ns |
| Gate Driver | — | 45 ns |

With this, the theoretic propagation delay should be t<sub>pd, max</sub> < 3µs.

## Bypass

## Digital I/O

## Current Monitor Output
The module outputs the measured current as an analog output with a gain of $G = 82.5\tfrac{mV}{A}$.

***

# OCP Evaluation

## OC Threshold

Noise on the current measurement makes accurate threshold determination impossible.  
However, the threshold is **certainly above 12.5 A**.

---

## OC Propagation Delay (OC PC Delay)

### Measurement Procedure
Without an exact OCP Threshold, we measure the **propagation delay** from **after the comparator** to **gate-low**,  
then **add theoretical delay**. The Tests are performed **after removing the deglitch capacitor**.

### Measurement Results

- **Measured propagation delay (after comparator → gate-off):** 70 ns  
- **Expected total delay:** ≈ 2 µs

---

## E-Stop and Disable Delay

*(No measurement data provided.)*

---

# Precharge Tracking

### Setup

- Input: **30 V** DC power supply  
- Output: **6 F capacitor bank** with **15 Ω resistor** in parallel  
- Load: nearly constant (essentially a short circuit)  
- Reference step: **3 A**  
- Controller gains:  
  - K<sub>P</sub> = 0.01
  - K<sub>I</sub> = 1


<img width="1334" height="902" alt="Tracking" src="https://github.com/user-attachments/assets/c36c9d2b-fa9f-40e8-bfe7-adcdaf95af4d" />


### Observations

- Controller **tracks the reference** even with weak gains.  
- Increasing gains could **damage the device**, since OCP functionality is **not yet verified**.  
- **Sawtooth error** may result from **aliasing of ripple current**, which can be reduced by using a **larger inductor**.

### Notes

- An **offset of 0.35 A** was applied empirically.  
- Likely due to **zero-current reference voltage error**, causing the **difference amplifier to clamp to zero**.

---

## Continuous Precharge

### Setup

Same setup as used for **Precharge Tracking**.

### Results

After a few seconds of Precharging, the Bucks Schottky rectifier fails, leading to a **short circuit between the switching node and GND**. The failure is permanent. This failure is likely caused by a decrease in inductance of the Buck coil due to thermal effects and the low saturation current leading to larger current spikes. Those repeating current spikes then destroy the Schottky rectifier. This issue can be solved by increasing the coils physical size reducing thermal effects. Increasing Saturation current is also a good idea to reduce current spikes.


---

## Thermal, Accuracy, and Ripple

*(Section not yet detailed.)*

---

## Continuous Bypass Thermal

### Setup
A large resistive load (~1Ω) was connected at the output terminal. Then, the bypass FETs are closed and current starts flowing. The temperature is measured using a FLIR camera. No cooler is used.

| Continuous Bypass 10A | 5s Bypass 20A |
|----------|----------|
| ![Continuous Bypass 10A](https://github.com/user-attachments/assets/0289b08f-a63c-4897-a293-6e67b504889e) | ![5s Bypass 20A](https://github.com/user-attachments/assets/7ca6626f-5266-4394-aa17-30c13c62142c) |


### Results
At a continuous current of  10A, the temperature settles at ~55°C. At 20A, the temperature quickly rises above 100°C. So, for continuous bypass at >20A, a cooler is needed.

---
## Isolation Test
### Procedure
Use Insulation Tester at inceasing Voltages between the two isolated GNDs. For each voltage (125V, 250V, 500V, 1kV), the insulation voltage is applied for 5s. At 1kV, a continuous test of 1min is also performed.
### Results
For each of the tested Voltages, the Insulation Resistance stays at **>2MΩ**. For the continuous test, the insulation resistance never decreased below **1.7MΩ**.


## Possibly Destructive Tests
- Startup sequence (**PWR before CTRL**)
- Maximum input voltage
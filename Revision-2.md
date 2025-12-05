# Design
## Improvements
### Current Sensing (CS)
The CS in Revision 1 had the issue, that the Zero-Current Offset Voltage (ZCV) was incorrect, leading to inaccurate results at small currents, which was especially noticable for the Precharge (PC) operation. To avoid this, the Sensor output is not processed through a differential amplifier anymore, but the ZCV is sampled at startup. Additionally, the current sensor was replaced. The module now uses the [TMCS1133](https://www.ti.com/lit/ds/symlink/tmcs1133.pdf).
### Over-Current Protection (OCP)
Since the OCP in Revision 1 was most likely too slow, we aimed to improve the reaction time for Revision 2. The TMCS1133 features an integrated OCP output that asserts during an over-current event with a maximum propagation delay of only 250 ns.

# Testing

## Precharge Tracking

### Setup

- Input: **5 V** DC power supply  
- Output: **1Ω Resistor**  
- Reference step: **3 A**  
- Controller gains:  
  - K<sub>P</sub> = 0.01
  - K<sub>I</sub> = 5

<img width="1333" height="600" alt="image" src="https://github.com/user-attachments/assets/b9cdc3f6-686d-495b-b6ae-295ed2638498" />

### Observations

- Controller **tracks the reference**.
- Even with more aggressive gains, **no overshoot** can be seen  
- Increasing gains could **damage the device**, since OCP functionality is **not yet verified**.  
- **No Steady-State Error**.

### Notes

- Measuring the current with a current probe, the error is **<100mA**. 


## Current Sensing (CS)

<img width="1333" height="1099" alt="image" src="https://github.com/user-attachments/assets/79f41013-6c80-4784-9c86-ea2c08c51ba7" />

## Inrush Current

As it turns out, having a Schottky Diode as synchronous rectifier, leads to higher inrush current when running the standard PI controller. This is due to the minimum on time for the Gatedriver being 24ns. At this operating point, the current would rise to about 15A (simulated) and then drop down again after a few milliseconds. Having a Diode with a larger forward voltage makes this peak smaller but does not completely get rid of it. However, with the diode in the initial design, the measured peak current does not exceed 2A.



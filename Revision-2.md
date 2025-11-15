# Design
## Improvements
### Current Sensing (CS)
The CS in Revision 1 had the issue, that the Zero-Current Offset Voltage (ZCV) was incorrect, leading to inaccurate results at small currents, which was especially noticable for the Precharge (PC) operation. To avoid this, the Sensor output is not processed through a differential amplifier anymore, but the ZCV is sampled at startup. Additionally, the current sensor was replaced. The module now uses the [TMCS1133](https://www.ti.com/lit/ds/symlink/tmcs1133.pdf).
### Over-Current Protection (OCP)
Since the OCP in Revision 1 was most likely too slow, we aimed to improve the reaction time for Revision 2. The TMCS1133 features an integrated OCP output that asserts during an over-current event with a maximum propagation delay of only 250 ns.

# Testing


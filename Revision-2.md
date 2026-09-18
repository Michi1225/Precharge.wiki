# I2C Communication
After startup, the master must wait for the first time the Precharge module asserts the interrupt pin (nINT) to communicate. After each transmission, the master must append the LSB of a CRC32 of all data bytes (excluding register address byte).

## Input Registers
Through the input registers, the I2C Master can configure the Precharge operation. The following registers are implemented:
### Overview
|Register Address| Name | Data Type | Default Value | Unit | Description |
|-----|-----|-----|-----|-----|-----|
|`0x00 - 0x03` | PC_TRACKING_CURRENT | `float` | 1 | A | Set the Precharge tracking current|
|`0x04 - 0x07` | PC_WD_TIMEOUT | `uint32_t` | 1'000'000 | μs | Set the Precharge timeout|
|`0x08` | PC_CLR_FLT | `uint8_t` | 0 | - | Reset Faults |
|`0x09 - 0x0C` | PC_OC_THRESHOLD_PC | `float` | 10 | A | Set the Precharge Overcurrent Threshold|
|`0x0D - 0x10` | PC_OC_THRESHOLD_BP | `float` | 50 | A | Set the Bypass Overcurrent Threshold|

### 0x01 - 0x03 PC_TRACKING_CURRENT
Through this register the master can configure the precharge current setpoint. Any value between 0A and 5A is acceptable. Increase this value if loads with high startup current need to be supplied. Recommended value for moderate loads: 3A.

### 0x04 - 0x07 PC_WD_TIMEOUT
This register sets the Precharge timeout, the time after which the precharge module throws an error if the precharge operation has not completed successfully. This register can hold values between 0 and 5'000'000μs. Increase this value if larger capacitive loads need to be supplied. Recommended value for moderate loads: 3'000'000μs.

### 0x08 PC_CLR_FLT
Setting this register to `0x5D` to reset any present faults. A fault clear command is only accepted, if the enable pin is held low.

### 0x09 - 0x0C PC_OC_THRESHOLD_PC

### 0x0D - 0x10 PC_OC_THRESHOLD_BP

## Output Registers

### Overview
|Register Address:Bit| Name | Data Type | Unit | Description |
|-----|-----|-----|-----|-----|
|`0x00:0` | PC_PRECHARGING | `bool` | - | Indicates the module is currently precharging|
|`0x00:1` | PC_READY | `bool` | - | Indicates the module has successfully initialized correctly|
|`0x00:2` | PC_DONE | `bool` | - | Indicates the precharge operation has completed successfully |
|`0x00:3` | PC_HW_OC_FLT | `bool` | - | A Hardware Overcurrent Fault has occurred|
|`0x00:4` | PC_SW_OC_FLT | `bool` | - | A Software Overcurrent Fault has occurred|
|`0x00:5` | PC_WD_TIMEOUT_FLT | `bool` | - | The Precharge operation has timed out|
|`0x00:6` | PC_INIT_FAILED | `bool` | - | The module has failed initialization. Restart the module.|
|`0x00:7` | PC_ESTOP| `bool` | - | Emergency Stop is active|
|`0x01 - 0x04` | PC_LAST_DURATION | `uint32_t` | μs | The time in μs, that the last precharge operation has taken|
|`0x05 - 0x08` | PC_PC_MAX_CURRENT | `float` | A | Maximum measured current in the last precharge operation|
|`0x09 - 0x0C` | PC_BP_MAX_CURRENT | `float` | A | Maximum measured current in the Bypass operation|
|`0x0D - 0x10` | PC_SETPOINT | `float` | A | The Precharge current setpoint|
|`0x11 - 0x14` | PC_WD_TIMEOUT | `uint32_t` | μs | The timeout, after which precharge operation fails with a WD error|
|`0x15 - 0x18` | PC_OUTPUT_VOLTAGE | `float` | V | Measured Output Voltage: Not used in Revision 2.0|
|`0x19` | PC_TEMP | `uint8_t` | °C | Module Temperature: Not used in Revision 2.0|
|`0x20 - 0x23` | PC_OC_THR_PC | `float` | A | Hardware overcurrent setpoint in precharge mode|
|`0x24 - 0x27` | PC_OC_THR_BP | `float` | A | Hardware overcurrent setpoint in bypass mode|



 



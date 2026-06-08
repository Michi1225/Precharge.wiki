# I2C Communication
After startup, the master must wait for the first time the Precharge module asserts the interrupt pin (nINT) to communicate.

## Input Registers
Through the input registers, the I2C Master can configure the Precharge operation. The following registers are implemented:
|Register Address| Name | Data Type | Default Value | Unit | Description |
|-----|-----|-----|-----|-----|-----|
|`0x00 - 0x03` | PC_TRACKING_CURRENT | `float` | 1 | A | Set the Precharge tracking current|
|`0x04 - 0x07` | PC_WD_TIMEOUT | `uint32_t` | 1'000'000 | μs | Set the Precharge timeout|
|`0x08` | PC_CLR_FLT | `uint8_t` | 0 | - | Reset Faults |
|`0x09 - 0x0C` | PC_OC_THRESHOLD_PC | `float` | 10 | A | Set the Precharge Overcurrent Threshold|
|`0x0D - 0x10` | PC_OC_THRESHOLD_BP | `float` | 50 | A | Set the Bypass Overcurrent Threshold|

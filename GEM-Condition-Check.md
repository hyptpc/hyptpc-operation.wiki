## Setup
<div align="center">
     <img src="https://github.com/hyptpc/hyptpc-operation/blob/main/fig/gem_condition_setup.jpeg" width="70%"/>
</div>

## Procedure
### 1. Voltage Verification with GEM Connected
After connecting all channels of the divider to the GEM (Dsub cables), apply 50 µA again to V<sub>GEM</sub>.
Then, switch each channel on and off one by one and measure the voltage at the corresponding test point.

The purpose of this step is to confirm that the voltages remain consistent for all channels even after the GEM is connected.
If a channel shows a significantly different voltage compared to the expected value, it may indicate a connection issue or a problem in the GEM.

### 2. Applying HV to GEM
Before applying HV, first ensure that all GEM segments are turned on.

Once this is confirmed, apply high voltage (HV) to the GEM using the V–I relation obtained earlier as a reference.

During this step, the spark monitor must be enabled.
* Typically, no sparks occur before reaching **300 µA**.
* If a spark is observed, immediately lower the voltage and consult with a supervisor before proceeding.
* Spark monitoring should be performed using both the oscilloscope and the scaler for about 1–2 minutes to ensure stability.

⚠️ **Caution**
* Before applying HV, always check that:
  * V<sub>Gate+</sub>, V<sub>Gate–</sub>, V<sub>Gate0</sub> and V<sub>FB</sub> are properly connected
  * All connectors (except the cathode) are properly connected
  * GEM connectors are firmly seated
  * Double check all connections together with a colleague.
Never perform this step alone, as mistakes can easily occur.
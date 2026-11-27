## Setup (w/o Gate Pulser)
<div align="center">
     <img src="https://github.com/hyptpc/hyptpc-operation/blob/main/fig/wo_pulser.jpeg" width="50%"/>
</div>

## Process
After applying HV to the GEM, the next step is to apply high voltage to the cathode, enabling full HypTPC operation.

Please use the below sheet when you apply HV.

https://docs.google.com/spreadsheets/d/1c3vMUGY0VyrpRtGrgLXDDClO7CKA6mexh8HbEEwpnjI/edit?gid=0#gid=0

### 1. NARVAL DAQ Initialization
Before operation, perform the HypTPC DAQ initialization to confirm that the system status is stable.

[HypTPC DAQ Manual (PDF)](https://github.com/hyptpc/hyptpc-operation/blob/main/fig/HypTPC_DAQ_Manual_v20240116.pdf)

**DAQ Initialization Parameters**
* Gate width: 13.6 µs
* Time bucket: 170

Set the parameters as above and complete the initialization.

**Pulse Check**

After initialization, verify that all pads show normal pulse shapes.
* A proper initialization will result in pedestal values close to 500.
* If some pads show abnormal pulse values (as in the figure below), the initialization has not been successful.
* In such a case, repeat the initialization until all pedestal values are around 500 and the pulse shapes are stable.

**Initialiation failed**
<div align="center">
     <img src="https://github.com/hyptpc/hyptpc-operation/blob/main/fig/initial_fail.png" width="70%"/>
</div>

**Initialization succeeded**
<div align="center">
     <img src="https://github.com/hyptpc/hyptpc-operation/blob/main/fig/initial_succeed.png" width="70%"/>
</div>

### 2. Stepwise HV Application
Use the table below as a reference for the typical stepwise application (K1.8BR Log Book #17 p79):
|V<sub>Cathode</sub> (V)| I<sub>Cathode</sub> (uA) | V<sub>GEM</sub> (V)| I<sub>GEM</sub> (uA)| 
|:----------------------:|:--------------:|:--------------:|:--------------:|
| 3000| 40.1|390|7.29|
|3000| 39.7|410|10.08|
|3000| 33.6|816|66.39|
|3000|27.3|1221|122.76|
|3000|24.3|1422|150.82|
|3000|21.1|1623|178.94|
|3000|19.9|1703|190.15|
|3000|18.7|1783|201.39|
|3000|17.5|1863|212.63|
|3000|16.3|1943|223.88|
|3000|15.0|2023|235.15|
|3000|13.8|2103|246.42|
|3000|12.6|2182|257.57|
|3000|12.0|2222|263.20|
|10672|129.7|2222|145.05|
|10712|129.8|2262|150.08|
|10752|129.8|2302|155.16|
|10791|129.8|2341|160.04|
|10807|129.8|2357|162.06|
|10823|129.8|2373|164.09|
|10839|129.8|2389|166.11|
|10847|129.8|2397|167.12|

For full HypTPC operation, the voltage difference between V<sub>GEM</sub> and V<sub>Cathode</sub> should be set to **8450 V**, which corresponds to an electric field of **130 V/cm** in the drift volume.

**Cathode Voltage Control Procedure**

When ramping up the GEM voltage step by step, the V<sub>Cathode</sub> should initially be fixed at 3000 V.
* In the TPC HV control, set Cathode Lock = ON.
* Then set V<sub>Cathode</sub> = 3000 V.
<div align="center">
     <img src="https://github.com/hyptpc/hyptpc-operation/blob/main/fig/vcat_3000.png" width="70%"/>
</div>

After the V<sub>GEM</sub> have been set, switch to the final operating condition that matches the required E-field.
* Turn Cathode Lock = OFF.
* In this mode, the V<sub>Cathode</sub> is automatically calculated based on the applied VGEM,
so that the correct voltage difference is maintained.
<div align="center">
     <img src="https://github.com/hyptpc/hyptpc-operation/blob/main/fig/vcat_130.png" width="70%"/>
</div>






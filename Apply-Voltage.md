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
Use the table below as a reference for the typical stepwise application (K1.8BR Log Book #4 p119):
|V<sub>Cathode</sub> (V)| V<sub>GEM</sub> (V)|
|:----------------------:|:--------------:|
| 3000| 0|
|3000| 405|
|3000| 805|
|3000|1204|
|3000|1600|
|3000|1994|
|3000|2073|
|3000|2151|
|3000|2229|
|3000|2268|
|3000|2308|
|3000|2347|
|3000|2386|
|5000|2386|
|10836|2386|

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






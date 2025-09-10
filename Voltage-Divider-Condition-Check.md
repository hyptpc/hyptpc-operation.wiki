## Setup
<div align="center">
     <img src="https://github.com/hyptpc/hyptpc-operation/blob/main/fig/divider_check_setup.jpeg" width="50%"/>
</div>

## Process
### 1. Resistor Chain
The HypTPC consists of a triple-GEM system, where the applied voltage to each stage is controlled by a resistor chain. Before applying high voltage directly to the HypTPC, the resistance values are measured. The typical values are shown below (K1.8BR Log Book #3, p.162).
<div align="center">
     <img src="https://github.com/hyptpc/hyptpc-operation/blob/main/fig/divider_resistance.png" width="15%"/>
</div>

### 2. Check All Voltage Divider Channels Prior to GEM Operation
Before the voltages are applied to each GEM segment, all channels of the voltage divider must be checked to ensure they are working properly.
Set V<sub>GEM</sub> such that the Imon value is 50 µA. The typical voltage values for each section are as follows:
* Top GEM: 3.6 – 3.7 V
* Middle GEM: 2.4 – 2.5 V
* Bottom GEM: 2.4 – 2.5 V

⚠️ **Caution**  
When measuring the voltage, only turn on the target segment and keep all other segments turned off.

### 3. V–I Relation Measurement
Next, turn on the divider channels and measure the voltage–current (V–I) relation.
This step is necessary to determine which VGEM value should be applied in order to achieve the desired current through the GEM.

When the divider is connected to the TPC, the system behaves as a parallel circuit. Therefore, the current measured at the divider is not identical to the actual current flowing through the GEM.

In typical TPC operation, we supply about 300 µA to the GEM.
However, applying 300 µA all at once is risky, so the current should be increased gradually from lower values.
The purpose of this measurement is to establish a reference curve.

The typical values are shown below (note: small differences of a few volts may occur).
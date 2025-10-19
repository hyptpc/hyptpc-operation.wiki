## Setup
<div align="center">
     <img src="https://github.com/hyptpc/hyptpc-operation/blob/main/fig/divider_check_setup3.png" width="70%"/>
</div>

## Voltage Divider Schematic
<div align="center">
     <img src="https://github.com/hyptpc/hyptpc-operation/blob/main/fig/divider_schematic.png" width="50%"/>
</div>

## Process
### 1. Resistor Chain
The HypTPC consists of a triple-GEM system, where the applied voltage to each stage is controlled by a resistor chain. Before applying high voltage directly to the HypTPC, the resistance values are measured. The typical values are shown below (K1.8BR Log Book #3, p.162).
<p align="center">
  <img src="https://github.com/hyptpc/hyptpc-operation/blob/main/fig/divider_resistor2.png" width="30%">
  <img src="https://github.com/hyptpc/hyptpc-operation/blob/main/fig/resistor_check.png" width="45%">
</p>


### 2. Check All Voltage Divider Channels Prior to GEM Operation
<div align="center">
     <img src="https://github.com/hyptpc/hyptpc-operation/blob/main/fig/divider_voltage_check.png" width="50%"/>
</div>
Before the voltages are applied to each GEM segment, all channels of the voltage divider must be checked to ensure they are working properly.
Set V<sub>GEM</sub> such that the Imon value is 50 µA. The typical voltage values for each section are as follows:

* Top GEM : 3.6 – 3.7 V
* Middle GEM : 2.4 – 2.5 V
* Bottom GEM : 2.4 – 2.5 V

⚠️ **Caution**  
* When measuring the voltage, only turn on the target segment and keep all other segments turned off.
* When checking with a multimeter at the test pin, make sure to press the probe firmly.
If the contact is too weak, the voltage reading may not be reliable.

### 3. V–I Relation Measurement
Next, turn on the divider channels and measure the voltage–current (V–I) relation.
This step is necessary to determine which VGEM value should be applied in order to achieve the desired current through the GEM.

When the divider is connected to the TPC, the system behaves as a parallel circuit. Therefore, the current measured at the divider is not identical to the actual current flowing through the GEM.

In typical TPC operation, we supply about 300 µA to the GEM.
However, applying 300 µA all at once is risky, so the current should be increased gradually from lower values.
The purpose of this measurement is to establish a reference curve.

The typical values are shown below. (K1.8BR Log Book #5 p44 - p45)

⚠️ **Note**
* Small variations of a few volts may occur.


| V<sub>GEM</sub> (V)| I<sub>GEM</sub> (µA) |
|:----------------------:|:--------------:|
| 405  | 50  |
| 805  | 100 |
| 1204 | 150 |
| 1601 | 200 |
| 1995 | 250 |
| 2034 | 255 |
| 2074 | 260 |
| 2113 | 265 |
| 2152 | 270 |
| 2191 | 275 |
| 2230 | 280 |
| 2270 | 285 |
| 2309 | 290 |
| 2348 | 295 |
| 2387 | 300 |
| 2395 | 301 |
| 2403 | 302 |
| 2425 | 305 |
| 2440 | 307 | 
| 2448 | 308 |
| 2456 | 309 |
| 2463 | 310 |
| 2471 | 311 |
| 2479 | 312 |
| 2487 | 313 |
| 2495 | 314 |
| 2502 | 315 |
| 2510 | 316 |
| 2518 | 317 |
| 2526 | 318 |
| 2534 | 319 |
| 2541 | 320 |
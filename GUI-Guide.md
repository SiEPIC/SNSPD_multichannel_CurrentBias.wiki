
## Control Tab

<div align="center">
  <img src="./Documentation/images/ctrl.png" alt="Device Manager" width="90%">
  <p><em>Control Tab</em></p>
</div>
<br>


## Steady Mode
- Source steady biasing current at set voltage
- $1 k \Omega$ and $100 k \Omega$ resistors are in series to supply current to the nano-wire with set DAC voltage
- Current read-back on the GUI allows easy current measurement 

*Required User Inputs:*
1. Voltage in V
<br>
(Optional)
2. Timer (Time units: Min, Hour, Day, Month) 
3. Simultaneous Electrometer logging when it is connected with USB TMC

- When the timer is set, the specified channel will supply the set voltage for the set duration

## Sweep Mode
- Hysteresis V-I sweep at set voltage range and voltage step size 
- Quicker sweep can be done by either changing to higher ODR, bigger step size, or smaller range 
  - However, there is tradeoff between time and precision

*Required User Inputs:*
1. Voltage Range (Default: $\pm 1.0 V$, software cap at $\pm 1.5 V$)
2. Step Size (Default: $10 m V$)

**For v1.0 PCB** \
*PCB Component Limit:* Maximum sweep range is *$\pm 1.0 V$*
  - Op-amp's reference voltage is $\pm 2.5 V$ 
  - Maximum positive common mode input voltage that can maintain linearity is $V_{REF+} - 1.5 V = 1.0 V$

Reference voltage will be altered to $5.0V$ for v2.0 PCB 

## ADC ODR Setting 
- Sigma-Delta ADC over-samples and averages out samples to reduce noise
- The lower the Sample per Second (SPS), the less the noise but at the cost of integration time
- Default is set to 10 SPS, which is slightly faster than commercial electrometer's default NPLC settings, but with slightly less precision 
- User can change this SPS setting from the GUI

<div align="center">
  <img src="./Documentation/images/adc_sps.png" alt="Device Manager" width="90%">
  <p><em>ODR settings</em></p>
</div>
<br>

## Calibration Tab

<div align="center">
  <img src="./Documentation/images/calib.png" alt="Device Manager" width="90%">
  <p><em>Calibration Tab</em></p>
</div>
<br>

## Calibration Mode
- Mode for calibrating components that require manual electrometer measurement

Things that require manual calibration:
- ADC system gain calibration (To be implemented)
- Resistors used in current sense and DAC's reference voltage

*Required User Inputs:*
1. $R_{sense}:  1 k Omega \pm 1\%$
2. $R_{gain}: 402 Omega \pm 1\%$
3. $V_{REF_{DAC}} : 2.5 V \pm 0.5\%$

- These values need to be measured with a precise electrometer (e.g. DMM 6500 6.5 digit multimeter)
- If measured value is out of the tolerance, GUI will show an error. Measure again and ultimately swap the resistors

**Non-Volatile Memory (NVM)**
Data stored in NVM last across power cycle (e.g. reboot, power loss, reflashing firmware) \
--> Previous calibrated data can be loaded on every boot
- Fresh firmware will have ideal resistor and reference voltage values, so calibration is not strictly necessary
- However, it is strongly recommended to do 4-wire sense calibration on every channel for precise current sensing

## Calibration

- The resistors and pins specified in the image below need to be calibrated with precision electrometer

<div align="center">
  <img src="./Documentation/images/calib_current_sense.jpeg" alt="Device Manager" width="90%">
  <p><em>Components that need to be calibrated</em></p>
</div>
<br>
<div align="center">
  <img src="./Documentation/images/dac_pins.png" alt="Device Manager" width="90%">
  <p><em>Pin 4 needs to be calibrated</em></p>
</div>
<br>



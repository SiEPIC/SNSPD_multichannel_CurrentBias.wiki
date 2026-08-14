
![PCB](./Documentation/images/pcb.jpg)

**Objective:**

SMU is used for SNSPD to: 
1. Determine switching current (Typically around $3 \mu A$) by hysteresis V-I sweep measurement
2. Source steady biasing current to the nano-wire

However, the commercial SMUs are typically **single channel**, and large sweep range it offers is unnecessary to source what SNSPD needs. 

This quasi-current source provides necessary features for SNSPD biasing with **4 channels** at around 200CAD per assembled PCB. 


**Features:**
- Hysteresis V-I sweep with controllable range (maximum $\pm 1.0 V$) 
    - With $100 k \Omega$ resistor down steam, current will be around $10 \mu A$ at $1.0V$
    - Measurement will be plotted on GUI and also saved as an CSV file 
- Steady biasing current sourcing at set voltage
- 4 channels independently controlled via GUI
- 10nA measurement precision
- ODR settings per channel

**Requires:**
- Assembled PCB 
- 9V / 1A Power Adapter (Current output higher than 1A is also fine)
- Micro USB cable
- Computer 
- $100k \Omega$ Resistor 
- Electrometer (Only for initial calibration)

<br>

## For Users:

**[Hardware & Firmware Architecture](Hardware-Setup)**

**[Firmware Installation](Firmware-Installation)** 

**[GUI Installation](GUI-Installation)** 

**[GUI Guide](GUI-Guide)** 

**[Nix Flake](Nix-Flake)** 



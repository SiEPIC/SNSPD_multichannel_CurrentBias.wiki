
# Overview of the 4-channel SNSPD biasing current source

![PCB](./Documentation/images/pcb.jpg)

#### Objective:

SMU is used for SNSPD to: 
1. Determine switching current (Typically around $3 \mu A$) by hysteresis V-I sweep measurement
2. Source steady biasing current to the nano-wire

However, the commercial SMUs are typically **single channel**, and large sweep range it offers is unnecessary to source what SNSPD needs. 

This quasi-current source provides necessary features for SNSPD biasing with **4 channels** at around 200CAD per assembled PCB. 


#### Features:
- Hysteresis V-I sweep with controllable range (maximum $\pm 1.0 V$) 
    - With $100 k \Omega$ resistor down steam, current will be around $10 \mu A$ at $1.0V$
    - Measurement will be plotted on GUI and also saved as an CSV file 
- Steady biasing current sourcing at set voltage
- 4 channels independently controlled via GUI
- 10nA measurement precision
- ODR settings per channel

#### Requires:
- Assembled PCB 
- 9V / 1A Power Adapter (Current output higher than 1A is also fine)
- Micro USB cable
- Computer 
- $100k \Omega$ Resistor 
- Electrometer (Only for initial calibration)

<br>

[Firmware Installation](Firmware-Installation)

# GUI Instruction

## Connecting to ESP32

## Initial Calibration

For each channel,

- 4-Wire Kelvin measurement on $1000k \Omega$ and $401 \Omega$ resistors
- 2.5V reference voltage measurement 

## ODR Settings

## Steady Mode 

## Sweep Mode

### Hysteresis V-I plot


# Nix flake (For NixOS):

**[Nix installation guide](https://nix.dev/install-nix.html)** \
No need to separately install `uv` or `libusb`

```bash
cd GUI/ 
nix develop 
```
**Nix Flake:**

```bash
cd Firmware/
nix develop

#alias in flake
esp32 #idf.py set-target esp32
b     #idf.py build
f     #idf.py flash

bf    #idf.py build & flash
```

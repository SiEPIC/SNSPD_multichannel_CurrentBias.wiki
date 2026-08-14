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
**GUI Launch:**

**[Nix installation guide](https://nix.dev/install-nix.html)**

No need to separately install `uv` or `libusb`

```bash
cd GUI/
nix develop 
python3 src/gui/main.py 
```
**Firmware Flash:**

```bash
cd Firmware/
nix develop

#alias in flake
esp32 #idf.py set-target esp32
b     #idf.py build
f     #idf.py flash

bf    #idf.py build & flash
```
# MacOS & Linux 

### 1. Install uv python package and project manager
**[uv Installation Guide](https://docs.astral.sh/uv/getting-started/installation)**

### 2. Install `libusb`
- MacOS:

```bash
brew install libusb
```

- Linux (Use distro specific package manager):
```bash
sudo apt install libusb-1.0-0  
```

### 3. Create the Python environment
```bash
cd GUI/ 
uv sync 
```

### 4. Launch GUI
```bash
uv run gui
```
GUI runs locally as an html file \
Default URL: `http://127.0.0.1:8006`

<br>

# Windows

### 1. Open PowerShell and install uv

```bash
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```
### 2. Install driver for ESP32 UART chip
**[CP210x Universal Windows Driver](https://www.silabs.com/software-and-tools/usb-to-uart-bridge-vcp-drivers?tab=downloads)** 


### 3. Open Device Manager and update driver
<div align="center">
  <img src="./Documentation/images/update_driver2.png" alt="Device Manager" width="70%">
  <p><em>Click Update Driver</em></p>
</div>
<br>

<div align="center">
  <img src="./Documentation/images/browse-driver.png" alt="Device Manager" width="70%">
  <p><em>Choose the downloaded driver, and click update</em></p>
</div>

### 4. Create the Python environment

```bash
cd \GUI

uv sync 
```

### 5. Launch GUI
```bash
uv run gui
```
GUI runs locally as an html file \
Default URL: `http://127.0.0.1:8006`

<br>
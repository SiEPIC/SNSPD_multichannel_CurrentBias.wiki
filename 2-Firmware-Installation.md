### Install ESP-IDF Installation Manager (EIM) Application

**[EIM GUI Installation Guide](https://dl.espressif.com/dl/eim/?tab=online)** \
<br>
Download GUI installer file for your device's OS 

### EIM Setup 

1. Open the application
2. Select Easy Installation
3. Choose version `v.5.4.4`
4. Start installation

### Flashing Firmware
1. Go to ESP-IDF Version Management in the application 
2. Open `IDF terminal` by clicking the laptop icon on the left
3. Move to the cloned repository
```bash
cd <YOUR_PATH>/SNSPD_multichannel_CurrentBias/Firmware/
```
4. Build firmware
```bash
idf.py set-target esp32
idf.py build
```
5. Connect laptop and ESP32 with micro USB cable
6. Flash firmware  

**Single USB connection:**
```bash
idf.py flash 
```

**Multiple USB connections:**
Need to specify the USB port with esp32 connection.

| OS | How to find it | Example |
|---|---|---|
| macOS | `ls /dev/tty.*` | `/dev/tty.usbserial-0001` |
| Linux | `ls /dev/tty*` | `/dev/ttyUSB0` |
| Windows | Device Manager → Ports (COM & LPT) | `COM3` |


```bash
idf.py -p <your_port> flash

#e.g. idf.py -p /dev/ttyUSB0 flash
```
<br>

**Linux only**
Need to add group for permission
```bash
sudo usermod -aG dialout $YOUR_USER
```
<br>
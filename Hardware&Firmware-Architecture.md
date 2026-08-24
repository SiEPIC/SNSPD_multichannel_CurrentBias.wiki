## Hardware  Architecture

<div align = "center">

| ![Image 1](./Documentation/images/power_reg.png) | ![Image 2](./Documentation/images/esp32_dev.png) | ![Image 3](./Documentation/images/mix_signal.png) |
|:---:|:---:|:---:|
| Power Regulation Stage | ESP32 | Mixed Signal Stage |

</div>
<br>
<div align = "center">

| ![Image 1](./Documentation/images/power_reg_block_diagram.png) | ![Image 2](./Documentation/images/mix_signal_block_diagram.png) |
|:---:|:---:|
| Power Regulation Block Diagram | Mixed Signal Block Diagram |

</div>
<br>

<div align = "center">

| Component | Type | Driver |
|:---:|:---:|:---:|
| AD5761R | 16-bit Voltage Output DAC | No-OS `ad5761r.h` |
| AD7172-2 | 24-Bit Sigma-Delta ADC | No-OS `ad717x.h` |

*Table 1: DAC & ADC specification*

</div>
<br>
<div align = "center">

| Component | Type | Gain |
|:---:|:---:|:---:|
| INA188IDR | Zero-Drift Instrumentation Amplifier | ≈ 125 <br> *Set by R<sub>gain</sub>* |

*Table 2: Current sense differential op-amp specification*

</div>

## Full-stack Software Architecture

<div align="center"> <img src="./Documentation/images/full_stack_structure.png" alt="Device Manager" width="100%">
  <p><em>Full-stack Software Architecture</em></p>
</div>


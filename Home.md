# Stabilizer

A CPU-based dual-channel fast servo (general purpose PID controller).  It can be controlled by Kasli or work stand-alone with PoE supply.

Design files (schematics, PCB layouts, BOMs) can be found at [Stabilizer/releases](https://github.com/sinara-hw/Stabilizer/releases).

## Overview

Features:
- [STM32H743ZIT6](https://www.st.com/en/microcontrollers/stm32h743zi.html) Microcontroller (Cortex M7, 400MHz)
- Dual 16bit ADC ([LTC2310-16](https://www.analog.com/media/en/technical-documentation/data-sheets/231016f.pdf)) with x2, x5, x10 PGA (2MS/s)
- Two 16bit DACs ([AD5542A](https://www.analog.com/media/en/technical-documentation/data-sheets/ad5512a_5542a.pdf)) with 1us settling time
- Powered from POE, EEM or 12V supply
- EEM connector - can be configured for upstream or downstream operation
- 10/100Base-T Ethernet
- Connectors and mounts for optional AFE module
- IDC connectors for [BNC-IDC](https://github.com/sinara-hw/BNC_IDC/wiki) breakout of microcontroller analog inputs and outputs (3× 16-bit 3.6 MSPS ADC & 2x 12-bit 1MHz DAC)

![Stabilizer](Stabilizer_v1.0_top_small.jpg)

# Firmware

Under development by Quartiq. Dual channel PID and Ethernet already supported. [Github](https://github.com/quartiq/stabilizer)

# AFE mezzanines

[Ultra-low noise current stabilization](https://github.com/oxfordiontrapgroup/stabilizer_current_sense)

[Pounder](https://github.com/sinara-hw/Pounder) - 4ch DDS and 2ch phase detector, primarily targeted at Pound-Drever-Hall locks.

[Homodyner](https://github.com/sinara-hw/Homodyner) - single channel >1GHz version of Pounder based on PLLs instead of DDS

[Stabilizer_Piezo_Driver](https://github.com/sinara-hw/Stabilizer_Piezo_Driver) - A simple 2ch piezo driver.
Stabilizer is CPU-based dual-channel fast servo.
It can be controlled by Kasli or work stand-alone with PoE supply.
Features:
- 400MHz [STM32H743ZIT6](https://www.st.com/en/microcontrollers/stm32h743zi.html)
- dual 16bit [ADC](https://www.analog.com/media/en/technical-documentation/data-sheets/231016f.pdf) with x2, x5, x10 PGA (2MS/s)
- 16bit AD5542A [DAC](https://www.analog.com/media/en/technical-documentation/data-sheets/ad5512a_5542a.pdf) (1us settling time)
- PoE supply
- 10/100Base-T Ethernet
- connectors for optional AFE module
- IDC connectors for IDC-BNC extension for digital IO and microcontroller analog inputs and outputs (3× 16-bit 3.6 MSPS ADC & 2x 12-bit 1MHz DAC).

It is general purpose PID controller. Several AFE extensions are under development.

![Stabilizer](Stabilizer_v1.0_top_small.jpg)

# Firmware

* [Dual channel PID, Ethernet](https://github.com/quartiq/stabilizer)

# AFE mezzanines

[Ultra-low noise current stabilization](https://github.com/oxfordiontrapgroup/stabilizer_current_sense)

[Pounder](https://github.com/sinara-hw/Pounder) - 4ch DDS and 2ch phase detector, primarily targeted at Pound-Drever-Hall locks.

[Homodyner](https://github.com/sinara-hw/Homodyner) - single channel >1GHz version of Pounder based on PLLs instead of DDS

[Stabilizer_Piezo_Driver](https://github.com/sinara-hw/Stabilizer_Piezo_Driver) - A simple 2ch piezo driver.
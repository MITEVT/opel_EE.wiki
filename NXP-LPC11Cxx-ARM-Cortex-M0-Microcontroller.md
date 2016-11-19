## Programming

When the microcontroller starts, its ROM bootloader checks whether PIO0_1 is low during startup. If it is, the microcontroller enters its programming mode. The communication protocol is determined by the pin state of PIO0_3. If PIO0_3 is low, the microcontroller configures CAN and jumps to the CAN ISP code. Otherwise, the microcontroller configures the UART and jumps to the UART ISP code. 

To write to the microcontroller's flash, we use a program called lpc21isp, which interfaces with the UART ISP code and writes the program's bytes.

## 

What UART and CAN baudrate?

Last three bits CAN error
Reset after CAN bit

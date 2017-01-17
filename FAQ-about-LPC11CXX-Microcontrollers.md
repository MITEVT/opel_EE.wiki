## General Questions

### How do I get started and learn how to do things?

First, install the toolchain. You can find instructions on [this page](https://github.com/MITEVT/opel_EE/wiki/Installing-the-ARM-build-toolchain). Then, obtain a breakout or development board with the an LPC, connect it to your computer, and start running through [three tutorial exercises](https://github.com/MITEVT/psychic-guacamole) (blink an LED, echo characters over UART, and do communicate over CAN). You'll find skeleton templates for you to fill out on the `master` branch, and solutions on the `avocados` branch. There are also a number of example programs [here](https://github.com/MITEVT/lpc11cx4-library/tree/master/examples).

### Where is documentation about the LPC?
The holy grails of the LPC11CX2/X4 microcontroller are the [user manual](http://www.nxp.com/documents/user_manual/UM10398.pdf) and [data sheet](http://www.nxp.com/documents/data_sheet/LPC11CX2_CX4.pdf). These two datasheets will tell you the voltage/temperature/current specifications, the various pin function configurations, and how to adjust various register values to make the chip have the functionality you want.

Most of the magic of configuring/interacting with hardware on the LPC was written by employees at NXP. You can find these function definitions in [`lpc11cx4-library/lpc_chip_11cxx_lib`](https://github.com/MITEVT/lpc11cx4-library/tree/master/lpc_chip_11cxx_lib). We link their libraries into all our LPC projects. We've forked their code (see the above link), because we've had to customize a number of libraries and fix a few bugs along the way.

### Why are we using the LPC11X? Why are we use microcontroller rather than computer?

### How to install EVT toolset (KiCad, LPC programmer)?
Again, for the firmware toolchain see [this page](https://github.com/MITEVT/opel_EE/wiki/Installing-the-ARM-build-toolchain). To view and edit PCB layouts and circuit schematics, you'll need the latest version of [KiCAD](http://kicad-pcb.org/). I believe you'll need to pull and configure EVT specific KiCAD libraries, but for more information about that reach out to [us](evt-contact@mit.edu).

## LPC11CX2/X4 Questions

###What is NVIC? What is/how does msTicks get updated?
[NVIC](http://infocenter.arm.com/help/index.jsp?topic=/com.arm.doc.dui0471h/BABJGGFH.html) is a feature of the ARM chip architecture that allows us to program how hardware interrupts are handled. For example, the chip tells time via timer interrupts that fire at regular intervals (e.g. every 10ms). Based on NVIC configuration, when the chip receives this interrupt, it'll know what interrupt-handler function (user code that we write) to call to register and handle the interrupt.

###How do we handle memory allocation for new shared variables? Why shouldn’t we use malloc() in programs for the LPC (or any other microcontroller)?
Various reasons. See a Quora post [here](https://www.quora.com/Why-is-malloc-harmful-in-embedded-systems) and [here]
(https://www.quora.com/Why-should-the-use-of-dynamic-memory-allocation-in-embedded-systems-code-be-avoided). Instead of dynamic allocation, most shared variables (not confined to the scope of a function) are declared `static` or `extern`. There are plenty of examples of this in almost every project, including the tutorials mentioned above.

###How does General-Purpose IO work (e.g. LEDs) on the LPC? How does this translate to port/pin combination?
The LPC11 multiplexes many functions for every single pin, and the user manual is your guide to determining what "mode"/"IO_FUNC" a pin should be configured to in order to act as GPIO. Page 5 and 6 of the datasheet PDF is a quick cheat sheet into the GPIO port/pin combination for every single I/O wire on the chip -- for example, on page 5, you can see that I/O wire 1 (top left) has a PIO2_6 mode, referring to the fact that it could be uses as a GPIO on port 2, pin 6.

###How does programming work? Why did we fork `lsp21isp` library?
Why do I need to press button flip switch

https://github.com/MITEVT/lpc21isp/commit/967a62fc6f30b685e92e59ad88e9a73a45163d2f

When the microcontroller starts, its ROM bootloader checks whether PIO0_1 is low during startup. If it is, the microcontroller enters its programming mode. The communication protocol is determined by the pin state of PIO0_3. If PIO0_3 is low, the microcontroller configures CAN and jumps to the CAN ISP code. Otherwise, the microcontroller configures the UART and jumps to the UART ISP code.

To write to the microcontroller's flash, we use a program called lpc21isp, which interfaces with the UART ISP code and writes the program's bytes.

### Are there coding conventions to follow?
Generally, use common sense.
make sure to put units on variables (e.g. static int time_started_since_tests_ms)
follow library conventions
testing 

### How do I write tests?
Install [Unity](

### How are LPC hardware peripherals configured?
Memory mapping for each hardware peripheral, pointer to struct passed around.

### What is the documentation available for each Opel EE project? How do I contribute?
- doxygen
- source code comments
- github readme
- people

### Are there sample pieces of code for the LPC communicating over SPI? I2C? IsoSPI? CAN?

### How do we determine a suitable UART and CAN baudrate? What is that funky bit of code calculating a baudrate?
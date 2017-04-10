# Overview

The STM32 F3 Interface Board is a PCB designed to help groups doing the robotics projects by having a standard compact board containing the circuitry necessary for control and debug of the robot. The board contains a dual DC motor H-Bridge driver, USB-UART converter and a voltage regulator circuit to furnish 5V to the STM32 Discovery and all 5V devices. There are also 3 headers on the PCB to connect the HC-SR04 Ultrasonic Sensor module (the locations are laid out such that they point towards the front, left and right of the robot once the PCB is mounted to the robot chassis.)

# Known issues

- Users of the Prototype version of the interface board need to populate the SB21 and SB22 solder bridges (you need to connect the copper pads with solder) in order for PA11 and PA12 (your Trigger lines for the ultrasound sensors #1 and 2) to work!! The SB21 and SB22 solder bridge pads are on the BACK of the Discovery F3 board, between the P1 and P2 50-pin headers.

- There are no encoder connections on the Prototype version of the interface board. The encoder outputs should be connected to some unused digital GPIO line on the STM32 Discovery Board. I would recommend using PA2 and PA3 for these connections, as those are being used for the encoder connectors on the Release-0.1 version of the interface board.

- On the "Prototype" (i.e. the first) version of the interface board, some of the lines used for the HC-SR04 ulrasonic distance sensors are also SWD lines used by the ST-Link. If you use these lines (specifically, PA13 which is SWDIO), you will encounter issues flashing code to the STM32 using the ST-Link. To work around this, you need to do the following in **Linux** or **Mac OS X**:

    - First, hold the black RESET button on the Discovery board.
    - Then, type "make load"
    - At first, the following will appear:

    ```bash
    Open On-Chip Debugger 0.10.0
    Licensed under GNU GPL v2
    For bug reports, read
	    http://openocd.org/doc/doxygen/bugs.html
    WARNING: target/stm32f3x_stlink.cfg is deprecated, please switch to target/stm32f3x.cfg
    Info : auto-selecting first available session transport "hla_swd". To override use 'transport select      <transport>'.
    adapter speed: 1000 kHz
    adapter_nsrst_delay: 100
    Info : The selected transport took over low-level target control. The results might differ compared to plain     JTAG/SWD
    none separate
    srst_only separate srst_nogate srst_open_drain connect_deassert_srst
    Info : Unable to match requested speed 1000 kHz, using 950 kHz
    Info : Unable to match requested speed 1000 kHz, using 950 kHz
    Info : clock speed 950 kHz
    Info : STLINK v2 JTAG v16 API v2 SWIM v0 VID 0x0483 PID 0x3748
    Info : using stlink api v2
    Info : Target voltage: 2.891873
    Info : stm32f3x.cpu: hardware has 6 breakpoints, 4 watchpoints
    ```

    - As soon as the following output starts to appear (after roughly a 1-2 second pause):

    ```bash
    Info : accepting 'gdb' connection on tcp/3333
    Info : device id = 0x10036422
    Warn : STM32 flash size failed, probe inaccurate - assuming 256k flash
    Info : flash size = 256kbytes
    undefined debug reason 7 - target needs reset
    0x00000000 in ?? ()
    adapter speed: 1000 kHz
    adapter speed: 1000 kHz
    ```
    RELEASE the Reset button **immediately**

    On **Windows**, when using the ST-Link Utlility, the above issue can be fixed by going to the Target->Settings menu after connecting to the ST-Link, and clicking the "Mode" drop-down menu. Then, select the "Connect Under Reset" option and exit by clicking "OK". 

# Installation

Make sure that the STM32 F3 Discovery Board is installed in a manner that resembles the photos below:

![Prototype](https://github.com/Aghosh993/EL6483_EmbeddedSystems/blob/master/doc_photos/prototype_stm32_installation.jpg)

![Prototype](https://github.com/Aghosh993/EL6483_EmbeddedSystems/blob/master/doc_photos/prototype_stm32_installation_2.jpg)

## Caution

When installing, make sure you apply downward force **evenly** on both sides of the DIscovery PCB to press it down into the interface board's headers! You will need a substantial amount of force to install the PCB so please be careful!

Also, when removing the Discovery board from the interface board, please do it gradually by applying force to either side of the board to pull it up and out. It is recommended not to install/remove the Discovery board too many times.. ideally, one of the group member's F3 Discovery boards can remain connected to the interface board for the length of your work on the robot.

# Board revisions

There are 2 versions of the board. The initial, prototype revision looks like this:

![Prototype Version](https://github.com/Aghosh993/EL6483_EmbeddedSystems/blob/master/doc_photos/pcb_prototype.jpg)

The 2nd revision looks like the following, and has "Release-0.1" on the silkscreen: **This version has NOT been distributed yet!!**

![Release Version](https://github.com/Aghosh993/EE_HWDEV_KiCAD/blob/937b5f2836a2f42791fd40a61c6bfaa0943bdde1/stm32_interface_board/stm32_interface_board.jpg)

# Connections

Below is a block diagram of the connections between the F3 Discovery Board and the peripherals on the "Prototype" version of the interface PCB:

![Prototype](https://github.com/Aghosh993/EL6483_EmbeddedSystems/blob/master/doc_photos/InterfaceControlDiagram_Prototype.jpeg)

Below is the same block diagram, but for the latest, "Release-0.1" version of the interface board:

![Release](https://github.com/Aghosh993/EL6483_EmbeddedSystems/blob/master/doc_photos/InterfaceControlDiagram_Release.jpeg)

## Ultrasound sensor locations:

For the purposes of the references in the above block diagrams, note that the HC-SR04 ultrasound sensors are assigned to the following locations (Sensor #0 corresponds to ECHO0 and TRIG0 and so on...):

- Left: Sensor #2
- Front: Sensor #1
- Right: Sensor #0

# Motor driver information

The user must supply a PWM signal to some set of the 4 signal lines for the motor driver to spin the connected DC motor. The truth table for each motor is as follows (H = High, L = Low, X = Don't Care):

## Motor 1

| PD6 | PD7 | Motor State |
|----:|----:|------------:|
|  L  |  L  |   Stopped   |
|  L  |  H  |  Rotate CW  |
|  H  |  L  |  Rotate CCW |
|  H  |  H  |   Stopped   |


## Motor 2

| PD3 | PD4 | Motor State |
|----:|----:|------------:|
|  L  |  L  |   Stopped   |
|  L  |  H  |  Rotate CW  |
|  H  |  L  |  Rotate CCW |
|  H  |  H  |   Stopped   |

Please note that due to variations in how the motor wires are soldered, the exact directions of rotation might vary between vehicles. However, the above tables should let you understand the basic functionality of the motor drive circuit with respect to controlling it from the STM32. More information can be found at the [Motor Driver IC Datasheet](http://www.allegromicro.com/~/media/Files/Datasheets/A3909-Datasheet.ashx?la=en)

Additional note: PD3, PD4, PD6 and PD7 all have 4.7 Kilo-ohm pull-down resistors installed, so their default undriven state is L at all times.

# Schematics

[The board schematics for the initial prototype version of the PCB](https://github.com/Aghosh993/EE_HWDEV_KiCAD/blob/8c0e3e9b8688da73fd53606d9997edfe3697d9e8/stm32_interface_board/Schematics/stm32_interface_board.pdf)

[Board schematics for the "Release-0.1" version](https://github.com/Aghosh993/EE_HWDEV_KiCAD/blob/38c9ae97808b7a786f76db4906acb74ddbfad95a/stm32_interface_board/Schematics/stm32_interface_board.pdf)
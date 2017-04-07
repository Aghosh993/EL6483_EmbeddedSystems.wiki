# Overview

The STM32 F3 Interface Board is a PCB designed to help groups doing the robotics projects by having a standard compact board containing the circuitry necessary for control and debug of the robot. The board contains a dual DC motor H-Bridge driver, USB-UART converter and a voltage regulator circuit to furnish 5V to the STM32 Discovery and all 5V devices. There are also 3 headers on the PCB to connect the HC-SR04 Ultrasonic Sensor module (the locations are laid out such that they point towards the front, left and right of the robot once the PCB is mounted to the robot chassis.)

# Known issues

- Users of the Prototype version of the interface board need to populate the SB21 and SB22 solder bridges (you need to connect the copper pads with solder) in order for PA11 and PA12 (your Trigger lines for the ultrasound sensors #1 and 2) to work!! The SB21 and SB22 solder bridge pads are on the BACK of the Discovery F3 board, between the P1 and P2 50-pin headers.

- There are no encoder connections on the Prototype version of the interface board. The encoder outputs should be connected to some unused digital GPIO line on the STM32 Discovery Board. I would recommend using PA2 and PA3 for these connections, as those are being used for the encoder connectors on the Release-0.1 version of the interface board.

# Installation

Make sure that the STM32 F3 Discovery Board is installed in a manner that resembles the photos below:

![Prototype](https://github.com/Aghosh993/EL6483_EmbeddedSystems/blob/master/doc_photos/prototype_stm32_installation.jpg)

![Prototype](https://github.com/Aghosh993/EL6483_EmbeddedSystems/blob/master/doc_photos/prototype_stm32_installation_2.jpg)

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

# Schematics

[The board schematics for the initial prototype version of the PCB](https://github.com/Aghosh993/EE_HWDEV_KiCAD/blob/8c0e3e9b8688da73fd53606d9997edfe3697d9e8/stm32_interface_board/Schematics/stm32_interface_board.pdf)

[Board schematics for the "Release-0.1" version](https://github.com/Aghosh993/EE_HWDEV_KiCAD/blob/38c9ae97808b7a786f76db4906acb74ddbfad95a/stm32_interface_board/Schematics/stm32_interface_board.pdf)
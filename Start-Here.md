# Getting Started


### Getting Help

To get help, join the `sendyne-apollo.slack.com` slack workspace.

### What's in the Box

When you receive your development board, you should find the following enclosed in the package:

- An insert with some basic instructions for finding the development board software and board documentation.
- An off-white tag specifying the model number of the board. The model number should be of the form `c#` where `#` is some number.
- The Sendyne S1000 development board.

Make sure to record down the model number somewhere safe; you will need this to retrieve the relevant data files. You will need to order the following additional hardware to begin using the board:

- Host Computer with Linux or MacOSX
- Arduino Due
- MicroUSB Cable
- Sigilent 1020XE oscilloscope (optional)

The host computer dispatches commands to the analog hardware by communicating with the microcontroller over MicroUSB. It is also powered over MicroUSB so no external DC power source is needed. The Arduino Due dispatches circuit configuration and execution commands to the analog hardware. The oscilloscope is completely optional and can be used to directly monitor the output signal at a high fidelity. While any oscilloscope would do, this particular model is natively supported by our software ecosystem and will be automatically configured to optimally record the desired signals on the fly.

#### Requirements Overview

This section provides a 

**Hardware Requirements**: You will need the following hardware to begin using the Sendyne development board:

- Sendyne S1000x development board
- MacOSX or Linux Computer
- Arduino Due
- MicroUSB Cable

Refer to the _Setting up the Hardware_ section for further instructions on how to assemble the above hardware.

**Software Requirements**: You will need the following software to program the board using the `legno` compiler:

- Python3
- Arduino IDE
- Arduino-mk
- gcc/g++
- make

We will discuss in detail how to install the above software for the supported operating system.



This document serves as a guide for developers and makers interested in understanding, building, modifying, and maintaining the firmware and hardware of this compact, stereo amplifier project.

![Prototype build of mini amplifier](images/mini-amp.jpg)

The project is built around the Arduino Nano V3 microcontroller, which acts as the central control module for both audio processing and user interaction. Key audio and interface components include:

* **TDA8425 Audio Processor:** A digitally controlled tone/volume chip providing $\text{I}^2\text{C}$ command access to *Volume*, *Bass*, *Treble*, and advanced *Channel Modes* (Stereo, Mono, Spatial, Pseudo Stereo). This is the primary component for all UI-driven audio adjustments.
* **YDA138 Digital Power Amplifier:** An efficient Class-D amplifier with output mute control and adjustable hardware gain settings (configurable via jumpers). The firmware manages the amplifier's mute state.
* **AC6939 Bluetooth Module:** Integrated for wireless audio input, feeding the signal directly into the TDA8425 input stage.
* **16x02 LCD:** The primary output interface, used for displaying the UI menu and a real-time spectrum analyzer during idle operation.

### Content

* [Bill of materials](/dilshan/arduino-mini-amp/wiki/Bill-of-materials)
* [Printed circuit board](/dilshan/arduino-mini-amp/wiki/Printed-circuit-board)
* [Soldering and assembling](/dilshan/arduino-mini-amp/wiki/Soldering-and-assembling)
* [Firmware](/dilshan/arduino-mini-amp/wiki/Firmware)
* [Usage and menu system](/dilshan/arduino-mini-amp/wiki/Usage-and-menu-system)
* [Specifications](/dilshan/arduino-mini-amp/wiki/Specifications)
* [Schematic](/dilshan/arduino-mini-amp/blob/master/design/pc-amplifier.pdf)
* [License](https://github.com/dilshan/arduino-mini-amp/wiki/License)

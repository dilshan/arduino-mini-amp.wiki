This document serves as a guide for developers and makers interested in understanding, building, modifying, and maintaining the firmware and hardware of this compact, stereo amplifier project.

The project is built around the Arduino Nano V3 microcontroller, which acts as the central control module for both audio processing and user interaction. Key audio and interface components include:

* **TDA8425 Audio Processor:** A digitally controlled tone/volume chip providing $\text{I}^2\text{C}$ command access to *Volume*, *Bass*, *Treble*, and advanced *Channel Modes* (Stereo, Mono, Spatial, Pseudo Stereo). This is the primary component for all UI-driven audio adjustments.
* **YDA138 Digital Power Amplifier:** An efficient Class-D amplifier with output mute control and adjustable hardware gain settings (configurable via jumpers). The firmware manages the amplifier's mute state.
* **AC6939 Bluetooth Module:** Integrated for wireless audio input, feeding the signal directly into the TDA8425 input stage.
* **16x02 LCD:** The primary output interface, used for displaying the UI menu and a real-time spectrum analyzer (bar-graph) during idle operation.

### Content



# Technical Specifications

The Arduino Mini Amplifier is a compact, high-quality audio amplifier system that integrates *analog tone control*, *stereo audio processing*, and *Bluetooth streaming* into a single board.  

It is built around the *Yamaha* YDA138 digital amplifier IC and the *Philips* TDA8425 tone control processor, both managed by an *ATmega328P* microcontroller running custom firmware.

## General Specifications

| Parameter | Description |
|------------|-------------|
| **Amplifier IC** | Yamaha YDA138 (Class-D stereo amplifier) |
| **Tone Control IC** | Philips TDA8425 |
| **Operational Amplifiers** | NE5532 (Low-noise audio op-amps) |
| **Microcontroller** | ATmega328P (Arduino Nano V3 compatible) |
| **Bluetooth Module** | AC6939 or compatible 5V module with L/R/COM pins |
| **Power Supply** | 12V DC (regulated) |
| **Output Power** | Approx. 5W per channel @ 12V, 4Ω load |
| **Load Impedance** | 4Ω – 8Ω speakers |
| **Audio Inputs** | Bluetooth, Line-In (3.5mm stereo) |
| **Audio Output** | RCA |
| **Tone Controls** | Bass, Treble, Volume, and Stereo Enhancement |
| **User Interface** | 16×2 character LCD with 4 tactile switches |
| **Protection** | Resettable fuse and reverse polarity diode |
| **Board Dimensions** | 150.0 mm × 56.9 mm (approx.) |

## Thermal Performance

Thanks to the efficiency of the Class-D power amplifier, this board typically operates **without the need for heatsinks** under normal listening levels.  

![Thermal image of the PCB](images/mini-amp-heatmap.jpg)

However, if the amplifier is driven continuously at maximum volume or used in enclosed spaces, optional heatsinks may be attached to improve thermal dissipation.

**Note:** The specifications above are based on standard operating conditions (12V DC input, 8Ω load). Actual performance may vary depending on speaker impedance, power supply quality, and enclosure design.

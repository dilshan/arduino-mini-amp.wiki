The Arduino Mini Amplifier firmware is developed using the *[Arduino framework](https://docs.platformio.org/en/latest/frameworks/arduino.html)* under *[PlatformIO](https://platformio.org/)*. It provides all embedded control functions, including audio source switching, tone adjustment, stereo enhancement, and communication with the display and user interface.

## Obtaining the Firmware

The complete source code for the firmware is available in the [`arduino-amp-firmware`](/dilshan/arduino-mini-amp/tree/master/arduino-amp-firmware) directory of this repository.  
You can also download pre-compiled firmware packages from the [Releases](https://github.com/dilshan/arduino-mini-amp/releases) section.

## Development Environment

- **Framework:** Arduino  
- **Build system:** PlatformIO  
- **Target MCU:** ATmega328P (Arduino Nano V3 compatible)  
- **Programming interface:** USB

Before compiling, ensure you have *PlatformIO* installed on your system. You can install it as a *VS Code extension* or via the command line:

```bash
pip install platformio
```

## Compiling the Firmware

1. Clone or download this repository:

   ```bash
   git clone https://github.com/dilshan/arduino-mini-amp.git
   ```
2. Navigate to the firmware directory:

   ```bash
   cd arduino-mini-amp/arduino-amp-firmware
   ```
3. Build the firmware:

   ```bash
   pio run
   ```

If the build completes successfully, the compiled binary (`firmware.hex`) will be available in the `.pio/build/nanoatmega328` directory.

## Flashing the Firmware

> **Important:** Before flashing, **disconnect the Arduino Nano** from the amplifier board to prevent damage or interference during programming.

1. Connect Arduino Nano to the computer using a USB cable.
2. Flash the firmware using PlatformIO:

   ```bash
   pio run --target upload
   ```

   or, alternatively, use the **Arduino IDE** by opening the `.ino` file in the firmware directory and uploading it normally.
3. Once the upload is complete, reconnect the Arduino Nano to the amplifier board.

## Notes

* Ensure the correct *COM port* and *board type* are selected in PlatformIO or Arduino IDE before uploading.
* Always power down the amplifier before inserting or removing the Arduino Nano.
* If you wish to modify the firmware, refer to the comments in the source code for configuration options and pin mappings.
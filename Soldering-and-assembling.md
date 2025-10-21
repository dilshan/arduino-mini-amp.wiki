The amplifier PCB is designed for easy *hand soldering* and assembly.  

Although the design uses mostly SMD components to keep the board compact, generous spacing is provided around critical parts such as aluminum capacitors, diodes, and connectors to simplify manual soldering.

Follow the recommended order below to assemble the board safely and efficiently.

## Recommended Assembly Order

1. **Start with SMD ICs and Transistors**  
   - Begin soldering all SMD ICs and transistors such as NE5532, BC817, BC858, and YDA138.  
   - Use tweezers and fine-tipped soldering tools for better control and alignment.  
   - Apply minimal solder to avoid bridges between pins (specially with YDA138).

2. **Solder SMD Resistors and Capacitors (0805 packages)**  
   - Next, place and solder all 0805-sized resistors and capacitors.  
   - All resistors used in this project are 5% tolerance.  
   - For the 0Ω jumpers, use a short piece of 24SWG copper wire or similar.

3. **Install SMD Diodes, Inductors, and Electrolytic Capacitors**  
   - Solder all SMD diodes, inductors, and electrolytic capacitors (ensure correct polarity).  
   - The PCB provides extra space for aluminum capacitors and some larger diodes to make soldering easier.

4. **Mount Through-Hole Components**  
   - Once the SMD components are complete, proceed with through-hole components such as:  
     - Connectors and jack sockets  
     - Relays and switches  
     - DC power jack  
     - LCD display header  
     - Arduino Nano header pins  

5. **Bluetooth Module**

     ![Soldered Bluetooth module](images/bluetooth-module.jpg)
  
   - Use any *5V Bluetooth audio module* that provides *5 pins*:  
     - `+VCC`, `GND`, `LEFT`, `COM`, `RIGHT`  
   - Align the pins with the corresponding pads on the PCB.

6. **LCD Display**  
   - Use a 16×2 character LCD with *blue* or *yellow* backlight.  
   - Ensure the display header aligns correctly with the Arduino Nano interface.

## Firmware Uploading

Before flashing the firmware:
- Disconnect the Arduino Nano from the amplifier board.
- Upload the firmware using *PlatformIO* or *Arduino IDE* (check [firmware section](/dilshan/arduino-mini-amp/wiki/Firmware) for more details).
- After programming, reconnect it to the amplifier PCB.

This prevents any risk of damage to connected components during flashing.

## Assembly Tips

- Use a *temperature-controlled soldering iron* (around 330°C – 350°C for leaded solder).  
- Apply flux to improve solder wetting and reduce oxidation.  
- Inspect all joints under good lighting or a magnifier to ensure solid connections.  
- After assembly, **check power lines** for short circuits before powering up the board.  
- Handle ICs and modules carefully to prevent **ESD (Electrostatic Discharge)** damage.
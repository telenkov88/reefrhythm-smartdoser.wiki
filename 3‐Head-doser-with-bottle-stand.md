## Tools and Materials Needed:
    1.Power tools for cutting stepper motor shaft
    2.Soldering iron
    3.Thermal glue gun or epoxy glue
    4.Super glue
    5.Silicon thermal glue


## Parts:
* 3pcs BIGTREETECH MKS Servo42C  Stepper Motor driver
* 3pcs 30mm Nema 17 Stepper Motor for 3D printing head with 18mm shaft. 17HD-3003-22B or similar
* 3pcs Nema17 Peristaltic pump dosing head
* 3pcs 40x40mm heatsink for Nema17 motor
* ESP32-S3 N16R8 Controller
* Small DC12-> 3.3v DC-DC Converter 1A
* 10pcs M2 3x3.2(OD)mm inserts for 3D printed threads
* 10pcs M2 5mm screw
* 12pcs M3 nuts
* DC cable with 5.5x2.5mm Female Jack
* 12V 3A Power supply
* [3D printed case from project](https://github.com/telenkov88/reefrhythm-smartdoser/tree/master/hardware/case/3pump_with_stand)


## Preparation:
Before starting the assembly, ensure you have all the listed components and tools ready. 
Work in a clean, well-lit area and follow safety precautions for handling electronics and power tools.

### Step 1: Preparing the Stepper Motor
Shaft Adjustment: If the Nema 17 stepper motor's shaft is longer than 18mm, carefully cut it down to size using appropriate power tools. 
Ensure the shaft end is smooth and clean after cutting.
_17HD-3003-22B is ready to go without adjusting shaft length_

### Step 2: Assembly stepper motor with case:
Positioning: Place the motor inside the case. Use the long screw from the Servo42C set to secure the motor. 
![motor installing](https://github.com/telenkov88/reefrhythm-smartdoser/blob/master/hardware/case/3pump_with_stand/assembly/2_assembly_motor.jpg)


### Step 3: Glue magnets to stepper motors
Magnet Attachment: Locate the small magnet included in the BIGTREETECH MKS Servo42C stepper motor driver kit. 
Apply a small amount of super glue to one side of the magnet and attach it to the backside of the motor's shaft. 
This magnet will act as an angle sensor for the driver's encoder. Allow the glue to dry as per the manufacturer's instructions.
![https://github.com/telenkov88/reefrhythm-smartdoser/blob/master/hardware/case/3pump_with_stand/assembly/3_glue_magnets.jpg](magnets)

### Step 4: Install_inserts
Threaded Inserts Installation: Use a soldering iron to heat each M2 insert and press them into the designated spots in the 3D printed case for creating threaded holes. This will provide strong threads for screwing in components.
![inserts](https://github.com/telenkov88/reefrhythm-smartdoser/blob/master/hardware/case/3pump_with_stand/assembly/4_install_inserts.jpg)

### Step 5: Installing Servo42C drivers
Include small plastic rings between the stepper motor and the Servo42C driver to reduce vibration and ensure a snug fit.
Wiring: Connect the motor to the Servo42C driver using the short wire provided in the Servo42C set.
![drivers](https://github.com/telenkov88/reefrhythm-smartdoser/blob/master/hardware/case/3pump_with_stand/assembly/5_install_drivers.jpg)

### Step 6: Installing the Heat Sink
Application of Silicon Thermal Glue: Apply a thin layer of silicon thermal glue to the top part of the motor where the heat sink will be attached.
Heat Sink Placement: Carefully position the 40x40mm heat sink on the glue. 
Press gently to ensure good contact. Allow the glue to set as per its curing time.
![heatsink thermal glue](https://github.com/telenkov88/reefrhythm-smartdoser/blob/master/hardware/case/3pump_with_stand/assembly/6_glue_heatsink1.jpg)
![heatsink](https://github.com/telenkov88/reefrhythm-smartdoser/blob/master/hardware/case/3pump_with_stand/assembly/6_glue_heatsink2.jpg)

### Step 7: Soldering wires
Soldering Components: Following the electrical diagram provided with your components, solder the ESP32-S3 N16R8 controller, DC 3.3V converter, and the Servo42C driver together. Ensure each connection is solid and insulated to prevent short circuits.
![wiring1](https://github.com/telenkov88/reefrhythm-smartdoser/assets/26632086/4cc7ef7e-ea26-43a6-96f8-ccbd50d5a53d)
![wires1](https://github.com/telenkov88/reefrhythm-smartdoser/blob/master/hardware/case/3pump_with_stand/assembly/7_solder_wires.jpg)
![wires2](https://github.com/telenkov88/reefrhythm-smartdoser/blob/master/hardware/case/3pump_with_stand/assembly/7_solder_wires2.jpg)
![wires_finish](https://github.com/telenkov88/reefrhythm-smartdoser/blob/master/hardware/case/3pump_with_stand/assembly/8_solder_wires_together.jpg)
![soldering_controller](https://github.com/telenkov88/reefrhythm-smartdoser/blob/master/hardware/case/3pump_with_stand/assembly/9_solder_controller.jpg)

### Step 7: Setting for Servo42C drivers:
Using small buttons on Servo42 drivers set-up following settings:
Calibration.
Mode: CR_UART
UART baud rate: 38400 
UART Addr: unique address 0,1,2 for each driver

![servo42c settings](https://github.com/telenkov88/reefrhythm-smartdoser/blob/master/hardware/case/3pump_with_stand/assembly/10_servo42c_settings.jpg)

[MKS SERVO42C User Manual V1.1.2.pdf](https://github.com/makerbase-mks/MKS-SERVO42C/blob/MKS-SERVO42C-V1.1/User%20Manual/MKS%20SERVO42C%20User%20Manual%20V1.1.2.pdf)
[ReefRhythm reef2reef thread](https://www.reef2reef.com/threads/reefrhythm-advance-stepper-motor-controller-with-opensource.1042442/)
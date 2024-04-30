## Tools and Materials Needed:
    1.Power tools for cutting stepper motor shaft
    2.Soldering iron
    3.Thermal glue gun or epoxy glue
    4.Super glue
    5.Silicon thermal glue

## Parts:
* BIGTREETECH MKS Servo42C  Stepper Motor driver
* ESP32-S3 N16R8 Controller
* 23mm(short) Nema 17 Stepper Motor for 3D printing head with 18mm shaft. 17HD-3003-22B or similar
* Nema17 Peristaltic pump dosing head
* Small DC12-> 3.3v DC-DC Converter 1A
* 8pcs M2 3x3.2(OD)mm inserts for 3D printed threads
* 40x40mm heatsink for Nema17 motor
* DC cable with 5.5x2.5mm Female Jack
* 12V 2A Power supply
* [3D printed case from project](https://github.com/telenkov88/reefrhythm-smartdoser/tree/master/hardware/case/1pump)
* 8pcs M2 5mm screw

![preaparation_all_together](https://github.com/telenkov88/reefrhythm-smartdoser/assets/26632086/bcc6335b-5fdd-4a76-bdaa-b66a76a47e3c)
![preparation_Servo42C_set](https://github.com/telenkov88/reefrhythm-smartdoser/assets/26632086/7825588b-e639-4531-ba58-2e85b23376d4)
![preparation_heatsink_40x40mm](https://github.com/telenkov88/reefrhythm-smartdoser/assets/26632086/a932c4fb-06c9-4e1a-959d-b82992224de8)
![2m_3d_print_inserts](https://github.com/telenkov88/reefrhythm-smartdoser/assets/26632086/304c94f6-fdbb-4850-b46e-8eb0b8cdd015)

## Preparation:
Before starting the assembly, ensure you have all the listed components and tools ready. 
Work in a clean, well-lit area and follow safety precautions for handling electronics and power tools.

### Step 1: Preparing the Stepper Motor
Shaft Adjustment: If the Nema 17 stepper motor's shaft is longer than 18mm, carefully cut it down to size using appropriate power tools. 
Ensure the shaft end is smooth and clean after cutting.
Magnet Attachment: Locate the small magnet included in the BIGTREETECH MKS Servo42C stepper motor driver kit. 
Apply a small amount of super glue to one side of the magnet and attach it to the backside of the motor's shaft. 
This magnet will act as an angle sensor for the driver's encoder. Allow the glue to dry as per the manufacturer's instructions.


![step1_motor_sharft_12mm](https://github.com/telenkov88/reefrhythm-smartdoser/assets/26632086/57c94a53-9ce2-4009-befd-8e0ea9d1bd3e)
![step1_glue_magnet](https://github.com/telenkov88/reefrhythm-smartdoser/assets/26632086/6910ea36-daab-42e6-9df2-3069be069c12)


### Step 2: Preparing the 3D Printed Case

Threaded Inserts Installation: Use a soldering iron to heat each M2 insert and press them into the designated spots in the 3D printed case for creating threaded holes. This will provide strong threads for screwing in components.
Optional Holder: If your design includes a quick-release holder, case is compatible and prepared for its installation on the back, right, left, or bottom part.
![step2_inserts](https://github.com/telenkov88/reefrhythm-smartdoser/assets/26632086/fbaafb9d-0edc-47b0-a879-e445f36aa71a)
![holder_1](https://github.com/telenkov88/reefrhythm-smartdoser/assets/26632086/035c3065-92f7-41ff-8b22-a73781fbafb5)
![holder2](https://github.com/telenkov88/reefrhythm-smartdoser/assets/26632086/6971dc3f-a3d7-4ad4-86f1-0342f452e4e6)
![holder3](https://github.com/telenkov88/reefrhythm-smartdoser/assets/26632086/e22196b8-0114-4740-8992-1a5ff5a73098)


### Step 3: Installing the Motor in the Case

Positioning: Place the motor inside the case. Use the long screw from the Servo42C set to secure the motor. 
Include small plastic rings between the stepper motor and the Servo42C driver to reduce vibration and ensure a snug fit.
Wiring: Connect the motor to the Servo42C driver using the short wire provided in the Servo42C set.
![accempble_with_case1](https://github.com/telenkov88/reefrhythm-smartdoser/assets/26632086/5eeaa6cb-162d-42fc-b1fb-678f67cf9258)
![accempble_with_case2](https://github.com/telenkov88/reefrhythm-smartdoser/assets/26632086/89b63272-7da1-4501-aae6-085a1f867ab8)

### Step 4: Installing the Heat Sink

Application of Silicon Thermal Glue: Apply a thin layer of silicon thermal glue to the top part of the motor where the heat sink will be attached.
Heat Sink Placement: Carefully position the 40x40mm heat sink on the glue. 
Press gently to ensure good contact. Allow the glue to set as per its curing time.

![glue_heatsink](https://github.com/telenkov88/reefrhythm-smartdoser/assets/26632086/f3100405-82be-4b59-9015-2ddf38bf7245)


### Step 5: Soldering the Electrical Scheme

Soldering Components: Following the electrical diagram provided with your components, solder the ESP32-S3 N16R8 controller, DC 3.3V converter, and the Servo42C driver together. Ensure each connection is solid and insulated to prevent short circuits.

![wiring1](https://github.com/telenkov88/reefrhythm-smartdoser/assets/26632086/4cc7ef7e-ea26-43a6-96f8-ccbd50d5a53d)
![wiring2](https://github.com/telenkov88/reefrhythm-smartdoser/assets/26632086/411b35fd-4b8c-4e27-9f3f-8f4332feaddb)


### Step 6: Installing the ESP32 in the Case

Gluing the ESP32: Using a thermal glue gun or epoxy glue, fix the ESP32 onto the designated spot on the case lid. Be mindful of the antenna's position to avoid interference with Wi-Fi signals.
Wire Management: Arrange and secure all wires within the case to prevent interference with the ESP32's Wi-Fi connectivity.

![wiring](https://github.com/telenkov88/reefrhythm-smartdoser/assets/26632086/09c6e601-256c-4e13-8102-fec00cda85b8)

### Step 7: Final Assembly

Attaching the Lid: Place the peristaltic pump dosing head and any other components onto the case. Use the M2 5mm screws to secure the lid and all components firmly.

![fully_accembled_1](https://github.com/telenkov88/reefrhythm-smartdoser/assets/26632086/adbe4902-6503-4abd-838a-20155e39c517)
![fully_accembled_2](https://github.com/telenkov88/reefrhythm-smartdoser/assets/26632086/b9d3c5cb-f2d0-491e-8141-6a605cde3e27)

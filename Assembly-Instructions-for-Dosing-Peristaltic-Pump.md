## Tools and Materials Needed:
    1.Power tools for cutting stepper motor shaft
    2.Soldering iron
    3.Thermal glue gun or epoxy glue
    4.Super glue
    5.Silicon thermal glue

## Preparation:
Before starting the assembly, ensure you have all the listed components and tools ready. Work in a clean, well-lit area and follow safety precautions for handling electronics and power tools.

### Step 1: Preparing the Stepper Motor
    Shaft Adjustment: If the Nema 17 stepper motor's shaft is longer than 12mm, carefully cut it down to size using appropriate power tools. Ensure the shaft end is smooth and clean after cutting.
    Magnet Attachment: Locate the small magnet included in the BIGTREETECH MKS Servo42C stepper motor driver kit. Apply a small amount of super glue to one side of the magnet and attach it to the backside of the motor's shaft. This magnet will act as an angle sensor for the driver's encoder. Allow the glue to dry as per the manufacturer's instructions.

### Step 2: Preparing the 3D Printed Case

    Threaded Inserts Installation: Use a soldering iron to heat each M23mm3.2mm insert and press them into the designated spots in the 3D printed case for creating threaded holes. This will provide strong threads for screwing in components.
    Optional Holder: If your design includes a quick-release holder, make sure the case is compatible and prepared for its installation on the back, right, left, or bottom part.

### Step 3: Installing the Motor in the Case

    Positioning: Place the motor inside the case. Use the long screw from the Servo42C set to secure the motor. Include small plastic rings between the stepper motor and the Servo42C driver to reduce vibration and ensure a snug fit.
    Wiring: Connect the motor to the Servo42C driver using the short wire provided in the Servo42C set.

### Step 4: Installing the Heat Sink

    Application of Silicon Thermal Glue: Apply a thin layer of silicon thermal glue to the top part of the motor where the heat sink will be attached.
    Heat Sink Placement: Carefully position the 40x40mm heat sink on the glue. Press gently to ensure good contact. Allow the glue to set as per its curing time.

### Step 5: Soldering the Electrical Scheme

    Soldering Components: Following the electrical diagram provided with your components, solder the ESP32-S3 N16R8 controller, DC 3.3V converter, and the Servo42C driver together. Ensure each connection is solid and insulated to prevent short circuits.

### Step 6: Installing the ESP32 in the Case

    Gluing the ESP32: Using a thermal glue gun or epoxy glue, fix the ESP32 onto the designated spot on the case lid. Be mindful of the antenna's position to avoid interference with Wi-Fi signals.
    Wire Management: Arrange and secure all wires within the case to prevent interference with the ESP32's Wi-Fi connectivity.

### Step 7: Final Assembly

    Attaching the Lid: Place the peristaltic pump dosing head and any other components onto the case. Use the M2 5mm screws to secure the lid and all components firmly.
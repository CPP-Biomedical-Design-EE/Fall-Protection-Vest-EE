# PowerSystem KiCad project

This project is a copy of the saved Desktop PowerSystem (9V) files. Open `PowerSystem.kicad_pro` with KiCad 10. The root project, schematic, and PCB were renamed together; schematic instance and PCB sheet references were updated to match.

Keep the sibling `KiCad/BioSystem9VInput/libraries` folder with this project. The project library tables reference it using relative paths. Download or clone the entire repository and use the `hardware/portable-biosystem-kicad` branch until its pull request is merged. Standard KiCad 10 libraries are also required.

The main sheet contains the existing LT1376 circuit. The BuckConverter sheet contains the LTC3111 symbol and is unfinished; 5Vinput is empty. The PCB is the saved 9V layout and has not been verified for the LTC3111 circuit. Review the design and footprints before fabrication or use.

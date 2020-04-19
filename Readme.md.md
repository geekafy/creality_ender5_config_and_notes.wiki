My Ender 5 Config and Notes

Included are my config files for Marlin. The include multiple tweaks I found all over the Interwebs, including, but likely not limited to:

    Teaching Tech: Ender 3 BLtouch vanilla Marlin guide
    Teaching Tech: BLtouch advanced guide: Fully automated bed homing and levelling
    Marlin 2.0 program memory usage by feature on AVR 8Bit boards

My current setup:

    Creality Ender 5
    Creality 1.1.4 stock controller board (8-bit)

Mods:

    Genuine BL Touch w/ mounting kit
    Creality glass bed
    Capricorn bowden tubing
    Simple hot end fix
    Super Struts Remixed

Coming soon:

    BigTreeTech SKR 1.4 w/ TMC2209
    BigTreeTech TFT35
    Hero Me Gen 3

Tuning:

    Z-Offset should be calculated and configured. See: Calibrating Z-Offset With A BLTouch Bed Levelling Probe -- Use zoffset-calibrate.gcode
    Esteps and flow rate should be calibrated. See: Esteps and Flow Rate using Octoprint and Free Air Method or 3D Printer Extruder Calibration
    Acceleration & Junction Deviation Tuning
    X/Y/Z Step Calibration. See: STEP Calibration Piece (X, Y and Z axis)
    Best bed leveling file. See: Thingiverse: Ender 3 Bed Level Test
    Best misc calibration files. See: Thingiverse: Ender 3 Calibration Files

Latest Tuning Values:

    Z Probe Offset: -1.4
    Esteps/mm: 95.3
    Flow: 1.14285

Notes:

    Fantastic guide: 3D Printer Help Guide Creality & Others
    CHEP Cura profiles


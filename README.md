# Precision DC Voltage Divider

This project provides the firmware files and a web-based application for the Precision DC Voltage Divider.

## ATtiny13A Programming

The ATtiny13A HEX and ELF files and a depiction of the fuse settings are provided.

There are two options for programming this IC. The preferred option is to use the ELF file. It contains the data flash and fuse settings. There are neither EEPROM data nor Lock Bits settings for this project.

If you cannot program an ELF file, program the flash with the HEX file and set the fuses as shown in the accompanying image.

## Web-Based Application

The web-based application `.html` file is also included. To use it, right-click on the file and open it with either Google Chrome or Microsoft Edge.

The application communicates with the voltage divider through a USB serial interface using the following settings:

- Baud rate: 2400
- Data bits: 8
- Parity: None
- Stop bits: 2

## Files Included

| File | Description |
|---|---|
| `ATtiny13A.elf` | ELF programming file |
| `ATtiny13A.hex` | HEX flash programming file |
| `ATtiny13A_fuses.png` | Depiction of fuse settings |
| `controller_for_precision_dc_voltage_divider.html` | Web-based control application |

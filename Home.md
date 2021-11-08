# Elf Cube UART Interface

This project is part of the Elf Cube. A 1970's retro computer system based on the RCS CDP1802 8 bit microprocessor.

![UART Interface image](images/UART.jpg)

Provides a Serial Interface. This is provided via the CDP1854 UART companion chip to the 1802 and can be connected via either a 9 pin serial cable
or by the USB Connector on the backplane.

## Connectors

| Connector | Description |
| --- | --- |
| J2 | 9 pin male RS232 Interface |

## Jumpers

| Jumper | Description |
| --- | --- |
| JP1 | Baud Rate Selection |
| JP2 | USB - Install jumper to select USB interface, remove for DB-9 |
| JP3 | Interrupt - Install to enable |
| JP4 | EF4  - Allow software to read the state of JP2 |

Note that in USB mode, the card must be installed in Slot-1 on the Backplane.

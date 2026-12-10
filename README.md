# Esteban Solar Car | Communications PCB

The Esteban solar car team at Polytechnique Montréal developed this communications board to bring together in-vehicle CAN, a 900 MHz radio link, LTE, GPS, and local data storage. This case study shows the Esteban 11 board (E11_V2, rev. 2.01) and the XBee interfaces I worked on.

![Front 3D render of the Esteban 11 communications board, with both XBee footprints along the bottom edge](pcb-front.jpg)

## My contribution

I contributed to the XBee subsystem as part of Esteban's hardware team, focusing on the Digi XBee-PRO 900HP radio and the XBee 3 Cellular LTE Cat 1 modem. The communications board was a team design.

Each module connects to the STM32 over its own UART. The schematic shows RTS/CTS hardware flow control, reset, and status signals for both modules. Both use a 3.3 V supply with local decoupling.

## Board architecture

| Function | Implementation on E11_V2 |
| --- | --- |
| Host controller | STM32F446RE |
| Vehicle bus | CAN through a TI SN65HVD232 transceiver |
| 900 MHz radio | XBee-PRO 900HP exchanges data directly with a compatible radio. |
| Cellular link | XBee 3 Cellular LTE Cat 1 exchanges data over a cellular network. |
| Positioning | u-blox MAX-8C GPS receiver |
| Local storage | microSD and EEPROM |

## Board overview

![KiCad system schematic showing the STM32 connected to CAN, GPS, XBee radio and LTE, microSD, EEPROM, and the debug interface](board-overview.png)

## XBee wiring

![KiCad schematic showing the UART, flow control, reset, status, and 3.3 V connections for both XBee modules](xbee-wiring.png)

## Back view

![Back 3D render of the Esteban 11 communications board](pcb-back.jpg)

**Credits** · Esteban Voiture Solaire, Polytechnique Montréal. Portfolio write-up by Abderrahmane Er-Raqabi.

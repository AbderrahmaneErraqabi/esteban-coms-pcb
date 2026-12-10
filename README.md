# Esteban Solar Car | Communications PCB

The Esteban solar car team at Polytechnique Montréal developed this communications board to bring together in-vehicle CAN, a 900 MHz radio link, LTE, GPS, and local data storage. This case study shows the Esteban 11 board (E11_V2, rev. 2.01) and the XBee interfaces I worked on.

![Front 3D render of the Esteban 11 communications board, with both XBee footprints along the bottom edge](images/pcb-front.jpg)

## My contribution

I contributed to the XBee subsystem as part of Esteban's hardware team, focusing on the Digi XBee-PRO 900HP radio and the XBee 3 Cellular LTE Cat 1 modem. The communications board was a team design.

Each module has its own interface to the STM32. The schematic shows UART data, RTS/CTS hardware flow control, reset, and status signals for the RF and LTE paths. Both modules use 3.3 V and have local decoupling. The two modules occupy the lower portion of the board in the front render.

## Board architecture

| Function | Implementation on E11_V2 |
| --- | --- |
| Host controller | STM32F446RE |
| Vehicle bus | CAN through a TI SN65HVD232 transceiver |
| Wireless communications | Digi XBee-PRO 900HP for the 900 MHz link and Digi XBee 3 Cellular LTE Cat 1 for cellular connectivity |
| Positioning | u-blox MAX-8C GPS receiver |
| Local storage | microSD and EEPROM |

## Component lifecycle

Lifecycle check for six primary ICs and modules in the archived revision, checked December 10, 2026.

| Function | Part in the archive | Lifecycle status |
| --- | --- | --- |
| 900 MHz radio | Digi `XBP9B-DMST-002` | [Listed as active by DigiKey](https://www.digikey.ca/en/products/detail/digi/XBP9B-DMST-002/3594157) |
| LTE modem | Digi `XB3-C-A1-UT-001` | [End of life according to Digi](https://hub.digi.com/support/products/digi-xbee/digi-xbee-3-cellular-lte-cat-1-modem/) |
| GPS receiver | u-blox `MAX-8C-0` | [End of life according to u-blox](https://content.u-blox.com/sites/default/files/documents/u-blox8_Modules_EOL_UBXDOC-963802114-13196.pdf) |
| Microcontroller | ST `STM32F446RET6` | [In volume production according to ST](https://www.st.com/en/microcontrollers-microprocessors/stm32f446re.html) |
| CAN transceiver | TI `SN65HVD232DR` | [Active according to TI](https://www.ti.com/product/SN65HVD232/part-details/SN65HVD232DR) |
| Buck regulator | TI `TPS54335ADDAR` | [Active according to TI](https://www.ti.com/packaging/docs/carriermaterial/carrierlookup?OPN=TPS54335ADDAR&state=details) |

For a future spin, u-blox lists MAX-M10S as a migration option. Digi's [XBee 3 Global LTE Cat 4](https://www.digi.com/products/models/xb3-c-g4-ut-001) is a candidate for evaluation. A modem change would require checking the footprint and pin functions, peak current, firmware compatibility, and Canadian carrier support before committing to the new part.

## Back view

![Back 3D render of the Esteban 11 communications board](images/pcb-back.jpg)

**Credits** · Esteban Voiture Solaire, Polytechnique Montréal. Portfolio write-up by Abderrahmane Er-Raqabi.

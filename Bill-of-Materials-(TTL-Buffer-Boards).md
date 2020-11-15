## Introduction

This page lists the parts needed by the TTL buffer boards for use with the 6-12 bit RGBtoHDMI (by IanB)

These boards are not essential as you can connect directly to the 12 way header on the main board. However they perform two functions:
1. They buffer the signals and protect the CPLD from damage
2. They bring their connectors to the outside of the recommended case so that leads for different computers can be easily swapped. 

The latest gerbers are here:
- [3 bit TTL](https://github.com/hoglet67/RGBtoHDMI/blob/master/kicad_Extender_3_bit_buffer/V1/manufacturing/TTL_buffer-issue1.zip)
- [PC EGA/CGA/MDA TTL](https://github.com/hoglet67/RGBtoHDMI/blob/dev/kicad_Extender_PC_buffer/V2/manufacturing/PC-buffer.zip)
- [6 bit TTL](https://github.com/hoglet67/RGBtoHDMI/blob/master/kicad_Extender_6_bit_buffer/V1/manufacturing/buffer-6bit-issue1.zip) Not recommended for 12 bit boards
- [8 bit TTL](https://github.com/hoglet67/RGBtoHDMI/blob/master/kicad_Extender_8_bit_buffer/V1/manufacturing/buffer-8bit-issue1.zip) Not recommended for 12 bit boards


[[images/TTL_interfaces.jpg]]

## 3 bit buffer parts

| Part Description | Supplier | Quantity |  Part Ref | Min Order | Notes |
| ---------------- | -------- | -------- | ---------- | ---------  |----- |
| 4K7 0805 Resistor | [RS 905-2924](https://uk.rs-online.com/web/p/surface-mount-fixed-resistors/9052924/) | 4 off | R1-4| 50 | R5 Not fitted|
| 100nf 0805 Multilayer Ceramic Capacitor | [RS 464&#8209;6688](https://uk.rs-online.com/web/p/ceramic-multilayer-capacitors/4646688) | 1 off | C1 | 50 | working voltage ≥ 10V |
| Schottky diode MBR130LSFT1G  |[Farnell 2463407](https://uk.farnell.com/on-semiconductor/mbr130lsft1g/rectifier-1a-30v-sod-123fl/dp/2463407) | 1 off | D1 | 5 | SOD-123FL package |
| 74LS08 TTL |[Farnell 1287549](https://uk.farnell.com/texas-instruments/sn74ls08d/ic-gate-quad-2-input-smd/dp/1287549) | 1 off | U1 | 1 | SOIC package |
| Samtec SSW-106-02-T-D-RA 2x6 way 0.1" female right angle PCB Header | [Farnell 2779580](https://uk.farnell.com/samtec/ssw-106-02-t-d-ra/connector-rcpt-12pos-2row-2-54mm/dp/2779580) | 1 off | P1 | 1 | 
| Samtec TLW-104-06-T-S 1x4 way male header |  [RS 198-2815](https://uk.rs-online.com/web/p/pcb-headers/1982815) | 1 off | P2 | 1 | Long side of pins goes in PCB |
| Samtec TLW-101-06-T-S 1x1 way male header |  [RS 198-2806](https://uk.rs-online.com/web/p/pcb-headers/1982806) | 2 off | P6, P7  | 1 |P6 & P7 should be trimmed flush with the plastic to act as support/spacers (see photo)|
| 6 Way IDC header (vertical)|  [Farnell 2215302](https://uk.farnell.com/amphenol/t821106a1s100ceu/header-vertical-2-54mm-6way/dp/2215302) | 1 off | P4 | 10 |




## PC buffer parts
| Part Description | Supplier | Quantity |  Part Ref | Min Order | Notes |
| ---------------- | -------- | -------- | ---------- | ---------  |----- |
| 100nf 0805 Multilayer Ceramic Capacitor | [RS 464&#8209;6688](https://uk.rs-online.com/web/p/ceramic-multilayer-capacitors/4646688) | 1 off | C1 | 50 | working voltage ≥ 10V |
| Bourns 4605X-101-472LF 4K7 x 4 Resistor Network | [Farnell 9356100](https://uk.farnell.com/bourns/4605x-101-472lf/resistor-network-4k7/dp/9356100) | 2 off | RN1-2 | 1 | |
| 74LS245 TTL |[Farnell 1287549](https://uk.farnell.com/texas-instruments/sn74ls245dw/ic-octal-bus-transceiver-74lc245/dp/3119542) | 1 off | U1 | 1 | SOIC package |
| Samtec SSW-106-02-T-D-RA 2x6 way 0.1" female right angle PCB Header | [Farnell 2779580](https://uk.farnell.com/samtec/ssw-106-02-t-d-ra/connector-rcpt-12pos-2row-2-54mm/dp/2779580) | 1 off | P1 | 1 | 
| Samtec TLW-104-06-T-S 1x4 way male header |  [RS 198-2815](https://uk.rs-online.com/web/p/pcb-headers/1982815) | 1 off | P2 | 1 | Long side of pins goes in PCB |
| Samtec TLW-101-06-T-S 1x1 way male header |  [RS 198-2806](https://uk.rs-online.com/web/p/pcb-headers/1982806) | 2 off | P6, P7  | 1 |P6 & P7 should be trimmed flush with the plastic to act as support/spacers (see photo)|
| 9 way D-sub female|  [Farnell 1084678](https://uk.farnell.com/multicomp/5501-09sa-02-f1/socket-d-solder-9way/dp/1084678) | 1 off | P4 | 5 |



## 6 bit buffer parts

| Part Description | Supplier | Quantity |  Part Ref | Min Order | Notes |
| ---------------- | -------- | -------- | ---------- | ---------  |----- |
| 100nf 0805 Multilayer Ceramic Capacitor | [RS 464&#8209;6688](https://uk.rs-online.com/web/p/ceramic-multilayer-capacitors/4646688) | 1 off | C1 | 50 | working voltage ≥ 10V |
| Bourns 4605X-101-472LF 4K7 x 4 Resistor Network | [Farnell 9356100](https://uk.farnell.com/bourns/4605x-101-472lf/resistor-network-4k7/dp/9356100) | 2 off | RN1-2 | 1 | |
| Schottky diode MBR130LSFT1G  |[Farnell 2463407](https://uk.farnell.com/on-semiconductor/mbr130lsft1g/rectifier-1a-30v-sod-123fl/dp/2463407) | 1 off | D1 | 5 | SOD-123FL package |
| 74LS245 TTL |[Farnell 1287549](https://uk.farnell.com/texas-instruments/sn74ls245dw/ic-octal-bus-transceiver-74lc245/dp/3119542) | 1 off | U1 | 1 | SOIC package |
| Samtec SSW-106-02-T-D-RA 2x6 way 0.1" female right angle PCB Header | [Farnell 2779580](https://uk.farnell.com/samtec/ssw-106-02-t-d-ra/connector-rcpt-12pos-2row-2-54mm/dp/2779580) | 1 off | P1 | 1 | 
| Samtec TLW-104-06-T-S 1x4 way male header |  [RS 198-2815](https://uk.rs-online.com/web/p/pcb-headers/1982815) | 1 off | P2 | 1 | Long side of pins goes in PCB |
| Samtec TLW-101-06-T-S 1x1 way male header |  [RS 198-2806](https://uk.rs-online.com/web/p/pcb-headers/1982806) | 2 off | P6, P7  | 1 |P6 & P7 should be trimmed flush with the plastic to act as support/spacers (see photo)|
| 10 Way IDC header (vertical)|  [Farnell 2843527](https://uk.farnell.com/multicomp/mc-254-10-00-st-dip/connector-header-10pos-2row-2/dp/2843527) | 1 off | P4 | 10 |

## 8 bit buffer parts

| Part Description | Supplier | Quantity |  Part Ref | Min Order | Notes |
| ---------------- | -------- | -------- | ---------- | ---------  |----- |
| 100nf 0805 Multilayer Ceramic Capacitor | [RS 464&#8209;6688](https://uk.rs-online.com/web/p/ceramic-multilayer-capacitors/4646688) | 2 off | C1-2 | 50 | working voltage ≥ 10V |
| Bourns 4606X-101-472LF 4K7 x 5 Resistor Network | [Farnell 9356240](https://uk.farnell.com/bourns/4606x-101-472lf/resistor-network-4k7/dp/9356240) | 2 off | RN1-2 | 1 | |
| Schottky diode MBR130LSFT1G  |[Farnell 2463407](https://uk.farnell.com/on-semiconductor/mbr130lsft1g/rectifier-1a-30v-sod-123fl/dp/2463407) | 1 off | D1 | 5 | SOD-123FL package |
| 74LS245 TTL |[Farnell 1287549](https://uk.farnell.com/texas-instruments/sn74ls245dw/ic-octal-bus-transceiver-74lc245/dp/3119542) | 1 off | U1 | 1 | SOIC package |
| 74LS08 TTL |[Farnell 1287549](https://uk.farnell.com/texas-instruments/sn74ls08d/ic-gate-quad-2-input-smd/dp/1287549) | 1 off | U2 | 1 | SOIC package |
| Samtec SSW-106-02-T-D-RA 2x6 way 0.1" female right angle PCB Header | [Farnell 2779580](https://uk.farnell.com/samtec/ssw-106-02-t-d-ra/connector-rcpt-12pos-2row-2-54mm/dp/2779580) | 1 off | P1 | 1 | 
| Samtec TLW-104-06-T-S 1x4 way male header |  [RS 198-2815](https://uk.rs-online.com/web/p/pcb-headers/1982815) | 1 off | P2 | 1 | Long side of pins goes in PCB |
| Samtec TLW-101-06-T-S 1x1 way male header |  [RS 198-2806](https://uk.rs-online.com/web/p/pcb-headers/1982806) | 2 off | P6, P7  | 1 |P6 & P7 should be trimmed flush with the plastic to act as support/spacers (see photo)|
| 12 Way IDC header (vertical)|  [Farnell 2843528](https://uk.farnell.com/multicomp/mc-254-12-00-st-dip/connector-header-12pos-2row-2/dp/2843528) | 1 off | P4 | 10 |


## Cable assembly

The cable assembly will vary with each board and will require a matching IDC connector and ribbon cable plus an appropriate connector for the computer.
A standard 9 way CGA/EGA/MDA cable should plug into the PC buffer board.

Note after trimming their pins as mentioned above, P6 and P7 act as feet and rest on top of the Pi zero's camera connector to stop P2 on the buffer boards from falling out of its socket if you push down on their external connectors which might result in the bottom of the buffer boards shorting against components on the Pi zero.

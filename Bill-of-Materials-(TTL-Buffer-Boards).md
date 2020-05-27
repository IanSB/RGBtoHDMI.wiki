## Introduction

This page lists the parts needed for the TTL buffer boards for use with RGBtoHDMI (by IanB)

These boards are not essential as you can connect directly to the 6 or 8 bit header on the main board. However they perform two functions:
1. They buffer the signals and protect the CPLD from damage
2. They bring their connectors to the outside of the recommended case so that leads for different computers can be easily swapped. 

The latest gerbers are here:
- [3 bit TTL](https://github.com/hoglet67/RGBtoHDMI/blob/master/kicad_Extender_3_bit_buffer/V1/manufacturing/TTL_buffer-issue1.zip)
- [PC EGA/CGA/MDA TTL](https://github.com/hoglet67/RGBtoHDMI/blob/master/kicad_Extender_PC_buffer/V1/manufacturing/buffer-PC-issue1.zip)
- [6 bit TTL](https://github.com/hoglet67/RGBtoHDMI/blob/master/kicad_Extender_6_bit_buffer/V1/manufacturing/buffer-6bit-issue1.zip)
- [8 bit TTL](https://github.com/hoglet67/RGBtoHDMI/blob/master/kicad_Extender_8_bit_buffer/V1/manufacturing/buffer-8bit-issue1.zip)


[[images/TTL_interfaces.jpg]]

## 3 bit buffer parts

| Part Description | Supplier | Quantity |  Part Ref | Min Order | Notes |
| ---------------- | -------- | -------- | ---------- | ---------  |----- |
| 1K 0805 Resistor | [RS 740&#8209;9063](https://uk.rs-online.com/web/p/surface-mount-fixed-resistors/7409063) | 4 off | R1-4| 50 | R5 Not fitted|
| 100nf 0805 Multilayer Ceramic Capacitor | [RS 464&#8209;6688](https://uk.rs-online.com/web/p/ceramic-multilayer-capacitors/4646688) | 1 off | C1 | 50 | working voltage ≥ 10V |
| Schottky diode MBR130LSFT1G  |[Farnell 2463407](https://uk.farnell.com/on-semiconductor/mbr130lsft1g/rectifier-1a-30v-sod-123fl/dp/2463407) | 1 off | D1 | 5 | SOD-123FL package |
| 74LS08 TTL |[Farnell 1287549](https://uk.farnell.com/texas-instruments/sn74ls08d/ic-gate-quad-2-input-smd/dp/1287549) | 1 off | U1 | 1 | SOIC package |
| Samtec SSW-106-02-T-D-RA 2x5 way 0.1" female right angle PCB Header | [Farnell 2779580](https://uk.farnell.com/samtec/ssw-106-02-t-d-ra/connector-rcpt-12pos-2row-2-54mm/dp/2779580) | 1 off | P1 | 1 | 
| Samtec TLW-104-06-T-S 1x4 way male header |  [RS 1982815](https://uk.rs-online.com/web/p/pcb-headers/1982815) | 2 off | P2, P6, P7  | 1 |P6 & P7 use single pins cut from second header and trimmed flush with the plastic to act as support/spacers (see photo)|
| 6 Way IDC header (vertical)|  [Farnell 2215302](https://uk.farnell.com/amphenol/t821106a1s100ceu/header-vertical-2-54mm-6way/dp/2215302) | 1 off | P4 | 10 |




## PC buffer parts
| Part Description | Supplier | Quantity |  Part Ref | Min Order | Notes |
| ---------------- | -------- | -------- | ---------- | ---------  |----- |
| 100nf 0805 Multilayer Ceramic Capacitor | [RS 464&#8209;6688](https://uk.rs-online.com/web/p/ceramic-multilayer-capacitors/4646688) | 1 off | C1 | 50 | working voltage ≥ 10V |
| Bourns 4605X-101-472LF 4K7 x 4 Resistor Network | [Farnell 9356100](https://uk.farnell.com/bourns/4605x-101-472lf/resistor-network-4k7/dp/9356100) | 2 off | RN1-2 | 1 | |
| 74LS245 TTL |[Farnell 1287549](https://uk.farnell.com/texas-instruments/sn74ls245dw/ic-octal-bus-transceiver-74lc245/dp/3119542) | 1 off | U1 | 1 | SOIC package |
| Samtec SSW-106-02-T-D-RA 2x5 way 0.1" female right angle PCB Header | [Farnell 2779580](https://uk.farnell.com/samtec/ssw-106-02-t-d-ra/connector-rcpt-12pos-2row-2-54mm/dp/2779580) | 1 off | P1 | 1 | 
| Samtec TLW-104-06-T-S 1x4 way male header |  [RS 1982815](https://uk.rs-online.com/web/p/pcb-headers/1982815) | 2 off | P2, P6, P7  | 1 |P6 & P7 use single pins cut from second header and trimmed flush with the plastic to act as support/spacers (see photo)|
| 9 way D-sub female|  [Farnell 1084678](https://uk.farnell.com/multicomp/5501-09sa-02-f1/socket-d-solder-9way/dp/1084678) | 1 off | P4 | 5 |



## 6 bit buffer parts

| Part Description | Supplier | Quantity |  Part Ref | Min Order | Notes |
| ---------------- | -------- | -------- | ---------- | ---------  |----- |
| 100nf 0805 Multilayer Ceramic Capacitor | [RS 464&#8209;6688](https://uk.rs-online.com/web/p/ceramic-multilayer-capacitors/4646688) | 1 off | C1 | 50 | working voltage ≥ 10V |
| Bourns 4605X-101-472LF 4K7 x 4 Resistor Network | [Farnell 9356100](https://uk.farnell.com/bourns/4605x-101-472lf/resistor-network-4k7/dp/9356100) | 2 off | RN1-2 | 1 | |
| Schottky diode MBR130LSFT1G  |[Farnell 2463407](https://uk.farnell.com/on-semiconductor/mbr130lsft1g/rectifier-1a-30v-sod-123fl/dp/2463407) | 1 off | D1 | 5 | SOD-123FL package |
| 74LS245 TTL |[Farnell 1287549](https://uk.farnell.com/texas-instruments/sn74ls245dw/ic-octal-bus-transceiver-74lc245/dp/3119542) | 1 off | U1 | 1 | SOIC package |
| Samtec SSW-106-02-T-D-RA 2x5 way 0.1" female right angle PCB Header | [Farnell 2779580](https://uk.farnell.com/samtec/ssw-106-02-t-d-ra/connector-rcpt-12pos-2row-2-54mm/dp/2779580) | 1 off | P1 | 1 | 
| Samtec TLW-104-06-T-S 1x4 way male header |  [RS 1982815](https://uk.rs-online.com/web/p/pcb-headers/1982815) | 2 off | P2, P6, P7  | 1 |P6 & P7 use single pins cut from second header and trimmed flush with the plastic to act as support/spacers (see photo)|
| 10 Way IDC header (vertical)|  [Farnell 2843527](https://uk.farnell.com/multicomp/mc-254-10-00-st-dip/connector-header-10pos-2row-2/dp/2843527) | 1 off | P4 | 10 |

## 8 bit buffer parts

| Part Description | Supplier | Quantity |  Part Ref | Min Order | Notes |
| ---------------- | -------- | -------- | ---------- | ---------  |----- |
| 100nf 0805 Multilayer Ceramic Capacitor | [RS 464&#8209;6688](https://uk.rs-online.com/web/p/ceramic-multilayer-capacitors/4646688) | 2 off | C1-2 | 50 | working voltage ≥ 10V |
| Bourns 4606X-101-472LF 4K7 x 5 Resistor Network | [Farnell 9356240](https://uk.farnell.com/bourns/4606x-101-472lf/resistor-network-4k7/dp/9356240) | 2 off | RN1-2 | 1 | |
| Schottky diode MBR130LSFT1G  |[Farnell 2463407](https://uk.farnell.com/on-semiconductor/mbr130lsft1g/rectifier-1a-30v-sod-123fl/dp/2463407) | 1 off | D1 | 5 | SOD-123FL package |
| 74LS245 TTL |[Farnell 1287549](https://uk.farnell.com/texas-instruments/sn74ls245dw/ic-octal-bus-transceiver-74lc245/dp/3119542) | 1 off | U1 | 1 | SOIC package |
| 74LS08 TTL |[Farnell 1287549](https://uk.farnell.com/texas-instruments/sn74ls08d/ic-gate-quad-2-input-smd/dp/1287549) | 1 off | U2 | 1 | SOIC package |
| Samtec SSW-106-02-T-D-RA 2x5 way 0.1" female right angle PCB Header | [Farnell 2779580](https://uk.farnell.com/samtec/ssw-106-02-t-d-ra/connector-rcpt-12pos-2row-2-54mm/dp/2779580) | 1 off | P1 | 1 | 
| Samtec TLW-104-06-T-S 1x4 way male header |  [RS 1982815](https://uk.rs-online.com/web/p/pcb-headers/1982815) | 2 off | P2, P6, P7  | 1 |P6 & P7 use single pins cut from second header and trimmed flush with the plastic to act as support/spacers (see photo)|
| 12 Way IDC header (vertical)|  [Farnell 2843528](https://uk.farnell.com/multicomp/mc-254-12-00-st-dip/connector-header-12pos-2row-2/dp/2843528) | 1 off | P4 | 10 |




| 2x20 way 0.1" female PCB header | [Farnell&nbsp;2827916](https://uk.farnell.com/wurth-elektronik/61304021821/connector-rcpt-40pos-2row-2-54mm/dp/2827916) | 1 off | P1 | 1 | 
| ALT: Samtec TSW-105-08-L-D-RA 2x5 way 0.1" male right angle PCB Header| [RS 767-0915](https://uk.rs-online.com/web/p/pcb-headers/7670915)| 1 off | P2 | 1 | Fit on 6/8 Bit Issue 3 Board for 6 bit support. Always fit on Six Bit Issue 2 Board. |
| ALT: Samtec TSW-106-08-L-D-RA 2x6 way 0.1" male right angle PCB Header| [RS 767-0934](https://uk.rs-online.com/web/p/pcb-headers/7670934)| 1 off | P2 | 1 | Fit on 6/8 Bit Issue 3 Board for 8 bit support|
| 1x2 way 0.1" female PCB header | [Farnell 2827907](https://uk.farnell.com/wurth-elektronik/61302011821/connector-rcpt-20pos-1row-2-54mm/dp/2827907) | 1 off | P4 | 1 | cut as required |
| Samtec SLW-104-01-T-S 1x4 way female header | [RS 180-0389](https://uk.rs-online.com/web/p/pcb-sockets/1800389) | 1 off | P5 | 10 | 
https://uk.farnell.com/multicomp/mc-254-12-00-st-dip/connector-header-12pos-2row-2/dp/2843528
Notes:
   * P3 should not be fitted (as the Pi can program the CPLD)
   * P5 is only needed if any of the extension boards such as the analog board is to be used


## Cable assembly

| Part Description | Supplier | Quantity |  Min Order | Notes |
| ---------------- | -------- | -------- | ---------  | ----- |
|ALT: 10 way cable mounting IDC socket with strain relief | [Farnell 2215247](https://uk.farnell.com/amphenol/t812110a101ceu/socket-idc-s-relief-2-54mm-10way/dp/2215247) | 1 off | 1 | Use if 6 bit header fitted|
|ALT: 12 way cable mounting IDC socket with strain relief | [Farnell 2215248](https://uk.farnell.com/amphenol/t812112a101ceu/socket-idc-s-relief-2-54mm-12way/dp/2215248) | 1 off | 1 | Use if 8 bit header fitted|
| 10 way IDC cable |  [Farnell 2628362](https://uk.farnell.com/pro-power/r2651dtsy10sc85/ribbon-cable-10-core-28awg-per/dp/2628362)| 1m | 1m | 50cm or less recommended, 1m max | 
| 6 way DIN plug | [CPC CN00039](https://cpc.farnell.com/webapp/wcs/stores/servlet/ProductDisplay?catalogId=10001&langId=69&urlRequestType=Base&partNumber=CN00039&storeId=10180) | 1 off | 1 |


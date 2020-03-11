## Introduction
### THIS BOM REFERS TO THE ISSUE 3 ANALOG BOARD AND IS SUBJECT TO CHANGE.
This page lists the parts needed for the optional Analog frontend for the 6-bit Board:

TODO: Add Photo

## Resistors

| Part Description | Supplier | Quantity |  Part Ref | Min Order | Notes |
| ---------------- | -------- | -------- | ---------- | ---------  |----- |
| 75R 0805 Resistor | [RS 679&#8209;1673](https://uk.rs-online.com/web/p/surface-mount-fixed-resistors/6791673) | 4 off | R1,R9-11 | 50 |
| 1K 0805 Resistors | [RS 740&#8209;9063](https://uk.rs-online.com/web/p/surface-mount-fixed-resistors/7409063) | 3 off | R2-4 | 50 |
| 10K 0805 Resistors |  | 1 off | R5 | 50 |
| 47K 0805 Resistors |  | 3 off | R6-8 | 50 |

## Capacitors

| Part Description | Supplier | Quantity |  Part Ref | Min Order | Notes |
| ---------------- | -------- | -------- | ---------- | ---------  |----- |
| 100nf 0805 Multilayer Ceramic Capacitor | [RS 464&#8209;6688](https://uk.rs-online.com/web/p/ceramic-multilayer-capacitors/4646688) | 5 off | C1-C5 | 50 | working voltage ≥ 10V |
| 10uF 0805 Multilayer Ceramic Capacitor | [RS 846&#8209;7313](https://uk.rs-online.com/web/p/mlccs-multilayer-ceramic-capacitors/8467313) | 4 off | C6-9 | 50 | working voltage ≥ 10V |

## Semiconductors

| Part Description | Supplier | Quantity |  Part Ref | Min Order | Notes |
| ---------------- | -------- | -------- | ---------- | ---------  |----- |
| MAX9108ESD+ | [Farnell 2515069](https://uk.farnell.com/maxim-integrated-products/max9108esd/comparator-quad-25ns-nsoic/dp/2515069)  | 2 off | U1,2 |  1 | SOIC-14 |
| TS12A44514DR | [RS 825&#8209;5368](https://uk.rs-online.com/web/p/multiplexer-switch-ics/8255368) | 1 off | U3 | 5 | SOIC-14 |
|  MAX5259EEE+ | [Farnell 2514646](https://uk.farnell.com/maxim-integrated-products/max5259eee/dac-8bit-octal-qsop-16/dp/2514646) | 1 off | U4 | 1 | QSOP-16 |
| MCP1754ST-3302 | [RS 755&#8209;9521](https://uk.rs-online.com/web/p/low-dropout-voltage-regulators/7559521) | 1 off | U5 | 5 | SOT23A package |
| TS5A3159ADBVR |[Farnell 3118293](https://uk.farnell.com/texas-instruments/ts5a3159adbvr/analogue-switch-1-ch-sot-23-6/dp/3118293) | 1 off | U6 | 1 | SOT23A package |
| Schottky diode MBR130LSFT1G  |[Farnell 2463407](https://uk.farnell.com/on-semiconductor/mbr130lsft1g/rectifier-1a-30v-sod-123fl/dp/2463407) | 1 off | D1 | 5 | SOD-123FL package |

Note there is an optional extra IC on the underside of the pcb (U7 - also MAX9108ESD+) this is not normally fitted

## Sockets / Connectors

| Part Description | Supplier | Quantity |  Part Ref | Min Order | Notes |
| ---------------- | -------- | -------- | ---------- | ---------  |----- |
| Samtec SSW-105-02-T-D-RA 2x5 way 0.1" female right angle PCB Header | [Farnell 2308470](https://uk.farnell.com/samtec/ssw-105-02-t-d-ra/connector-receptacle-2-54mm-ra/dp/2308470) | 1 off | P1 | 1 | 
| Samtec TLW-104-06-T-S 1x4 way male header |  [Farnell 2856893](https://uk.farnell.com/samtec/tlw-104-06-t-s/connector-header-4pos-1row-2-54mm/dp/2856893) | 1 off | P2 | 10 |
| Molex 53048-0610 Picoblade Connector|  [Farnell 1012260](https://uk.farnell.com/molex/53048-0610/connector-header-6pos-1row-1-25mm/dp/1012260) | 1 off | P3 | 1 |


## Cable assembly

| Part Description | Supplier | Quantity |  Min Order | Notes |
| ---------------- | -------- | -------- | ---------  | ----- |
| Molex 15134-0606 Picoblade Cable Assembly| [RS](https://uk.rs-online.com/web/p/wire-to-board-cable-assemblies/1617539/) | 1 off | 1 |
| 6 way DIN plug | [CPC CN00039](https://cpc.farnell.com/webapp/wcs/stores/servlet/ProductDisplay?catalogId=10001&langId=69&urlRequestType=Base&partNumber=CN00039&storeId=10180) | 1 off | 1 |

This cable assembly is 600mm long, and has a connector on each end. It can be cut in half, giving two identical 300mm long cables.

The computer end of the cable is obviously system specific. The 6-pin DIN connector listed above is suitable for the Amstrad CPC, BBC and Electron.

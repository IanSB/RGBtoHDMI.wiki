## Introduction

This page lists the parts needed for the Six Bit (Issue 2) or 6/8 Bit (Issue 3) version of RGBtoHDMI (by IanB)

The latest schematics are here:
- [github](https://github.com/hoglet67/RGBtoHDMI/tree/master/Kicad_6Bit/v4/rgb-to-hdmi.pdf)
- [raw.githack.com](https://raw.githack.com/hoglet67/RGBtoHDMI/master/Kicad_6Bit/v4/rgb-to-hdmi.pdf)

The latest gerbers are here:
- [Issue 4 12bit gerber](https://github.com/hoglet67/RGBtoHDMI/blob/master/Kicad_6Bit/v4/manufacturing/rgb-to-hdmi-Issue4.zip)

[[images/6bit.jpg]]

## Resistors

| Part Description | Supplier | Quantity |  Part Ref | Min Order | Notes |
| ---------------- | -------- | -------- | ---------- | ---------  |----- |
| 1K 0805 Resistor | [RS 740&#8209;9063](https://uk.rs-online.com/web/p/surface-mount-fixed-resistors/7409063) | 5 or 6 off | R1-5, R7| 50 | |
|Bourns 4606X-101-472LF 4K7 x 5 Resistor Network | [Farnell 9356240](https://uk.farnell.com/bourns/4606x-101-472lf/resistor-network-4k7/dp/9356240) | 3 off | RN1-3 | 1 |  |
## Capacitors

| Part Description | Supplier | Quantity |  Part Ref | Min Order | Notes |
| ---------------- | -------- | -------- | ---------- | ---------  |----- |
| 10uF 0805 Multilayer Ceramic Capacitor | [RS 846&#8209;7313](https://uk.rs-online.com/web/p/mlccs-multilayer-ceramic-capacitors/8467313) | 1 off | C1 | 50 | working voltage ≥ 10V |
| 100nf 0805 Multilayer Ceramic Capacitor | [RS 464&#8209;6688](https://uk.rs-online.com/web/p/ceramic-multilayer-capacitors/4646688) | 3 off | C2-C4 | 50 | working voltage ≥ 10V |

## Semiconductors

| Part Description | Supplier | Quantity |  Part Ref | Min Order | Notes |
| ---------------- | -------- | -------- | ---------- | ---------  |----- |
| XC9572XL-10VQG44C | [Farnell&nbsp;2831287](https://uk.farnell.com/xilinx/xc9572xl-10vqg44c/cpld-flash-10ns-100mhz-vqfp-44/dp/2831287) Alt:&nbsp;[Farnell&nbsp;2984660](https://uk.farnell.com/xilinx/xc9572xl-7vqg44c/cpld-34-i-o-0-to-70deg-c/dp/2984660)| 1 off | U1 | 1 | [Digikey](https://www.digikey.co.uk/product-detail/en/xilinx-inc/XC9572XL-10VQG44C/122-1448-ND/966629) or [Mouser](https://www.mouser.co.uk/ProductDetail/217-C9572XL-10VQG44C) also stock them |
| 3mm Green LED | [Farnell 1142509](https://uk.farnell.com/kingbright/l-934lgd/led-3mm-green-2mcd-568nm/dp/1142509) | 2 off | D1-2 | 5 |

## Sockets / Connectors

| Part Description | Supplier | Quantity |  Part Ref | Min Order | Notes |
| ---------------- | -------- | -------- | ---------- | ---------  |----- |
| 2x20 way 0.1" female PCB header | [Farnell&nbsp;2827916](https://uk.farnell.com/wurth-elektronik/61304021821/connector-rcpt-40pos-2row-2-54mm/dp/2827916) | 1 off | P1 | 1 | 
| Samtec TSW-106-08-L-D-RA 2x6 way 0.1" male right angle PCB Header| [RS 767-0934](https://uk.rs-online.com/web/p/pcb-headers/7670934)| 1 off | P2 | 1 | |
| 1x2 way 0.1" female PCB header | [Farnell 1593458](https://uk.farnell.com/multicomp/2212s-02sg-85/receptacle-tht-vertical-2-54mm/dp/1593458) | 1 off | P4 | 1 | |
| Samtec SLW-105-01-T-D 2x5 way female header | [Farnell 2984560](https://uk.farnell.com/samtec/slw-105-01-t-d/connector-rcpt-10pos-2row-2-54mm/dp/2984560) | 1 off | P5 | 1 | |

Notes:
   * P5 is only needed if any of the extension boards such as the analog board or 12 bit extender board is to be used

## Miscellaneous

| Part Description | Supplier | Quantity |  Part Ref | Min Order | Notes |
| ---------------- | -------- | -------- | ---------- | ---------  |----- |
| SPST Momentary Action Tactile Switch | [RS 758&#8209;1941](https://uk.rs-online.com/web/p/products/7581941/) Alt:&nbsp;[RS 758-1950](https://uk.rs-online.com/web/p/tactile-switches/7581950/) Longer:&nbsp;[RS 758-1957](https://uk.rs-online.com/web/p/tactile-switches/7581957/)| 4 off | SW1-SW4 | 20 |Cut pins flush with PCB before soldering|
| Black Plastic Protective Case for Raspberry Pi Zero | [Ebay](https://www.ebay.co.uk/itm/1Pcs-Black-Plastic-Protective-Case-for-Raspberry-Pi-Zero-JE-IJ/153961837151) (If this link is sold out, search for the description to the left as there are multiple sellers)| 1 off |  | 1 | Also available from China at a cheaper price e.g. [Ebay](https://www.ebay.co.uk/itm/Protective-Case-for-Raspberry-Pi-Zero-Black-Does-not-include-zero-Raspberry-Pi/292526953499)
| 11mm M2.5 threaded spacers | [CPC PC01982](https://cpc.farnell.com/ettinger/05-12-113/hex-spacer-standoff-m2-5-11mm/dp/PC01982) or [Farnell 2494583](https://uk.farnell.com/ettinger/05-12-113/standoff-hex-m-f-brass-11mm-m2/dp/2494583)   | 2 off |  | 1 or 10 | File about 0.5mm off the thread end as it is slightly too long |

[Drilling Template for above case](https://raw.githubusercontent.com/wiki/hoglet67/RGBtoHDMI/images/Drilling_template.pdf)

## Cable assembly

| Part Description | Supplier | Quantity |  Min Order | Notes |
| ---------------- | -------- | -------- | ---------  | ----- |
|12 way cable mounting IDC socket with strain relief | [Farnell 2215248](https://uk.farnell.com/amphenol/t812112a101ceu/socket-idc-s-relief-2-54mm-12way/dp/2215248) | 1 off | 1 | Use if 8 bit header fitted|
| 16 way IDC cable |  [Farnell 2628364](https://uk.farnell.com/pro-power/r2651dtsy16sc85/ribbon-cable-16-core-28awg-per/dp/2628364)| 1m | 1m | 50cm or less recommended, 1m max | 
| 6 way DIN plug | [CPC CN00039](https://cpc.farnell.com/webapp/wcs/stores/servlet/ProductDisplay?catalogId=10001&langId=69&urlRequestType=Base&partNumber=CN00039&storeId=10180) | 1 off | 1 | For BBC Micro |
| 9 Way D Type IDC plug |  [Farnell 1099298](https://uk.farnell.com/multicomp/8fsm09p-30n1-fec/plug-idc-d-unthreaded-9way/dp/1099298) | | 1 | For PC (plug) |
| 9 Way D Type IDC socket |  [Farnell 1099302](https://uk.farnell.com/multicomp/8fsm09s-30n4-fec/connector-d-sub-receptacle-idc/dp/1099302)| | 1 | Alt For PC (socket)|
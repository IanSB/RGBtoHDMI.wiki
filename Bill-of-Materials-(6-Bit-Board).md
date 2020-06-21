## Introduction

This page lists the parts needed for the Six Bit (Issue 2) or 6/8 Bit (Issue 3) version of RGBtoHDMI (by IanB)

The latest schematics are here:
- [github](https://github.com/hoglet67/RGBtoHDMI/tree/master/Kicad_6Bit/v3_Standard/rgb-to-hdmi.pdf)
- [raw.githack.com](https://raw.githack.com/hoglet67/RGBtoHDMI/master/Kicad_6Bit/v3_Standard/rgb-to-hdmi.pdf)

The latest gerbers are here:
- [Issue 3 6/8bit gerber](https://github.com/hoglet67/RGBtoHDMI/blob/master/Kicad_6Bit/v3_Standard/manufacturing/rgb-to-hdmi-issue3-standard.zip)

[[images/6bit.jpg]]

## Resistors

| Part Description | Supplier | Quantity |  Part Ref | Min Order | Notes |
| ---------------- | -------- | -------- | ---------- | ---------  |----- |
| 1K 0805 Resistor | [RS 740&#8209;9063](https://uk.rs-online.com/web/p/surface-mount-fixed-resistors/7409063) | 5 or 6 off | R1-5, R7| 50 | R7 for 6/8 BIT ISSUE 3 BOARD ONLY (Should be installed to indicate full 8 bit header fitted)|
| 10K 0805 Resistor | [RS 740&#8209;9072](https://uk.rs-online.com/web/p/surface-mount-fixed-resistors/7409072) | 1 off | R6 | 50 |
| OPTION A: Bourns 4605X-101-472LF 4K7 x 4 Resistor Network | [Farnell 9356100](https://uk.farnell.com/bourns/4605x-101-472lf/resistor-network-4k7/dp/9356100) | 2 off | RN1-2 | 1 | SIX BIT ISSUE 2 BOARD ONLY|
| OPTION B: Bourns 4606X-101-472LF 4K7 x 5 Resistor Network | [Farnell 9356240](https://uk.farnell.com/bourns/4606x-101-472lf/resistor-network-4k7/dp/9356240) | 2 off | RN1-2 | 1 | 6/8 BIT ISSUE 3 BOARD ONLY (Must be fitted even if fitting 6 bit header on 8 bit board)|
## Capacitors

| Part Description | Supplier | Quantity |  Part Ref | Min Order | Notes |
| ---------------- | -------- | -------- | ---------- | ---------  |----- |
| 10uF 0805 Multilayer Ceramic Capacitor | [RS 846&#8209;7313](https://uk.rs-online.com/web/p/mlccs-multilayer-ceramic-capacitors/8467313) | 1 off | C1 | 50 | working voltage ≥ 10V |
| 100nf 0805 Multilayer Ceramic Capacitor | [RS 464&#8209;6688](https://uk.rs-online.com/web/p/ceramic-multilayer-capacitors/4646688) | 3 off | C2-C4 | 50 | working voltage ≥ 10V |

## Semiconductors

| Part Description | Supplier | Quantity |  Part Ref | Min Order | Notes |
| ---------------- | -------- | -------- | ---------- | ---------  |----- |
| XC9572XL-10VQG44C | [Farnell&nbsp;2831287](https://uk.farnell.com/xilinx/xc9572xl-10vqg44c/cpld-flash-10ns-100mhz-vqfp-44/dp/2831287) Alt:&nbsp;[Farnell&nbsp;2984660](https://uk.farnell.com/xilinx/xc9572xl-7vqg44c/cpld-34-i-o-0-to-70deg-c/dp/2984660)| 1 off | U1 | 1 | Currently [Digikey](https://www.digikey.co.uk/product-detail/en/xilinx-inc/XC9572XL-10VQG44C/122-1448-ND/966629) or [Mouser](https://www.mouser.co.uk/ProductDetail/217-C9572XL-10VQG44C) are a quarter of the Farnell price|
| 3mm Green LED | [Farnell 1142509](https://uk.farnell.com/kingbright/l-934lgd/led-3mm-green-2mcd-568nm/dp/1142509) | 2 off | D1-2 | 5 |

## Sockets / Connectors

| Part Description | Supplier | Quantity |  Part Ref | Min Order | Notes |
| ---------------- | -------- | -------- | ---------- | ---------  |----- |
| 2x20 way 0.1" female PCB header | [Farnell&nbsp;2827916](https://uk.farnell.com/wurth-elektronik/61304021821/connector-rcpt-40pos-2row-2-54mm/dp/2827916) | 1 off | P1 | 1 | 
| OPTION A: Samtec TSW-105-08-L-D-RA 2x5 way 0.1" male right angle PCB Header| [RS 767-0915](https://uk.rs-online.com/web/p/pcb-headers/7670915)| 1 off | P2 | 1 | Fit on 6/8 Bit Issue 3 Board for 6 bit support. Always fit on Six Bit Issue 2 Board. |
| OPTION B: Samtec TSW-106-08-L-D-RA 2x6 way 0.1" male right angle PCB Header| [RS 767-0934](https://uk.rs-online.com/web/p/pcb-headers/7670934)| 1 off | P2 | 1 | Fit on 6/8 Bit Issue 3 Board for 8 bit support|
| 1x2 way 0.1" female PCB header | [Farnell 2827907](https://uk.farnell.com/wurth-elektronik/61302011821/connector-rcpt-20pos-1row-2-54mm/dp/2827907) | 1 off | P4 | 1 | cut as required |
| Samtec SLW-104-01-T-S 1x4 way female header | [RS 180-0389](https://uk.rs-online.com/web/p/pcb-sockets/1800389) | 1 off | P5 | 10 | 

Notes:
   * P3 should not be fitted (as the Pi can program the CPLD)
   * P5 is only needed if any of the extension boards such as the analog board is to be used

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
|OPTION A: 10 way cable mounting IDC socket with strain relief | [Farnell 2215247](https://uk.farnell.com/amphenol/t812110a101ceu/socket-idc-s-relief-2-54mm-10way/dp/2215247) | 1 off | 1 | Use if 6 bit header fitted|
|OPTION B: 12 way cable mounting IDC socket with strain relief | [Farnell 2215248](https://uk.farnell.com/amphenol/t812112a101ceu/socket-idc-s-relief-2-54mm-12way/dp/2215248) | 1 off | 1 | Use if 8 bit header fitted|
| 10 way IDC cable |  [Farnell 2628362](https://uk.farnell.com/pro-power/r2651dtsy10sc85/ribbon-cable-10-core-28awg-per/dp/2628362)| 1m | 1m | 50cm or less recommended, 1m max | 
| 6 way DIN plug | [CPC CN00039](https://cpc.farnell.com/webapp/wcs/stores/servlet/ProductDisplay?catalogId=10001&langId=69&urlRequestType=Base&partNumber=CN00039&storeId=10180) | 1 off | 1 |


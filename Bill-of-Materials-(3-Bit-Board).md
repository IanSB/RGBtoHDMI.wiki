## Introduction

This page lists the parts needed for the 3-Bit (Beeb) version of RGBtoHDMI (by Hoglet):

The original schematics are here:
- [github](https://github.com/hoglet67/RGBtoHDMI/tree/master/kicad/v4/rgb-to-hdmi.pdf)
- [raw.githack.com](https://raw.githack.com/hoglet67/RGBtoHDMI/master/kicad/v4/rgb-to-hdmi.pdf)
  
(Please use the 6 bit design for new builds)

[[images/IMG_1390.JPG]]

## Resistors

| Part Description | Supplier | Quantity |  Part Ref | Min Order | Notes |
| ---------------- | -------- | -------- | ---------- | ---------  |----- |
| 220R 0805 Resistor | [RS 223&#8209;0332](https://uk.rs-online.com/web/p/surface-mount-fixed-resistors/2230332) | 2 off | R4, R5 |  50 |
| 10K 0805 Resistor | [RS 740&#8209;9072](https://uk.rs-online.com/web/p/surface-mount-fixed-resistors/7409072) | 4 off | R1-R3, R6 | 50 |

## Capacitors

| Part Description | Supplier | Quantity |  Part Ref | Min Order | Notes |
| ---------------- | -------- | -------- | ---------- | ---------  |----- |
| 100nf 0805 Multilayer Ceramic Capacitor | [RS 464&#8209;6688](https://uk.rs-online.com/web/p/ceramic-multilayer-capacitors/4646688) | 4 off | C1, C4-C6 | 50 | working voltage ≥ 10V |
| 10uF 0805 Multilayer Ceramic Capacitor | [RS 846&#8209;7313](https://uk.rs-online.com/web/p/mlccs-multilayer-ceramic-capacitors/8467313) | 2 off | C2-C3 | 50 | working voltage ≥ 10V |

## Semiconductors

| Part Description | Supplier | Quantity |  Part Ref | Min Order | Notes |
| ---------------- | -------- | -------- | ---------- | ---------  |----- |
| XC9572XL-10VQG44C | [Farnell&nbsp;2831287](https://uk.farnell.com/webapp/wcs/stores/servlet/ProductDisplay?catalogId=15001&langId=44&urlRequestType=Base&partNumber=2831287&storeId=10151) | 1 off | U1 | 1 |
| SN74LS08D 14-pin SOIC | [RS 663&#8209;2375](https://uk.rs-online.com/web/p/products/6632375/) | 1 off | U2 | 5 |
| Green 0805 LED | [RS 861&#8209;0037](https://uk.rs-online.com/web/p/visible-leds/8610037/) | 2 off | D1-D2 | 50 |

## Sockets / Connectors

| Part Description | Supplier | Quantity |  Part Ref | Min Order | Notes |
| ---------------- | -------- | -------- | ---------- | ---------  |----- |
| 2x20 way 0.1" female PCB header | [Farnell&nbsp;2827916](https://uk.farnell.com/wurth-elektronik/61304021821/connector-rcpt-40pos-2row-2-54mm/dp/2827916) | 1 off | P1 | 1 | 
| 1x2 / 1x3 / 1x6 way right angle 0.1" male PCB header (low profile)  | [RS 251&#8209;8654](https://uk.rs-online.com/web/p/pcb-headers/2518654/?)| 1 off | P2,P3,P6 | 10 | part is 36-way, break as required |
| 1x2 way 0.1" female PCB header | [Farnell 2827907](https://uk.farnell.com/wurth-elektronik/61302011821/connector-rcpt-20pos-1row-2-54mm/dp/2827907) | 1 off | P4 | 1 | cut as required |
| 1x6 way Molex KK 254 7478 right angle PCB Header| [RS 679&#8209;5473](https://uk.rs-online.com/web/p/pcb-headers/6795473)| 1 off | P5 | 10 | 

## Miscellaneous

| Part Description | Supplier | Quantity |  Part Ref | Min Order | Notes |
| ---------------- | -------- | -------- | ---------- | ---------  |----- |
| SPST Momentary Action Tactile Switch | [RS 758&#8209;1941](https://uk.rs-online.com/web/p/products/7581941/) | 4 off | SW1-SW4 | 20 |
| 11mm M2.5 threaded spacers | [CPC PC01988](https://cpc.farnell.com/webapp/wcs/stores/servlet/ProductDisplay?catalogId=10001&langId=69&urlRequestType=Base&partNumber=PC01988&storeId=10180) | 4 off |  | 50 |

## Cable assembly

| Part Description | Supplier | Quantity |  Min Order | Notes |
| ---------------- | -------- | -------- | ---------  | ----- |
| 1x6 Molex KK 254 2695 connector housing | [RS 679-5391](https://uk.rs-online.com/web/p/pcb-connector-housings/6795391) | 1 off | 10 |
| Molex KK 254 2759 crimp terminal contacts | [RS 172-9178](https://uk.rs-online.com/web/p/pcb-connector-contacts/1729178) | 6 off | 100 |
| 6 way DIN plug | [CPC CN00039](https://cpc.farnell.com/webapp/wcs/stores/servlet/ProductDisplay?catalogId=10001&langId=69&urlRequestType=Base&partNumber=CN00039&storeId=10180) | 1 off | 1 |
| 6 core flexible security/alarm cable | local electrical shop | 1M | |

You can just about attach the crimp connectors to the cable with pliers, but I would not want to do this for 10 sets of cable. I ended up buying this tool from Amazon:
https://www.amazon.co.uk/gp/product/B002AVVO7K

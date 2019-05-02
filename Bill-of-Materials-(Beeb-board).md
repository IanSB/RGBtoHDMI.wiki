# RGB to HDMI Bill of Materials

## Introduction

This page lists the parts I used for the first batch of RGBtoHDMI boards.

(Apart from the capacitors which were out of stock, so I substituted).

It is not really cost effective to buy the parts for a single board.

Ideally one person needs to order the parts for 10 boards, and the split these into "kits".

## PCB assembly

| Part Description | Supplier | Quantity |  Part Ref | Min Order | Notes |
| ---------------- | -------- | -------- | ---------- | ---------  |----- |
| 220R 0805 Resistor | [RS 223&#8209;0332](https://uk.rs-online.com/web/p/surface-mount-fixed-resistors/2230332) | 2 off | R4, R5 |  50 |
| 10K 0805 Resistor | [RS 740&#8209;9072](https://uk.rs-online.com/web/p/surface-mount-fixed-resistors/7409072) | 4 off | R1-R3, R6 | 50 |
| 100nf 0805 Multilayer Ceramic Capacitor | [RS 464&#8209;6688](https://uk.rs-online.com/web/p/ceramic-multilayer-capacitors/4646688) | 4 off | C1, C4-C6 | 50 | working voltage ≥ 10V |
| 10uF 0805 Multilayer Ceramic Capacitor | [RS 885&#8209;1698](https://uk.rs-online.com/web/p/ceramic-multilayer-capacitors/8851698/) | 2 off | C2-C3 | 50 | working voltage ≥ 10V |
| Green 0805 LED | [RS 861&#8209;0037](https://uk.rs-online.com/web/p/visible-leds/8610037/) | 2 off | D1-D2 | 50 |
| XC9572XL-10VQG44C | [Farnell&nbsp;2831287](https://uk.farnell.com/webapp/wcs/stores/servlet/ProductDisplay?catalogId=15001&langId=44&urlRequestType=Base&partNumber=2831287&storeId=10151) | 1 off | U1 | 1 |
| SN74LS08D 14-pin SOIC | [RS 663&#8209;2375](https://uk.rs-online.com/web/p/products/6632375/) | 1 off | U2 | 5 |
| SPST Momentary Action Tactile Switch | [RS 758&#8209;1941](https://uk.rs-online.com/web/p/products/7581941/) | 4 off | SW1-SW4 | 20 |
| 2x20 way 0.1" female PCB header | [RS 173&#8209;1073](https://uk.rs-online.com/web/p/pcb-sockets/1731073) [Farnell&nbsp;2827916](https://uk.farnell.com/wurth-elektronik/61304021821/connector-rcpt-40pos-2row-2-54mm/dp/2827916) | 1 off | P1 | 11 <br/> 1 | 
| 1x2 / 1x3 / 1x6 way right angle 0.1" male PCB header (low profile)  | [RS 251&#8209;8654](https://uk.rs-online.com/web/p/pcb-headers/2518654/?)| 1 off | P2,P3,P6 | 10 | part is 36-way, break as required |
| 1x2 way 0.1" female PCB header | [RS 154&#8209;8312](https://uk.rs-online.com/web/p/pcb-sockets/1548312)  | 1 off | P1 | 11 | 
| 1x6 way Molex KK 254 7478 right angle PCB Header| [RS 679&#8209;5473](https://uk.rs-online.com/web/p/pcb-headers/6795473)| 1 off | P5 | 10 | 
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

## Raspberry Pi

| Part Description | Supplier | Notes  |
| ---------------- | -------- | ------ |
| Raspberry Pi Zero Essentials Kit | [Pi Hut](https://thepihut.com/collections/raspberry-pi-kits-and-bundles/products/raspberry-pi-zero-essential-kit)  | cheapest way to buy a Pi Zero now |
| Micro SD card | [PiHut](https://thepihut.com/products/blank-micro-sd-cards?variant=12264303165502) | any size will do |
| Adafruit Mini HDMI Cable | [PiHut](https://thepihut.com/products/adafruit-mini-hdmi-to-hdmi-cable-5-feet) | or use a full size cable, and the adapter in the essentials kit 
| Adafruit Serial Cable |[PiHut](https://thepihut.com/products/adafruit-usb-to-ttl-serial-cable) | optional, for diagnostics |

A Pi Zero W can be used instead.

## PCB manufacture

The latest gerber files are here:<br>
https://github.com/hoglet67/RGBtoHDMI/blob/master/kicad/v4/manufacturing/manufacturing.zip

Just upload these to Seed Studio:<br>
https://www.seeedstudio.com/fusion_pcb.html

The price for 10 boards, including shipping, works out at about £12.00

## CPLD Programming

I use the following clone of the Xilinx Platform Cable: <br>
https://www.ebay.co.uk/itm/Xilinx-Platform-USB-Download-Cable-Jtag-Programmer-FPGA-CPLD-C-Mod-XC2C64A-M102-/272154533106

The Jedec file can be found here:<br>
https://github.com/hoglet67/RGBtoHDMI/tree/master/vhdl


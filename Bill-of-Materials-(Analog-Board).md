## Introduction
### THIS BOM REFERS TO THE ISSUE 3 ANALOG BOARD.
This page lists the parts needed for the optional Analog frontend for the 6-12 bit Board.  
This board is plugged into the 6, 8 or 12 bit board and adds support for a limited range of computers with analog RGB or YUV output. It provides an external 6 way IDC connector so that cables for different computers can be easily swapped and it will also work with any 3 bit TTL computer like the BBC so you don't have to remove the board to use those computers as well.

Latest schematics are here:
- [github](https://github.com/hoglet67/RGBtoHDMI/tree/master/kicad_analog_6bit/V3/analog.pdf)
- [raw.githack.com](https://raw.githack.com/hoglet67/RGBtoHDMI/master/kicad_analog_6bit/V3/analog.pdf)

Latest gerbers are here:
- [Issue 3 gerber](https://github.com/hoglet67/RGBtoHDMI/blob/master/kicad_analog_6bit/V3/manufacturing/analog-issue3.zip)

Front:
[[images/V3_analog_front.jpg]]

Back:
[[images/V3_analog_back.jpg]]

Fitting:
[[images/edge.jpg]]

## Resistors

| Part Description | Supplier | Quantity |  Part Ref | Min Order | Notes |
| ---------------- | -------- | -------- | ---------- | ---------  |----- |
| 470R 0805 Resistor | [RS 679-1428](https://uk.rs-online.com/web/p/surface-mount-fixed-resistors/6791428) | 1 off | R1 | 50 |
| 75R 0805 Resistor | [RS 679&#8209;1673](https://uk.rs-online.com/web/p/surface-mount-fixed-resistors/6791673) | 3 off | R9-11 | 50 |
| 1K 0805 Resistors | [RS 740&#8209;9063](https://uk.rs-online.com/web/p/surface-mount-fixed-resistors/7409063) | 3 off | R2-4 | 50 |
| 10K 0805 Resistors | [RS 740&#8209;9072](https://uk.rs-online.com/web/p/surface-mount-fixed-resistors/7409072) | 1 off | R5 | 50 |
| 47K 0805 Resistors | [RS 905&#8209;2928](https://uk.rs-online.com/web/p/surface-mount-fixed-resistors/9052928) | 3 off | R6-8 | 50 |

## Capacitors

| Part Description | Supplier | Quantity |  Part Ref | Min Order | Notes |
| ---------------- | -------- | -------- | ---------- | ---------  |----- |
| 100nf 0805 Multilayer Ceramic Capacitor | [RS 464&#8209;6688](https://uk.rs-online.com/web/p/ceramic-multilayer-capacitors/4646688) | 5 off | C1-C5 | 50 | working voltage ≥ 10V |
| 10uF 0805 Multilayer Ceramic Capacitor | [RS 846&#8209;7313](https://uk.rs-online.com/web/p/mlccs-multilayer-ceramic-capacitors/8467313) | 4 off | C6-9 | 50 | working voltage ≥ 10V |

## Semiconductors

| Part Description | Supplier | Quantity |  Part Ref | Min Order | Notes |
| ---------------- | -------- | -------- | ---------- | ---------  |----- |
| MAX9108ESD+ | [Farnell 2515069](https://uk.farnell.com/maxim-integrated-products/max9108esd/comparator-quad-25ns-nsoic/dp/2515069)  | 2 off | U1,2 |  1 | SOIC-14 |
| 74LVC4066D | [RS 051-0493](https://uk.rs-online.com/web/p/multiplexer-switch-ics/0510493/) | 1 off | U3 | 10 | SOIC-14 |
|  MAX5259EEE+ | [Farnell 2514646](https://uk.farnell.com/maxim-integrated-products/max5259eee/dac-8bit-octal-qsop-16/dp/2514646) | 1 off | U4 | 1 | QSOP-16 |
| MCP1754ST-3302 | [RS 755&#8209;9521](https://uk.rs-online.com/web/p/low-dropout-voltage-regulators/7559521) | 1 off | U5 | 5 | SOT23A package |
| TS5A3159ADBVR |[Farnell 3118293](https://uk.farnell.com/texas-instruments/ts5a3159adbvr/analogue-switch-1-ch-sot-23-6/dp/3118293) | 1 off | U6 | 1 | SOT23A package |
| Schottky diode MBR130LSFT1G  |[Farnell 2463407](https://uk.farnell.com/on-semiconductor/mbr130lsft1g/rectifier-1a-30v-sod-123fl/dp/2463407) | 1 off | D1 | 5 | SOD-123FL package |

Note there is an optional extra IC on the underside of the pcb (U7 - also MAX9108ESD+) this is not normally fitted

## Sockets / Connectors

| Part Description | Supplier | Quantity |  Part Ref | Min Order | Notes |
| ---------------- | -------- | -------- | ---------- | ---------  |----- |
| Samtec SSW-106-02-T-D-RA 2x5 way 0.1" female right angle PCB Header | [Farnell 2779580](https://uk.farnell.com/samtec/ssw-106-02-t-d-ra/connector-rcpt-12pos-2row-2-54mm/dp/2779580) | 1 off | P1 | 1 | 
| Samtec TLW-104-06-T-S 1x4 way male header |  [RS 198-2815](https://uk.rs-online.com/web/p/pcb-headers/1982815) | 1 off | P2 | 1 | Long side of pins goes in PCB |
| Samtec TLW-101-06-T-S 1x1 way male header |  [RS 198-2806](https://uk.rs-online.com/web/p/pcb-headers/1982806) | 2 off | P6, P7  | 1 |P6 & P7 should be trimmed flush with the plastic to act as support/spacers (see photo)|
| 6 Way IDC header (vertical)|  [Farnell 2215302](https://uk.farnell.com/amphenol/t821106a1s100ceu/header-vertical-2-54mm-6way/dp/2215302) | 1 off | P4 | 1 |

Note after trimming their pins as mentioned above, P6 and P7 act as feet and rest on top of the Pi zero's camera connector to stop P2 on the analog board from falling out of it's socket if you push down on the six way header which might result in the bottom of the analog board shorting against components on the Pi zero.

## Cable assembly

| Part Description | Supplier | Quantity |  Min Order | Notes |
| ---------------- | -------- | -------- | ---------  | ----- |
| 6 Way IDC header | [Farnell 2215245](https://uk.farnell.com/amphenol/t812106a101ceu/socket-idc-s-relief-2-54mm-6way/dp/2215245) | 1 off | 1 |
| 6 way Ribbon cable | [Farnell 2628361](https://uk.farnell.com/pro-power/r2651dtsy06sc85/ribbon-cable-6-core-28awg-per/dp/2628361) | 1 off | 1 |
| 6 way DIN plug | [Farnell 2787094](https://uk.farnell.com/pro-signal/ps000054/din-audio-video-conn-plug-6pos/dp/2787094) | 1 off | 1 |

The computer end of the cable is obviously system specific. The 6-pin DIN connector listed above is suitable for the Amstrad CPC, BBC and Electron.


## Alternative RGB Input Connector (Not required if using above connectors)

Instead of using the 6 way IDC header (P4), there is space for a molex picoblade connector (P3) and you can buy a premade cable with such connectors on both ends which can be cut in half to provide two picoblade to bare end cables which can be connected to 6 way DIN or other suitable connectors as above.

| Part Description | Supplier | Quantity |  Part Ref | Min Order | Notes |
| ---------------- | -------- | -------- | ---------- | ---------  |----- |
| Molex 53048-0610 Picoblade Connector|  [Farnell 1012260](https://uk.farnell.com/molex/53048-0610/connector-header-6pos-1row-1-25mm/dp/1012260) | 1 off | P3 | 1 |
| Molex 15134-0606 Picoblade Cable Assembly| [RS](https://uk.rs-online.com/web/p/wire-to-board-cable-assemblies/1617539/) | 1 off |   | 1 |

## Theory of operation

The interface is a collection of comparators and a set of Digital to Analog voltage outputs which are used to set the reference levels for those comparators. Together these effectively form a set of 1 bit Analog to Digital converters which are used to "level slice" the incoming video.

A normal A to D would take an analog input and output a stream of numbers representing the video voltage level as it changes and that would also include any noise in the signal. The comparators in the above 1 bit converters output a logic high or low depending if the incoming voltage is above or below the level set by the DAC connected to each associated comparator.

If you consider the simplest source which is monochrome composite video such as the Ohio Superboard, TRS80 Model I or Apple II the video output on those only has 3 levels: sync level, black level and white level. To extract this information, you set the voltage references on two comparators, one to detect the difference between sync and video and one to detect the difference between black and white and these are then output at TTL levels to feed into the TTL input of RGBtoHDMI in the same way as CGA or EGA signals.

In a normal 1v peak to peak mono video signal the sync is between approx 0v and 0.3v and the video is between 0.3v and 1v so you would set the sync DAC voltage to approx 0.15v and the video (Y) DAC voltage to 0.65v. For the DAC settings, 0 = 0v and 254 = 3.3v (255 means disabled) and you could calculate the initial values from that although in practice it is easier to vary the values up & down until the input breaks and then set the level half way between those extremes. Unused DACs are set to 255.

For YUV, there are extra comparators for the U & V channels and RGBS mode is also implemented similarly but there is an additional DAC & comparator for the separate sync. In fact there are two comparators for each of the YUV / RGB channels (Lo & Hi) so that they can detect up to 3 levels each and that is enough to discriminate the three video levels on each of the RGB signals on the Spectrum +2A & +3, the Amstrad CPC 464, 664 & 6128 (not 6128 plus) and any system that uses the Motorola 6847 video chip which has 3 levels each of YUV such as Tandy Color Computer, Dragon & Atom. It effectively turns the analog outputs of those sources into a TTL EGA style signal although the TTL levels represent different colours to the EGA standard so you have to select a different palette in the palette menu. (The video is stored in an 8 bit per pixel frame buffer which uses a colour look up table to set the final RGB output colours and those tables are set from the palette menu)

This approach results in a completely noise free output as the signal has effectively been re-quantised to just a few levels and it works extremely well when there is enough difference between the voltage levels of the video source but it won't work at all if the voltage levels are too close together so they can't be reliably separated due to noise.

There is also an optional clamp circuit for any sources that are AC coupled via a capacitor and an additional comparator chip (U7) can be fitted on the back of the analog board which increases the number of detectable levels from 3 to 4 and this can be used to get it working with the TI99/4a and other systems based on the same TI video chip like MSX1 & Colecovision but performance is marginal with those due to the video levels being a bit too close together. Note I think this only works with the PAL version of the TI99/4a which has YUV out as the NTSC version has composite colour video directly out of the video chip.

There is a possibility that the DAC levels might have to be manually tweaked on a per machine basis if there is too much variation in output voltage levels from machine to machine (of the same type) but this would only have to be done once during initial setup similar to the auto calibration of the sampling phase but there haven't been enough different machines tested so far to determine that.

When everything is setup correctly and combined with the pixel accurate sampling of the RGBtoHDMI converter it results in a completely noise free perfectly sampled signal which in most cases is going to be indistinguishable from the output of an emulator.
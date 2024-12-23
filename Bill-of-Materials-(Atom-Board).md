## Introduction

This is a bill of materials for the Atom Video to HDMI Adapter with predominantly digikey part numbers (thanks to John Kortink for these)

Latest schematics are here:
- [github](https://github.com/hoglet67/RGBtoHDMI/tree/master/kicad_atom/v2/rgb-to-hdmi.pdf)
- [raw.githack.com](https://raw.githack.com/hoglet67/RGBtoHDMI/master/kicad_atom/v2/rgb-to-hdmi.pdf)

Note the 6 bit board combined with the analog board will also work with the Atom but DIY construction of this board might be easier at it is mostly through-hole.

[[images/atom_video_to_hdmi1.jpg]]

## Resistors

All resistors are standard metal film (0.3W or 0.6W) 1%

|  Part Description | Supplier | Quantity | Part Ref | Notes |
|-------------------|----------|----------|----------|-------|
| 100R | [13-MFR-25FRF52-100RCT-ND](https://www.digikey.co.uk/en/products/result?keywords=13-MFR-25FRF52-100RCT-ND)<br>MFR-25FRF52-100R<br>RES 100 OHM 1% 1/4W AXIAL | 1 | R1 |  |
| 330R | [13-MFR-25FRF52-330RCT-ND](https://www.digikey.co.uk/en/products/result?keywords=13-MFR-25FRF52-330RCT-ND)<br>MFR-25FRF52-330R<br>RES 330 OHM 1% 1/4W AXIAL | 2 | R23-24 |  |
| 430R | [13-MFR-25FRF52-430RCT-ND](https://www.digikey.co.uk/en/products/result?keywords=13-MFR-25FRF52-430RCT-ND)<br>MFR-25FRF52-430R<br>RES 430 OHM 1% 1/4W AXIAL | 1 | R7 |  |
| 470R | [13-MFR-25FRF52-470RCT-ND](https://www.digikey.co.uk/en/products/result?keywords=13-MFR-25FRF52-470RCT-ND)<br>MFR-25FRF52-470R<br>RES 470 OHM 1% 1/4W AXIAL | 10 | R8-9,R12-19 |  |
| 1K0 | [13-MFR-25FRF52-1KCT-ND](https://www.digikey.co.uk/en/products/result?keywords=13-MFR-25FRF52-1KCT-ND)<br>MFR-25FRF52-1K<br>RES 1K OHM 1% 1/4W AXIAL | 1 | R6 |  |
| 1K1 | [13-MFR-25FRF52-1K1CT-ND](https://www.digikey.co.uk/en/products/result?keywords=13-MFR-25FRF52-1K1CT-ND)<br>MFR-25FRF52-1K1<br>RES 1.1K OHM 1% 1/4W AXIAL | 2 | R2,4 |  |
| 5K6 | [13-MFR-25FRF52-5K6CT-ND](https://www.digikey.co.uk/en/products/result?keywords=13-MFR-25FRF52-5K6CT-ND)<br>MFR-25FRF52-5K6<br>RES 5.6K OHM 1% 1/4W AXIAL | 1 | R10 |  |
| 7K5 | [13-MFR-25FRF52-7K5CT-ND](https://www.digikey.co.uk/en/products/result?keywords=13-MFR-25FRF52-7K5CT-ND)<br>MFR-25FRF52-7K5<br>RES 7.5K OHM 1% 1/4W AXIAL | 2 | R3,5 |  |
| 10K | [13-MFR-25FRF52-10KCT-ND](https://www.digikey.co.uk/en/products/result?keywords=13-MFR-25FRF52-10KCT-ND)<br>MFR-25FRF52-10K<br>RES 10K OHM 1% 1/4W AXIAL | 3 | R20-22 |  |
| 12K | [13-MFR-25FRF52-12KCT-ND](https://www.digikey.co.uk/en/products/result?keywords=13-MFR-25FRF52-12KCT-ND)<br>MFR-25FRF52-12K<br>RES 12K OHM 1% 1/4W AXIAL | 1 | R11 |  |
| 1K Preset | [3386P-102LF-ND](https://www.digikey.co.uk/en/products/result?keywords=3386P-102LF-ND)<br>3386P-1-102LF<br>TRIMMER 1K OHM 0.5W PC PIN TOP | 2 | RV1-2 | check footprint<br>matches Bourns 3386P<br>if substituting |

## Capacitors

|  Part Description | Supplier | Quantity | Part Ref | Notes |
|-------------------|----------|----------|----------|-------|
| 27pF ceramic |  | 2 | C2-3 | not normally fitted |
| 47nF multilayer ceramic | [56-K473K15X7RF53H5G-ND](https://www.digikey.co.uk/en/products/result?keywords=56-K473K15X7RF53H5G-ND)<br>K473K15X7RF53H5G<br>K 50V 47NF 10% X7R BULK GREEN AU | 2 | C5-6 | 5mm pin spacing |
| 100nF multilayer ceramic | [56-K104K15X7RH53H5G-ND](https://www.digikey.co.uk/en/products/result?keywords=56-K104K15X7RH53H5G-ND)<br>K104K15X7RH53H5G<br>K 100V 100NF 10% X7R BULK GREEN | 4 | C1,7-8,18 | 5mm pin spacing |
| 100nF multilayer axial ceramic | [BC5250CT-ND](https://www.digikey.co.uk/en/products/result?keywords=BC5250CT-ND)<br>A104M15X7RF5TAA<br>CAP CER 0.1UF 50V X7R AXIAL | 3 | C10-12 | |
| 100nF 0805 multilayer ceramic | [Farnell 1907331](https://uk.farnell.com/tdk/c2012x7r2a104k125aa/cap-0-1-f-100v-10-x7r-0805/dp/1907331) | 3 | C9,14-15 | min order 5 |
| 10uF >16V electrolytic | [Farnell 2917914](https://uk.farnell.com/panasonic/eca2am100i/cap-10uf-100v-alu-elec-radial/dp/2917914) | 4 | C4,13,16-17 | min order 5 |

Note: C2-3 (on the schematic) do not normally need to be fitted. They are marked as NF on the PCB.

## Semiconductors

|  Part Description | Supplier | Quantity | Part Ref | Notes |
|-------------------|----------|----------|----------|-------|
| SN74LVC1G66DBV  | [296-13253-1-ND](https://www.digikey.co.uk/en/products/result?keywords=296-13253-1-ND)<br>SN74LVC1G66DBVR<br>IC SWITCH SPST-NOX1 10OHM SOT23 | 1 | U1 | needs to be SOT-23 package |
| LM319N | [LM319NNS/NOPB-ND](https://www.digikey.co.uk/en/products/result?keywords=LM319NNS/NOPB-ND)<br>LM319N/NOPB<br>IC COMPARATOR 2 GEN PUR 14DIP | 3 | U2-4 | TI or ST preferred |
| XC9572XL-10VQG44C | [122-1448-ND](https://www.digikey.co.uk/en/products/result?keywords=122-1448-ND)<br>XC9572XL-10VQG44C<br>IC CPLD 72MC 10NS 44VQFP | 1 | U5 | |
| LE33CZ | [497-4258-1-ND](https://www.digikey.co.uk/en/products/result?keywords=497-4258-1-ND)<br>LE33CZ-TR<br>IC REG LINEAR 3.3V 100MA TO92-3 | 1 | U6 |  |
| 3mm Green LED | [516-HLMP-Y802-F0000-ND](https://www.digikey.co.uk/en/products/result?keywords=516-HLMP-Y802-F0000-ND)<br>HLMP-Y802-F0000<br>LED GREEN CLEAR T-1 T/H | 2 | D1-2 |  |

## Sockets / Connectors

|  Part Description | Supplier | Quantity | Part Ref | Notes |
|-------------------|----------|----------|----------|-------|
| 14 pin IC socket | [CPC SC06494](https://cpc.farnell.com/unbranded/634014/ic-socket-14-pin-0-3/dp/SC06494) | 3 |  |  |
| 2x5 pin male box header |[CPC CN17031](https://cpc.farnell.com/wurth-elektronik/61201021621/header-2-54mm-vertical-10way/dp/CN17031) | 1 | J1 | |
| 1x2 pin straight female 0.1" header | [Farnell 1668331](https://uk.farnell.com/samtec/ssw-102-01-g-s/receptacle-2-54mm-single-2way/dp/1668331) | 1 | J2 | min order 10|
| 1x6 pin straight male 0.1" header | [Farnell 1593415](https://uk.farnell.com/multicomp/2211s-06g/header-tht-vertical-2-54mm-6way/dp/1593415) | 1 | J3 |  min order 50 |
| 1x3 pin right angled male 0.1" header  | [Farnell 2356177](https://uk.farnell.com/wurth-elektronik/61300311021/header-2-54mm-pin-tht-r-a-3way/dp/2356177) | 1 | J4 | min order 10 |
| 2x20 pin straight female 0.1" header | [Farnell 2827916](https://uk.farnell.com/wurth-elektronik/61304021821/connector-rcpt-40pos-2row-2-54mm/dp/2827916) | 1 | J5 | |
|  |  |  |  |  |

Note: J6-10 (on the schematic) do not need to be fitted. They are marked as NF on the PCB.

## Cable Assembly

|  Part Description | Supplier | Quantity | Part Ref | Notes |
|-------------------|----------|----------|----------|-------|
| 10 way cable mounting IDC socket with strain relief | [Farnell 2215247](https://uk.farnell.com/amphenol/t812110a101ceu/socket-idc-s-relief-2-54mm-10way/dp/2215247)| 2 | | |
| 10 way IDC cable |  [Farnell 2628362](https://uk.farnell.com/pro-power/r2651dtsy10sc85/ribbon-cable-10-core-28awg-per/dp/2628362)| 1m | | 20cm max length recommended | 

## Miscellaneous

|  Part Description | Supplier | Quantity | Part Ref | Notes |
|-------------------|----------|----------|----------|-------|
| 6mm tactile switch | [EG1833-ND](https://www.digikey.co.uk/en/products/result?keywords=EG1833-ND)<br>TL1105BF160Q<br>SWITCH TACTILE SPST-NO 0.05A 12V | 3 | SW1-3 | 9.5mm button length* |
| 6mm tactile switch (right angle) | [141-TL1105XF160QBLKSTEM-ND](https://www.digikey.co.uk/en/products/result?keywords=141-TL1105XF160QBLKSTEM-ND)<br>TL1105XF160QBLKSTEM<br>SWITCH TACTILE SPST-NO 0.05A 12V | 1 | SW4  | 5.85mm button length*|
| Evatron EVA73G Enclosure | [Rapid Electronics](https://www.rapidonline.com/evatron-eva73g-multipurpose-abs-enclosure-grey-110-x-85-x-35mm-30-1504) | 1 |  |  |
| No. 2 x 6.5mm self tapping screws | [eBay](https://www.ebay.co.uk/itm/No-2-No-4-No-6-No-7-A2-STAINLESS-STEEL-POZI-PAN-HEAD-SELF-TAPPING-SCREWS-TAPPERS/232253962378) | 5 |  |  |

Notes:
(1) Button length is measured from switch base, see data sheet.

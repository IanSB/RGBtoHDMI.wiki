# RGB to HDMI

## Introduction

The RGBtoHDMI interface converts the "digital" RGB video signal from the BBC Micro or Electron to HDMI compatible with most modern TV/Monitors. The interface comprises a Raspberry Pi Zero and a specially designed Hat containing a small CPLD. Custom firmware on the Raspberry Pi, in conjunction with the CPLD, is able to correctly sample each of the Beeb's video modes to give a pixel-perfect rendition.

[[images/IMG_1390.JPG]]

## Purchasing

RGBtoHDMI is currently at the prototype stage - just 10 have been hand-built and [https://stardot.org.uk/forums/viewtopic.php?p=208470#p208470](allocated to keen Stardot members)).

## Documentation

[[User Guide]]

## Support

For support, please use the [Stardot Thread](https://stardot.org.uk/forums/viewtopic.php?f=3&t=14430])

## Technical Challenge

The main challenge with this project was successfully sampling Mode 7 on the Beeb.

The difficulty here is that the pixel spacing is very uneven:

[[images/IMG_0913.JPG]]
 
This is because of the way the Beeb generates the 6MHz clock from 2, 4 and 8MHz clocks:



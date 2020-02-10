# RGB to HDMI

## Introduction

The RGBtoHDMI interface converts the "digital" RGB video signal from vintage computers like the BBC Micro or PC CGA/EGA to HDMI compatible with most modern TV/Monitors. The interface comprises a Raspberry Pi Zero and a specially designed Hat containing a small CPLD. Custom firmware on the Raspberry Pi, in conjunction with the CPLD, is able to correctly sample each of the Beeb's video modes to give a pixel-perfect rendition.

One unusual feature of the converter is integer scaling where one original pixel on the computer is scaled to an exact number of lcd pixels without using any interpolation filtering. This results in output from real hardware that looks as clean and sharp as an emulator:

Converter 'hat' fitted to Raspberry Pi zero:
[[images/IMG_1390.JPG]]

RGBtoHDMI integer scaling output:
[[images/integer.jpg]]

Typical scaler output with interpolation filtering:
[[images/interpolated.jpg]]

## Purchasing

RGBtoHDMI is currently at the prototype stage - just 10 have been hand-built and [allocated to keen Stardot members](https://stardot.org.uk/forums/viewtopic.php?p=208470#p208470).

## Software
* [Releases](/hoglet67/RGBtoHDMI/releases)
* [Release Statistics](http://www.somsubhra.com/github-release-stats/?username=hoglet67&repository=RGBtoHDMI)
* [Source Code](/hoglet67/RGBtoHDMI)

## Current Documentation
* [[Quick Start Guide]]
* [[Reference Guide]]
* [[Hardware Guide]]
* [[Tutorial on Adding a New Profile]]

## Earlier Documentation
* [[Preliminary User Guide (Dec 2018)]]
* [[Preliminary User Guide (July 2018)]]


## Support

For support, please use the [Stardot Thread](https://stardot.org.uk/forums/viewtopic.php?f=3&t=14430])

## Technical Challenge

The main challenge with this project was successfully sampling Mode 7 on the Beeb.

The difficulty here is that the pixel spacing is very uneven:

[[images/IMG_0913.JPG]]
 
This is because of the way the Beeb generated the 6MHz clock from 2, 4 and 8MHz clocks:

[[images/6M_clock_beeb.png]]

The clock edges (both are used by the SAA5050) deviate from where they should be with a pure 6MHz clock, but crucially the differences repeat every 6 edges.

The CPLD on the RGBtoHDMI interface allows the pixel sampling points to varied in units of 10.4ns (1/96MHz) over a range of +/- half a pixel. In mode 7, six possible sampling points can be configured, to match the clock skew.

An automatic calibration process is used to set these sample points.

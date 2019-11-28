# Quick Start Guide

## Overview

The RGBtoHDMI interface is a high quality HDMI video convertor for retro computers. The interface comprises a Raspberry Pi Zero and a specially designed Hat containing a small CPLD. Custom firmware on the Raspberry Pi, in conjunction with the CPLD, is able to correctly sample a wide range of non-standard video formats to give a pixel-perfect rendition. It was originally designed for the BBC Micro, but has been extended to support a wide range of systems through the use of Profiles.

There are currently three different hardware implementations of RGBtoHDMI:
- The original 2018 "Beeb" RGBtoHDMI.
- The original 2018 "Atom" RGBtoHDMI.
- The new 2019 "Generic" RGBtoHDMI with optional analog front end.

All of these are supported by a common software release for the Pi.

For more details on the available hardware, see the [[Hardware Guide]].

## Getting Started

### Installing the software

Using a PC or MAC:
* Start with a blank Micro SD Card (it should be FAT32 formatted)
* Download the latest release zip file from [here](https://github.com/hoglet67/RGBtoHDMI/releases)
* Unzip this to the SD Card (so all the files are in the root directory of the SD Card)
* Safely remove the SD Card from the PC
* Insert the SD Card into the Raspberry Pi

### Powering On

* :warning: When using the original (2018) Beeb/Atom versions of RGBtoHDMI, the Pi is powered by the RGBtoHDMI adapter (which is powered by the Beeb/Atom). Do not power the Pi from a separate power supply.
* Switch on the Monitor first and select the HDMI input
* Switch on the Source Coumputer
* After about two seconds you should see the normal startup screen (probably slightly fuzzy):
[[images/quick_start/capture0.png]]

The first time RGBtoHDMI is used, it's necessary to configure a few settings to:
- choose an output Resoution that best matches the monitor you are using
- choose a Profile for the source system (the default is the BBC Micro profile)

Configuration of RGBtoHDMI is done through a series of on-screen menus operated by the three buttons:
* a Menu/Select button (SW1)
* a Up button (SW2)
* a Down button (SW3)

Depending on which way you hold your RGBtoHDMI, the default button assignments may feel awkward. The [[Reference Guide]] explains how to change these assignments.

Press SW1 to bring up the main Menu:

[[images/quick_start/capture1.png]]

## Configuring the Resolution setting

The "Resolution" setting controls the video format (resolution and refresh rate) the Pi outputs to your monitor.

Use SW2/SW3 to move the >< cursor down to the Resolution setting:
[[images/quick_start/capture2.png]]

Press SW1 again to change the initial value (Default@60Hz).

Use SW2/SW3 to cycle through the possible values:
* Default@60Hz
* 640x480@50Hz
* 640x480@60Hz
* 720x576@50Hz
* 800x600@50Hz
* 800x600@60Hz
* 1024x600@50Hz
* 1024x600@60Hz
* 1024x768@50Hz
* 1024x768@60Hz
* 1280x1024@50Hz
* 1280x1024@60Hz
* 1280x720@50Hz
* 1280x720@60Hz
* 1280x800@50Hz
* 1280x800@60Hz
* 1368x768@50Hz
* 1368x768@60Hz
* 1600x1200@50Hz
* 1600x1200@60Hz
* 1920x1080@50Hz
* 1920x1080@60Hz
* 1920x1200@50Hz
* 1920x1200@60Hz

Choose a resolution that matches your monitor's native resolution. For example, if you have a Full HD monitor, pick 1920x1080. The refresh rate (@50Hz or @60Hz) should ideally match your source machine, so for a BBC Micro pick 50Hz. Then press SW1 to confirm the selection:

[[images/quick_start/capture3.png]]

The message at the top will indicate a reboot is required, but first we need to confure the Scaling and Profile

### Configuring the Scaling setting

The "Scaling" setting controls how the GPU in the Pi will up-scale the source video to the required output resolution.

A number of options are available:
* Integer / Sharp
* Integer / Soft
* Integer / Very Soft
* Fill 4:3 / Soft
* Fill 4:3 / Very Soft
* Fill All / Soft
* Fill All / Very Soft

"Integer" scaling will try to map each input pixel onto a integer number of output pixels (normally 2x2). This gives a very sharp image and preserves the source aspect ratio. It may, however, result in horizontal black bars above and below the image (letter-boxing).

"Fill 4:3" tries


tries to reduce (or eliminate) this letter-boxing, by allowing scaling by a non-integer number of pixels. It also preserves the source aspect ratio. However, if the source is 4:3 and the monitor is 16:9, there will still be vertial black bars on either side of the image.

"Fill 16:9" allows arbitrary scaling without any attempt to preserve aspect ratio. The image will fill all of a 16:9 monitor

with no constraints at all, so the image 

will fill all of the screen.

If the source is 4:3 aspect ratio


allows scaling to a non-integer nuber of pixels.




, and will maintain the original aspect ratio 

, and will maintain the original aspect ratio.

If you prefer a very crisp/sharp picture, 
The Integer option


The Integer options

This is a matter of personal preference.

The Integer options




## Documentation

The following documentation is available (or will be soon):

[[Quick Start Guide]] (this document)
[[Hardware Guide]]
[[Reference Guide]]
[[Tutorial on Adding a New Profile]]




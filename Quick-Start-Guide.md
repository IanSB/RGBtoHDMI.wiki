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
* After about two seconds you should see the normal startup screen (probably slightly fuzzy)

[[images/quick_start/capture0.png]]

The first time RGBtoHDMI is used, it's necessary to configure a few settings to:
- choose an output Resoution that best matches the monitor you are using
- choose a Profile for the source system (the default is the BBC Micro profile)

Configuration of RGBtoHDMI is done through a series of on-screen menus operated by the three buttons:
- a Menu/Select button (SW1)
- a Up button (SW2)
- a Down button (SW3)

Depending on which way you hold your RGBtoHDMI, the default button assignments may feel awkward. The [[Reference Guide]] explains how to change these assignments.

## Configuring the Resolution

* Press SW1 to bring up the main Menu



## Configuring the software



This section will help you get started with installing and configuring the software:





## Documentation

The following documentation is available (or will be soon):

[[Quick Start Guide]] (this document)
[[Hardware Guide]]
[[Reference Guide]]
[[Tutorial on Adding a New Profile]]




# Overview

The RGBtoHDMI interface converts the RGB video from the BBC Micro or Electron to HDMI video compatible with most modern TV/Monitors. The interface comprises a Raspberry Pi Zero and a specially designed Hat containing a small CPLD. Custom firmware on the Raspberry Pi, in conjunction with the CPLD, is able to correctly sample each of the Beeb's video modes to give a pixel-perfect rendition.

# Parts Needed

* An RGBtoHDMI hat (first 10 were made by hoglet)
* A 6-pin DIN to 6-pin Molex KK cable (supplied with the hat)
* 2x 11mm M2.5 spacered and 4x short M2.5 machine screws (supplied with the hat)
* A 2-pin 0.1" header (for the reset pins on the Pi) 
* A Raspberry Pi Zero (or Zero W, see note below) with the GPIO headers fitted
* A Micro SDHC Card (any size)
* A mini-HDMI to HDMI cable (or DVI if that is what your Monitor needs)
* (Optional) A USB/3.3V Serial cable for debugging

Note: I've done a small amount of testing of the Pi Zero W and it does seem to work.

Note: The Pi 1, 2 and 3 models will not work.

# Adding the reset header

If you want the reset button on the right of the hat to work, you will need to populate the 2-pin reset header on the Pi. One of these is supplied with the RGBtoHDMI hat.

# Download the software

* Start with a blank Micro SD Card (it should be FAT32 formatted)
* Download the latest release zip file from [here](https://github.com/hoglet67/RGBtoHDMI/releases)
* Unzip this to the SD Card (so all the files are in the root directory of the SD Card)

# Configure the software

## Monitor resolution

On the SD Card, edit **config.txt** and make sure the section that matches your monitor resolution is uncommented, and the remaining ones are commented.

The default if 1920x1080:
```
## 1920x1080 @ 50Hz
##
## Scale by 1:2 - 672x540 => 1344x1080
##   l/r overscan = (1920-1344)/2  = 288
##   t/b overscan = (1080-1080)/2  =   0
##
hdmi_group=1
hdmi_mode=31
overscan_left=288
overscan_right=288
overscan_top=0
overscan_bottom=0
```
If you need any additional resolutions, let me know and I'll add them. 

## Electron

Electron users need to also edit **cmdline.txt** on the SD Card. Specifically:
- If you are using an Electron, set elk=1
- If the Electron is Issue 2 or 4 (i.e. with low video levels), also set mux=1

```
# Important: All the properties must be on a single line, and no blank lines!
#
sampling06=3 sampling7=0,2,2,2,2,2,2,0 info=1 palette=0 scanlines=0 mux=1 elk=1 debug=0
```

# Connecting everything together

* Plug the RGBtoHDMI hat into the Pi, making sure the connectors are aligned
* Fit the two PCB spacers to the long edge of the Pi away from the connector with the 4x M2.5 machine screws. This is important as it stops the board flexing when the buttons are pressed.
* Plug the Micro SD Card into the Pi
* Connect 6-Pin DIN cable between the  Beeb's RGB socket and the RGBtoHDMI hat. The connector is polarised, and the red wire should be nearest the push switches.
* Connect the the Mini HDMI cable between the Pi and the Monitor

# Powering On

* Switch on the Monitor first and select the HDMI input
* Switch on the Beeb
* After about two seconds you should see the "BBC Computer" startup message (possibly slightly fuzzy)
* Press the right most of the three buttons (SW3) to run the Auto Calibration

# User Interface

RGBtoHDMI has a simple user interface that supports the following:
* Selection of various features (more below)
* Manual calibration
* Automatic calibration

The three buttons support navigation through a simple menu system as follows:

When there is no menu active the buttons have the following functions:
- left button: bring up the "Feature Selection" menu
- middle button: bring up the "Manual Calibration" menu
- right button: run the Automatic Calibration

The menu structure is as follows:

* Feature Selection (entered menu with left button)
   * Info
      * (Firmware Version)
      * (Calibration Summary)
      * (Calibration Detail)
   * Colour Palette
      * (Default)
      * (Inverse)
      * (Mono 1)
      * (Mono 2)
      * (Just Red)
      * (Just Green)
      * (Just Blue)
      * (Not Red)
      * (Not Green)
      * (Not Blue)
   * Scanlines
      * (Off)
      * (On)
   * Input Mux
      * (Off)
      * (On)
   * Debug
      * (Off)
      * (On)

* Manual Calibration (entered menu with middle button)
   * All Offsets
      * (value 0..7 in Mode 7, value 0..5 in Modes 0..6)
   * A Offset
   * B Offset
   * C Offset
   * D Offset
   * E Offset
   * F Offset
      * (values as above, but allows individual control)
   * Half
      * (0..1)

* Automatic Calibration (run with right button)

When one of the menus is active, the buttons change to:
- left button: exit from menu
- middle button: move to next menu item
- right button: change the value of the current menu item (i.e. cycle through the bracketed values above)

None of the settings are persistent (see below), so don't worry about messing something up.

In addition, there are two green status LEDs:
- the left LED indicates the OSD (on screen display) is active
- the right LED indicates Mode 7 has been detected, off in Modes 0..6

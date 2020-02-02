# Reference Guide

:warning: Under Construction

## Overview

Quite short, purpose of this guide, other documentation.

## Core Concepts

Either here, or in the Adding a new Profile Tutorial, we need some diagrams that cover:
- Capture areas (H/V Offset and Min/Max Width/Height)
- Overscan (Min/Half-Way/Max/Auto)
- Scaling (Integer/Fill 4:3/Fill All)

## Info Menu

[[images/reference/info.png]]

### Source Summary

[[images/reference/info_source_summary.png]]

### System Summary

[[images/reference/info_firmware_version.png]]

### Calibration Summary

[[images/reference/info_cal_summary.png]]

### Calibration Detail

[[images/reference/info_cal_details.png]]

### Calibration Raw

[[images/reference/info_cal_raw.png]]

### Credits

[[images/reference/info_credits.png]]

### Update CPLD Menu

[[images/reference/info_update_cpld.png]]

## Preferences Menu

[[images/reference/preferences.png]]

### Palette

### Output Colour

_Values: Normal / Monochrome / Green / Amber_

### Output Invert

_Values: Normal / RGB/YUV / G/Y_

### Border Colour

_Values: 0-255_

### Palette Control

_Values: Off / In Band Commands / NTSC Artifacting_

### Scanlines

_Values: Off / On_

### Scanline Level

_Values: 0-15_

### Teletext Deinterlace

_Values:_
* None
* Simple Bob
* Simple Motion 1
* Simple Motion 2
* Simple Motion 3
* Simple Motion 4
* Advanced Motion

### Teletext Scaling

_Values: Even / Uneven (3:2>>4:3)_

### Progressive Scaling

_Values: Even / Uneven (3:2>>4:3)_

### Overscan

_Values: Auto / Max / Halfway / Min_

### ScreenCap Scaling

_Values: Off / On_
## Settings Menu

[[images/reference/settings.png]]

### Font Size

_Values: Always 8x8 / Auto 12x20 4bpp / Auto 12x20 8bpp_ 
 
### V Sync Indicator

_Values: Off / On_ 

### V Lock Mode

_Values: Genlocked (Exact) / 1000ppm Fast / 2000ppm Fast / Unlocked / 2000ppm Slow / 1000ppm Slow_

### Genlock Line

_Values: 35-140_ 

### Genlock Speed

_Values: Slow (333PPM) / Medium (1000PPM) / Fast (2000PPM)_

### Genlock Adjust

_Values: -5% to +5% / Full Range / Upto 260MHz_

### Num Buffers

_Values: 0-3_

### Return Position

_Values: Start / End_

TODO: We should drop this from the OSD, as it gets save per-profile wich is very confusing
### Debug

## Geometry Menu

[[images/reference/geometry.png]]

### H Offset

_Values: 0-512_

### V Offset

_Values: 0-512_

### Min H Width

_Values: 100-1920_

### Min V Height

_Values: 100-1200_

### Max H Width

_Values: 150-1920_

### Max V Height

_Values: 150-1200_

### FB Size

_Values: Normal / Double Height / Double Width / Double Width+Height_

### FB Bits/Pixel

_Values: 4 / 8_

### Clock Frequency

_Values: 1000000 - 400000000_

i.e. 1MHz to 400MHz

### Line Length

_Values: 100-5000_

### Clock Tolerance

_Values: 0-100000_

### Lines per Frame

_Values: 250-1200_

### Sync Type

_Values: -H-V / +H-V / -H+V / +H+V / Composite / Inverted / Composite -V / Inverted -V_

### Vsync Type

_Values: Auto / Interlaced / Interlaced 160uS Vsync / Non Interlaced_ 

### Video Type

_Values: Progressive / Interlaced Teletext_ 

### Pixel Sampling 
(OLD CPLDs ONLY)
_Values: Normal / Odd / Even / Half Odd / Half Even_

## Sampling Menu (Atom)

TODO: Add Screen Capture

The contents of the sampling menu differ depending on which implementation of the RGBtoHDMI you have. This section describes the Atom version.

### Offset

_Values: 0-15_

### C Filter

_Values: Off / On_

### L Filter

_Values: Off / On_

## Sampling Menu (Beeb and Generic/Digital)

[[images/reference/sampling_beeb.png]]

[[images/reference/sampling_analog_rgb.png]]

The contents of the sampling menu differ depending on which implementation of the RGBtoHDMI you have. This section describes the Beeb and Generic versions.

Some options are only relevant to the Analog front end.

### Source Type

_Values: Digital RGB (TTL) / Analog RGB/CVBS_

Only relevant to the Analog Front End.

### All Offsets

_Values: 0 - <divider - 1>_

### A Offset
### B Offset
### C Offset
### D Offset
### E Offset
### F Offset

_Values: 0 - <divider - 1>_

### Half

_Values: Off / On_

### Divider

_Values: 6 / 8_

### Delay

_Values: 0-15_

### Sample Mode

_Values: Normal (3bpp) / Double (6bpp) / Half-Odd (3bpp) / Half-Even (3bpp)_

### Input Mux

_Values: Off / On_

### Termination

_Values: Off / On_

Only relevant to the Analog Front End.

### Sync Level

_Values: 0-255_

Only relevant to the Analog Front End.

### 50% Level

_Values: 0-255_

Only relevant to the Analog Front End.

### 100% Level

_Values: 0-255_

Only relevant to the Analog Front End.
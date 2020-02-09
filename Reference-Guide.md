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

Changes the output to simulate a monochrome, green or amber monitor.

### Output Invert

_Values: Normal / RGB/YUV / G/Y_

Inverts either all three RGB/YUV video signals or just the Green/Y signal.

### Border Colour

_Values: 0-255_

Changes the border colour (the area of the screen not being written to by the capture code).  
Values of 128-255 fill the whole screen and this is used for the colour test profile.

### Palette Control

_Values: Off / In Band Commands / NTSC Artifacting_

In Band Commands allows the computer to reprogram the palette by sending special pixel combinations.  
NTSC Artifacting simulates the false colour effects used on NTSC systems to generate colour from a monochrome source.  
The above options are still under development.

### Scanlines

_Values: Off / On_

Turns scanlines on and off.  
NOTE Scanlines will not be visible when the menu is on screen.

### Scanline Level

Sets the intensity of the scanlines.  
0 = blank, 15 = very slightly dimmed compared to the non-scanlines.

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

Determines the algorithm used to deinterlace teletext displays such as the BBC micro's mode 7.  
Simple Bob used the "bob" algorithm which introduces vertical shimmer.  
Simple Motion uses 25Hz motion detection and the level determines the tradeoff between weaving and fizzing artifacts
(1 = most "weave", least "fizz", 4 = least weave, most "fizz").    
Advanced Motion should be used for best results and has no weave at all with minimal "fizz". The other options are only required for earlier CPLD versions prior to v3.0.

### Teletext Scaling

_Values: Even / Uneven (3:2>>4:3)_

Converts a 3:2 teletext image to 4:3.  
When using integer scaling, the BBC's mode 0 will normally fit on the screen with a 4:3 image but due to the different (12Mhz) pixel clock of teletext it will fit onto the screen with a 3:2 aspect ratio.  
Enabling the "Uneven (3:2>>4:3)" will squash the horizontal resolution of teletext so that it has a 4:3 aspect ratio to match the other modes.  
When using "Integer/sharp" scaling this can result in some unevenness in teletext characters.

### Progressive Scaling

_Values: Even / Uneven (3:2>>4:3)_

Converts a 3:2 progressive image to 4:3
Same as Teletext Scaling but for non-teletext modes.  
This option will only have an effect on 3:2 screens and is generally only useful for the Camputers lynx and Oric which have 6 Mhz pixel clocks.

### Overscan

_Values: Auto / Max / Halfway / Min_

Controls the size of the capture area.

Min will use the minimum area from the geometry menu.  
Max will use the maximum area from the geometry menu.  
Halfway uses values halfway between the above two.  
Auto selects the best capture area. 
With "Integer" scaling, Auto picks a value between the Min and Max settings that is an integer multiple of the screen resolution.  
With "Fill" scaling, Auto always uses the Max area. 

### ScreenCap Scaling

_Values: Off / On_

The Pi can capture a frame of the displayed video and write it to the SD card as a PNG file.  
Normally it writes a smaller image than the screen area (usually half size) but if you turn ScreenCap scaling on it will always capture at the screen resolution. 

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
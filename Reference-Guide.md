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
 
There are two fonts used by the software, a small 8x8 and a larger 12x20.  
Always 8x8 will always use the 8x8 font.    
Auto 12x20 4bpp will use the 12x20 font in 4bits per pixel modes but switch to the 8x8 font if the text won't fit on the screen. In 8 bits per pixel mode the 8x8 font is always used.  
Auto 12x20 8bpp will use the 12x20 font in both 4 and 8 bits per pixel modes but switch to the 8x8 font if the text won't fit on the screen.

### V Sync Indicator

_Values: Off / On_ 

Turns on a red bar which shows the phase relationship between the input video signal and the Pi's video output. If the bar is not moving it means the two are locked together.

### V Lock Mode

_Values: Genlocked (Exact) / 1000ppm Fast / 2000ppm Fast / Unlocked / 2000ppm Slow / 1000ppm Slow_

Genlocked (Exact) means the Pi's video output is locked to the source video. This is the normal mode of operation and is used to keep the video in sync and prevent tearing or glitching of the video signal.  
Unlocked means the Pi runs independantly of the video source. This will result in tearing unless the number of buffers is increased to 3 or more which will significanly increase lag.  
The Fast/Slow settings run the Pi faster or slower by that number of parts per million and these are normally used for testing only.  

The led next to SW1 on the board indicates the genlock state:  
Off = Unlocked  
Flashing = Locking in progress  
On = Locked  

Periodically the Pi will need to re-lock to the source and this is indicated by brief flashing of the led.

If the led continues flashing it means the Pi can't lock to the source which is usually due to the input frame rate not being the same as the Pi's output frame rate. 

### Genlock Line

_Values: 35-140_ 

This sets the position of the red bar and this should generally be towards the top of the screen to minimise lag.

### Genlock Speed

_Values: Slow (333PPM) / Medium (1000PPM) / Fast (2000PPM)_

Controls the rate at which the Pi locks to the video source.  
If your monitor blanks briefly during genlocking (when the led is flashing) then try reducing the genlock speed.

### Genlock Adjust

_Values: -5% to +5% / Full Range_

Controls the maximum adjustment of the Pi's video output when genlocking.

-5% to +5% limits the adjustment range to those values.  
e.g. if the Pi is set to 50hz output it will only adjust between 47.5Hz and 52.5Hz so if the source is 60Hz it will never lock and you will get a warning on the menu status line.
(In such a case the Pi's video output should be switched to 60Hz) 

Full Range allows the Pi to lock to any frequency so it would change the 50Hz to 60Hz. This option is not normally recommended as it can result in very non-standard video outputs that the monitor will be unable to display.

### Num Buffers

_Values: 0-3_

Controls the number of frame buffers used to buffer the video signal. Each one adds 1 frame of lag to the output.  
The default is 0 and it is only useful to use other options to prevent tearing if genlock is disabled.

### Return Position

_Values: Start / End_

Sets the position of the Return menu option to the start or end of each menu.

TODO: We should drop this from the OSD, as it gets save per-profile wich is very confusing

### Debug

Switches on vertical lines in the video capture area, used to check alignment.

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
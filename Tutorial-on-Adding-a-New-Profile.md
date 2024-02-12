[[Home]]

:warning: Under Construction

## Using the Create Custom Profile Menu ##

Unlike many general purpose converters, RGBtoHDMI needs to know some details about the video source in order to produce the very high quality results with integer scaling so you first need to do some research about the computer you intend to use with it.

You will need to know at least some of the following:
1. The resolution of the computer video output. (If it has multiple resolutions you need the highest one.  
If the computer has a graphics resolution such as 320x200 or 640x480 then use that.
If the computer is text only then you need to know the text resolution such as 80x25 plus the font resolution such as 7x8 so the pixel resolution will be 80x7 = 560 and 25x8 = 200.
2. The pixel clock frequency. This will usually be the frequency of one of the crystals on the motherboard or a half or quarter of that value.
3. The number of clock cycles per line.  
This is more difficult to determine but may be documented somewhere. If you already know the pixel clock frequency then you don't need to know this.  

First select one of the Base Profiles or an existing profile for another computer that is similar to your computer.  
e.g. if your computer has a non-standard CGA implementation then use the CGA profile as your base.  
Then fill the screen of the computer with alternate vertical lines of black and white pixels or the letter 'M' or 'W' or similar fine detail.

Then select the "Create Custom Profile" Menu.  
[[images/reference/custom.png]]

You may be prompted to anayse the sync pulses and you should press menu to confirm that.  
Note that you won't be able to enter the menu unless valid sync pulses are detected.  
If you are setting up an analog source you must first set the DAC levels for the sync pulses to ensure they are detected.  
  
Upon entering the menu for the first time, select "Analyse Timing" which should make an initial attempt at setting some parameters and then enter the Pixel Width and Pixel Height of your Computer.  

If you know either the pixel clock frequency or the number of Clock Cycles per line (Line Length) enter those values. When you alter one of these settings the other one will automatically be adjusted based on the sync timing.  

Once the settings are correct, select the Auto calibrate Sampling option to set the optimal sampling phase. If you have a completely noise free display then it is likely that all settings are correct. If you have one or two columns of noise across the screen then the Line Length setting will need to be adjusted plus or minus by a very small amount.

If you don't know the clock frequency or line length then adjust the line length until all columns of noise have disappeared or noise appears across the width of the screen. (Confirm that such noise cleans up when selecting Auto Calibration).  

This shows typical results using a screen full of the letter M:  
Values set incorrectly:  
[[images/reference/M-1057.png]]
Values set off by one showing one column of noise:  
[[images/reference/M-1025.png]]
Values set correctly:  
[[images/reference/M-1024.png]]

This shows typical results using a screen full of alternating vertical lines:  
Values set incorrectly:  
[[images/reference/L-1057.png]]
Values set off by one showing one column of noise:  
[[images/reference/L-1025.png]]
Values set correctly:  
[[images/reference/L-1024.png]]

Finally use the H and V Offset to centre the image and run a final Auto Calibration.

After this you should have a usable starting point for a profile but it may require some fine tuning in the geometry and sampling menus
You can save up to 10 custom profiles by selecting the custom profile number 0-9 and using the "Save Custom Profile" option








  
  
  

## Work in progress - old info that requires reworking below



1. The resolution should be entered in the "Min H Width" and "Min V Height" settings
2. The approximate pixel aspect ratio should be entered in H and V pixel aspect as this is used with integer scaling (it has no effect in the 'Fill' scaling modes). If you don't know the aspect or are unsure put 0 for both values which will ignore the setting and fill the screen as much as possible with the source.
Note this value is an approximation, not necessarily the exact pixel aspect. If the pixels look roughly square, use 1:1, if they look roughly twice as high as wide use 1:2 etc.  
e.g. The real aspect ratio of BBC micro pixels is approx 59:128 but this value could not be used for sensible integer scaling so 1:2 is a close approximation.  
Note that many aspect ratio settings will be impossible to display e.g. 8:1 and such invalid combinations will be ignored and it will default to filling the screen.  
When you adjust the aspect ratio values some helper info is displayed at the top of the screen which shows the actual aspect ratio in use at the moment. If that differs from the manual setting it means that the setting is invalid or set to 0.  
Also the values are relative, not absolute so 1:1, 2:2, 3:3, 4:4 etc are all treated as 1:1. If you have set the H & V values to 0 and the display looks correct you can adjust the settings to match the helper values.  
3. Put the type of sync in "Sync Type". When you adjust this value some helper info it displayed at the top of the screen which shows the detected sync type and you can use that to determine the correct setting. (See below for limitations on the detected sync type)
4. Enter the pixel clock frequency in "Clock frequency". (Note adjusting the clock will automatically put the setup mode to "Set Clock/Line" - The clock is adjusted in 1000Hz increments but to make finer adjustments, change the setup mode to "Fine Set Clock" which allows 1Hz increments). Holding down the + or - buttons will accelerate the amount of change. 
5. Enter the number of clock cycles per line in "Line Length". (Note adjusting the line length will automatically put the setup mode to "Set Clock/Line")  

If you don't know 4 or 5 it is possible to determine them visually which will be detailed later on.

Lines per frame should be set to the maximum number of lines in a frame (or field if interlaced) including blanking
e.g. 312 for PAL and 262 for NTSC. Adjusting this value displays helper info at the top of the screen including the number of lines detected by the converter and you should set it to this detected value.

Max V Height should be set to the maximum number of lines for the video standard.
e.g. 288 for PAL, 240 for NTSC  
Max H Width should be set to the Max V Height multiplied by the screen aspect ratio and then divided by the pixel aspect ratio

e.g. for a BBC micro the screen aspect ratio is 4:3 (4/3) and the pixel aspect ratio is 1:2 (1/2)
so that would be (288 * 4/3) / (1/2) = 768

Note the Max H & V values can be adjusted to suit as they control the maximum amount of border captured around the computer's pixel display area but the above gives a suitable starting point.

Similarly, the Min H & V values can be adjusted. e.g if the computer has a coloured border you can increase the Min H & V values by a few pixels to ensure that at least some border is always captured as part of the image.

Once these initial values have been setup, go to the "Setup Mode" at the top of the Geometry Menu and select "Set Min/Offset". The border will change colour to indicate the minimum area and you should adjust the H offset and V offset until the video source in centred in the border area.  
Note: The horizontal adjustment is only to the nearest 4 pixels so you may not get a perfectly aligned result but you can make the final fine adjustment later in the Sampling menu.
  
If you want to visually adjust the Min H and V settings, first change the Setup Mode line at the top to "Set Min/Offset" which will show a coloured border around the min area.  
If you want to visually adjust the Max H and V settings, first change the Setup Mode line at the top to "Set Maximum" which will show a coloured border around the max area.


The FB size setting should be adjusted according to the following:

If the horizontal resolution is less than 400 then use Double Width  
If the vertical resolution is less than 288 the use Double Height  

This setting causes captured pixels to be written twice horizontally, vertically or both into a double sized buffer.
This setting reduces the softness of non-integer scaled frame buffers as there is less difference between the frame buffer size and the screen size so less interpolation is needed.  
Also if you want to use scanlines then double height must be enabled.

Other geometry settings:  
FB Bits/Pixel should be left on 8  
Clock Tolerance should be left on 5000  
V Sync Type should generally be left on "Auto"  
Video Type should be left on "Progressive"  

If all the values mentioned above are correct, that should be all that is required in the geometry menu.

If you don't know the "Clock Frequency" or "Line Length" settings you can adjust them visually as follows:  
First fill multiple lines across the whole computer screen with text or fine detailed graphics.  

If you already know the line length and have set it, adjust the clock frequency and the correct clock value will be displayed in a helper line at the top of the screen in Hz so you can set it from that.

If you already know the clock frequency and have set it, adjust the line length which will result in the helper info displaying the "PPM" error and the line length should be altered until this value is as close to 0 as possible (It will be a +ve or -ve number)

Note the actual final value might be one or two either side of the closest to 0 value and that can be determined by looking at the source video. If the value is correct, all pixels across the screen will either be noisy or clean. If there are bands of noisy and clean pixels across the screen then the value is incorrect and should be adjusted a few either way.

Finally if you don't know either value, adjust the line length as above using the 'all noisy' or 'all clean' pixels to determine the correct value. As you get closer to the correct value, the bands will get wider so if they are getting narrower you are adjusting in the wrong direction. After that, the helper info will show the clock frequency.

The 'helper' info shown at the top of the menu when adjusting some values shows the follwing:  

The current actual pixel aspect ratio  
The calculated clock frequency based on the line length setting and the input sync pulses  
The PPM (Parts Per Million) error beween the menu clock setting and the calculated value above  
The number of lines in each frame or field if interlaced  
The detected sync type  
The detected frame rate  

Note the detected sync type is limited as follows:  
If you have selected one of the two composite sync types (composite or inverted composite) it will display what it thinks is the correct one of those two.  
If you have selected one of the four separate sync types (+H+V +H-V -H+V -H-V) it will display what it thinks is the correct one of those four.  

It will not try to identify if the sync is composite when you have selected separate or separate when you have selected composite.  


### Setting up the Sampling Menu
The sampling menu will vary depending on which CPLD is running and whether you have the analog interface installed.

The analog and TTL RGB sampling menu have the following:  

Setup Mode: - should be changed when manually setting the delay (see below)  

All Offsets - This can be manually adjusted to set the sampling point which eliminates noise in the image.  
Half - Also part of the noise elimination setup  
Offsets A-F - Extra offsets for teletext mode only (will not be present in other modes)  
All of the above are normally set automatically when using the "Auto Calibrate Video Sampling" option on the main menu.  
The Divider setting determines the division ratio between the internal clock and the pixel clock and should normally be set to 8 for teletext and 6 for all other modes.  

The Delay setting can be used to fine tune the horizontal pixel position to get the screen centred exactly. This is automatically set when using "Auto Calibrate Video Sampling" with the BBC micro but will have to be set manually for all other micros. Note this setting is important for the In Band Signalling option. When manually adjusting this setting, you can change the "Setup Mode" to "Set Delay" which reduces the screen capture area to the minimum to make adjustment easier.  

The Sample mode can be set to 3 or 6 bits per pixel and should be set appropriately for the computer. There are two further 3 bit odd/even modes which are used for double rate sampling BBC micro teletext only and should not be used for other computers.  

Input Mux function varies depending on the CPLD in use:  
3 Bit RGB - When "On" routes the RGB signals via a TTL buffer for improved RGB detection thresholds  
6 Bit RGB - When "On" uses the Vsync input as the sync source instead of the main sync input so will lose sync if there is no signal present on that input  

The above is the entire menu when in RGB TTL mode

When The Analog Interface is added, the following additional options are available:

Input Coupling. This has four options that select whether the G input is DC coupled or AC coupled with clamping and whether all 3 RGB inputs are high impedance or 75 Ohm terminated.
Generally speaking, the AC coupling is only useful in YUV mode so you should always use DC coupling for RGB. The termination setting depends on the connection. If you are using a normal 1V Scart type signal you should enable termination. If you are using a 5V TTL type source or are picking up signals internally from the computer then you should use high impedance.  

The remaining settings are the DACs A-G which set the reference voltages for detecting the appropriate RGB and sync levels.
These levels vary from 0-255 and a value of 0 = 0V and a value of 255 = 3.3V so if you have a rough idea of the signal levels being fed into the converter you can setup their initial values.

The first one to setup would be DAC-F: Sync which should be adjusted until you have a locked picture.
Then setup G Hi and RB Hi with the highest level then G Lo and RB lo with the lower level.
G/V Sync should normally be left on 255 and G Clamp should normally be left on 0

In YUV mode, the sampling menu is as follows:  
Setup mode - same as above to help setting the delay  
Offset - same as above to set the sampling point - normally set automatically when using the "Auto Calibrate Video Sampling" option  
Filter Y - Enables simple noise reduction on the Y input  
Filter UV - Enables simple noise reduction on the U & V inputs  
Subsample UV - should be enabled when capturing 6847 based video sources only.  
PAL Switch - Inverts the V signal on alternate lines and currently only needed for the Spectrum 48K YUV source.  
Sync Edge - Determines whether timing is taken from the leading or trailing edge of the sync pulse. The default is trailing edge and you should only try leading edge if you get pixel noise which can't be eliminated.  
Clamp Type - Sets the type of clamp to sync tip or back porch. Back porch is the best option but sometimes can't be used if there is the back porch isn't at black level, in which case sync tip should be used. Examples of computers where back porch can't be used are ZX80/81, UK101 and Ohio superboard. If using back porch, usually select the Back Porch Auto option.  
Delay - sets the fine pixel position same as RGB above  
Input Mux - When "On" enables the Vsync input as an additional analog level for the Y Input.  
Input Coupling - Same as RGB above except that AC mode with clamp is more likely to be used.  
DACs A-G set the thresholds for Sync, Y and UV as above. Also sets the clamp level.  

AC mode (with clamp) generally only needs to be used if the Y source is already AC coupled or if it has a lot of mains hum. It may be useful to setup in DC mode first and then select AC mode, adjusting the Y Clamp level until you get the same picture as DC mode.
 
Once you have created a working profile, use the save configuration option to save it.
If you want it to appear as a correctly named profile in the default profiles, remove the SD card from the Pi, put it in a computer and browse to the /Saved_Profiles folder and then into the appropriate sub-folder which will vary depending on the hardware/interface configuration.
Rename your saved profile to an appropriate name and then move it to the identical sub-folder in the /Profiles folder instead.
After rebooting the Pi, your named profile should appear in the profiles list.

If you have multiple profiles for a particular computer you can use a sub-folder instead of individual files in the main folder and put the multiple profiles in that sub-folder. The software should automatically select the correct profile corresponding to the source timing. (see examples in the profiles folder on the SD card). This is used to switch between PC profiles and also to select 50Hz/60Hz profiles.
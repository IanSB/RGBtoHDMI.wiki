[[Home]]

:warning: Under Construction

## Overview



The RGBtoHDMI interface is a high quality HDMI video convertor for retro computers. The interface comprises a Raspberry Pi Zero and a specially designed "Hat" containing a small CPLD. Custom firmware on the Raspberry Pi, in conjunction with the CPLD, is able to precisely sample a wide range of non-standard video formats to give a pixel-perfect rendition. It was originally designed for the BBC Micro, but has now been extended to support a wide range of systems through the use of Profiles.

There are currently three different hardware implementations of RGBtoHDMI:
- The original 2018 3 bits per pixel "Beeb" RGBtoHDMI (hoglet):
[[images/IMG_1390.JPG]]
- The original 2018 4 bits per pixel "Atom" RGBtoHDMI (hoglet):  
[[images/IMG_1644.JPG]]
- The new 2019 6 bits per pixel "Generic" RGBtoHDMI with optional analog front end (IanB):
[[images/6bit.jpg]]

All of these are supported by a common software release for the Pi.

For more details on the available hardware, see the [[Hardware Guide]].

## Getting Started

This section covers the software installation and initial setup of RGBtoHDMI.

### Installing the software

Using a PC or MAC:
* Start with a blank Micro SD Card (it should be FAT32 formatted)
* Download the latest release zip file from [here](https://github.com/hoglet67/RGBtoHDMI/releases)
* Unzip this to the SD Card (so all the files are in the root directory of the SD Card)
* Safely remove the SD Card from the PC
* Insert the SD Card into the Raspberry Pi

### Button controls

There are 3 buttons on the interface, SW1, SW2 and SW3.
Each button performs two functions, one when pressing briefly and one when holding down for a longer period:

SW1:  
Short press = Call up menu  
Long press = toggle scanlines (if available) on/off  

SW2:  
Short press = Screen capture (File is written to SD card)  
Long press = Toggle NTSC artifact colours on/off  

SW3:
Short press = Enable (if disabled) or refresh genlock  
Long press = Calibrate sampling position  

When the menu is on screen:

SW1: Select menu option or enter editing mode for the selected parameter
SW2: Cursor Down or increase selected parameter
SW3: Cursor Up of decrease selected parameter

Pressing SW2 and SW3 together will take a screencap with the menu on screem

### Powering On

:warning: When using RGBtoHDMI with a BBC or Atom, the Pi is powered by the RGBtoHDMI adapter (which is powered by the Beeb/Atom). Do not power the Pi from a separate power supply.

Switch on the Monitor first and select the HDMI input

Switch on the Source Computer

If this is the first time powering up a newly built board you will be presented with the CPLD recovery menu and you should select the correct CPLD for your board, clicking a second time to confirm programming:

[[images/reference/recovery.png]]
  
For more details see [[CPLD Programming]]

Once the CPLD has been programmed, after about two seconds you should see the normal startup screen of your computer:

[[images/quick_start/capture0.png]]

Don't worry at this stage if the image is a bit fuzzy or jittery, we'll address that shortly.

The first time RGBtoHDMI is used, it's necessary to configure a few settings:
- the output Resolution that best matches the monitor you are using
- the Scaling option (this impacts image quality)
- the Profile for the source system (the default is the BBC Micro profile)

This is done through a series of on-screen menus operated by the three buttons on the "Hat":
* a Menu/Select button (SW1)
* an Up button (SW2)
* a Down button (SW3)

Note, depending on which way you hold your RGBtoHDMI, the default button assignments may feel awkward. The [[Reference Guide]] explains how to change these assignments.

Start by pressing SW1 to bring up the Main Menu:

[[images/quick_start/capture1.png]]

All of the settings you need to change are located on the Main Menu.

### Configuring the Resolution setting

The "Resolution" setting controls the video format (resolution and refresh rate) the Pi outputs to your monitor.

Use SW2/SW3 to move the >< cursor down to the Resolution setting:
[[images/quick_start/capture2.png]]

Press SW1 again to change the value (Default@60Hz).

Use SW2/SW3 to cycle through the possible values:
* Default@60Hz
* 640x480@50Hz
* 640x480@60Hz
* 720x576@50Hz
* 800x480@50Hz
* 800x480@60Hz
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

Choose a resolution that matches your monitor's native physical resolution. For example, if you have a Full-HD monitor, pick 1920x1080. The refresh rate (@50Hz or @60Hz) should ideally match your source machine, so for a BBC Micro pick 50Hz. Then press SW1 to confirm the selection:

[[images/quick_start/capture3.png]]

A message at the top will indicate a reboot is required, but first we need to configure the Scaling setting and choose the Profile to use.

NOTE: It is important to select the physical resolution of the lcd pixels on your monitor, not the claimed maximum resolution the monitor supports.
e.g. on ebay you can find many small monitors that claim to display 1920x1080 but if you look at the specifications in detail, they will have a much lower physical resolution like 1024x600 or even 800x480 and it is this lower physical resolution you must select for the best quality results.

### Configuring the Scaling setting

The "Scaling" setting controls how the source image is up-scaled to the required output resolution.

A number of options are available:
* Integer / Sharp
* Integer / Soft
* Integer / Very Soft
* Fill 4:3 / Soft
* Fill 4:3 / Very Soft
* Fill All / Soft
* Fill All / Very Soft

"Integer" scaling will map each input pixel to an integer number of output pixels (e.g. 2x4) and this gives a very sharp image. It may, however, result in black borders around the source image. If there is no suitable integer relationship between the source resolution and the monitor resolution you may end up with a small or distorted image with very large black borders. 

The best results for Integer scaling with BBC, Amstrad CPC or PC computers are obtained with monitors of 1920x1080, 1920x1200 or 1600x1200 resolution. If you are using a monitor with a lower resolution the "Fill 4:3" options are recommended (see below).

Integer scaling may be suitable at lower monitor resolutions if you are using a source with a lower resolution like the ZX80/81, Spectrum, Atom or Dragon.

"Fill 4:3" scaling reduces or eliminates any black borders by allowing scaling by a non-integer number of pixels using interpolation, while still preserving the source aspect ratio. However, if the source is 4:3 and the monitor is 16:9, there will still be vertical black bars on either side of the source image.

"Fill All" allows arbitrary scaling without any attempt to preserve aspect ratio. The source image will fill all of the display, but will likely appear too stretched if the monitor is not 4:3.

The above "Fill" scaling is the equivalent of the scaling that other converters and monitors themselves use when supplied with an image that is smaller than the monitor resolution.

The actual re-scaling is performed by the GPU on the Pi, which supports several different algorithms. The "Sharp" / "Soft" / "Very Soft" refer to which algorithm is used by the GPU. Note: changes to this setting will not be visible until after the system has rebooted.

The default scaling setting is "Integer/Sharp":
[[images/quick_start/capture4.png]]

This can, however, make the BBC's MODE 7 look slightly jagged, so if you prefer a more authentic look, then change the scaling setting to Integer/Soft:
[[images/quick_start/capture5.png]]

Note: the above description is somewhat simplified. In particular, there is interplay with the Overscan setting (Min/Half Way/Max/Auto) in the Preferences Menu, and the Min/Max Height/Width settings in Geometry Menu. For a more complete description, refer to the [[Reference Guide]] and the [[Tutorial on Adding a New Profile]].

### Selecting a Profile

Each "Profile" optimises the system for a particular source (e.g. a BBC Micro or a ZX81). When you select a Profile, many of the settings on the other menus (especially Geometry and Sampling) will change to reflect the video format of that source. This allows the user to quickly configure the system, without needing to understand the technical details of each system.

Currently we have profiles covering the following systems:
* Amstrad CPC
* Atom
* BBC Micro
* Camputers Lynx
* Colour Genie
* Dragon 32
* Electron
* IBM PC - MGA
* IBM PC - CGA
* IBM PC - EGA (Also EGA+ VGA style resolutions)
* Ohio Superboard
* Oric/Atmos
* QL
* Spectrum
* Tandy Color Computer
* UK101
* ZX80
* ZX81

Choose the profile that matches your system:
[[images/quick_start/capture6.png]]

### Rebooting

After changing the Resolution and/or Scaling settings, you need to allow the system to reboot for these changes to take effect.

This will happen automatically when you exit the Main Menu by selecting the Return option:
[[images/quick_start/capture7.png]]

If for some reason you end up with a blank screen (because the resolution you chose was not compatible with your monitor), you can restore the default Resolution by holding down the Menu button (SW1) as the Pi boots. Hold the button down until the Pi's "Rainbow" screen appears, wait a couple more seconds, then release it.

### Auto Calibration

Once the system has rebooted, there is one final step you should perform: Auto Calibration. This optimizes the pixel sampling for the exact timing of your particular computer.

This is best performed in the highest resolution mode, with a reasonable about of text on the screen:

[[images/quick_start/capture8.png]]

Bring up the main menu again and select the Auto Calibration option:

[[images/quick_start/capture9.png]]

Note: On most systems you only need to perform Auto Calibration once. However, on the Beeb, you should perform Auto Calibration twice: once in MODE 0 (or 3), and again in MODE 7. This is because MODE 7 use different pixel clock to the other modes.

### Saving the Configuaration

After performing Auto Calibration, or indeed after changing any other settings, you need to select the "Save Configuration" option to make the changes permenant:
[[images/quick_start/capture10.png]]

Finally, select Return to close the menu:
[[images/quick_start/capture11.png]]

### Further Customizations

Each Profile represents a reasonable starting point for that system type, but you may want to make further changes. For example, turning on visible scan lines, selecting a border colour, or changing the default palette.

If you make additional changes, and you want these to be permenant, then you need to repeat the "Save Configuration" action. This will update the current Profile to include these changes· 

Note: The "Save Configuration" action applies only to the current profile. If you use several machines (with different profiles) and wanted to enable visible scan lines in all of them, you would need to make the change and repeat "Save Configuration" on each profile in turn. 

If at any time you want to revert back to the original version of the current Profile (with all of your changes removed), then select the "Restore Default Configuration" action. Again, this affects only the current Profile.

### Switching between RGB and YUV mode

You will only be offered profiles that work with the default RGB CPLD. To select YUV profiles (e.g. Atom) you must first reprogram the CPLD to YUV mode as follows:  
Select the "Info menu", then select the "Update CPLD Menu", finally select the YUV CPLD and click again to confirm programming. After reprogramming, the Pi will reboot and there will now be a different set of profiles that work with the YUV CPLD.  
To revert back to RGB mode, repeat the above and select the RGB CPLD.

## Documentation

The following documentation is available (or will be soon):

- [[Quick Start Guide]] (this document)
- [[Hardware Guide]]
- [[Reference Guide]]
- [[Tutorial on Adding a New Profile]]

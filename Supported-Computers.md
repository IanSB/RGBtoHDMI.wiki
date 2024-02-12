See the [[Cables]] section for documentation on wiring up supported computers

Note: There are three different versions of the CPLD firmware which you can program into the RGBtoHDMI board.  

Each CPLD firmware version contains features that allow it to work with different types of source but it was not possible to fit all the required features into the CPLD at the same time so they have been split as follows: 
 
The BBC CPLD supports capturing the BBC micro's mode 7 Teletext output  
The RGB CPLD supports separate syncs and additional bit depths and multipliers etc.  
The YUV CPLD supports YUV sub-sampling, leading sync edge triggering, PAL switch etc.  

All three CPLDs support a common subset of features so some profiles will work with any version as long as they only use that subset but any profile that uses one of the special features will only work with that version of the CPLD firmware. 

You can reprogram the CPLD firmware from the menus at any time so you can easily switch between BBC/RGB/YUV.  
The limiting factor restricting which computers will work with your RGBtoHDMI is which hardware interface you are using (i.e. Analog or Digital) and the profiles available to select will change depending on which CPLD firmware you have programmed and which interface you are using.

Note as mentioned above, some profiles will work with multiple combinations of CPLD and interface which may be convenient as it saves having to reprogram the CPLD or change the interface if you want to select them.

BBC CPLD with digital interface:

    (BBC) Acorn/Atom TTL
    (BBC) Acorn/BBC Master
    (BBC) Acorn/BBC Micro
    (BBC) Acorn/BBC NuLA 12bpp Mode7
    (BBC) Acorn/BBC NuLA 3bpp Mode7
    (BBC) Acorn/Communicator
    (BBC) Acorn/Electron
    (BBC) Acorn/System Teletext
    (BBC) Amstrad/Amstrad CPC PLUS
    (BBC) Apple/Apple II TTL
    (BBC) Apple/Apple IIc TTL
    (BBC) Apple/Apple IIe TTL
    (BBC) Camputers + Oric + Sharp/Camputers Lynx
    (BBC) Camputers + Oric + Sharp/Oric
    (BBC) Camputers + Oric + Sharp/Sharp MZ-700
    (BBC) Colour Genie + ABC 80 + RML/RML 480Z
    (BBC) Commodore/Amiga
    (BBC) Sinclair/Sinclair QL
    (BBC) Sinclair/ZX80 TTL
    (BBC) Test/Colour Test

RGB CPLD with digital interface:
  
    (RGB) Acorn/Atom VGA
    (RGB) Acorn/Atom TTL
    (RGB) Acorn/Electron
    (RGB) Amstrad/Amstrad CPC PLUS
    (RGB) Apple/Apple IIGS
    (RGB) Apple/Apple II TTL
    (RGB) Apple/Apple IIc TTL
    (RGB) Apple/Apple IIe TTL
    (RGB) Apple/Apple IIe Taxan XRGB
    (RGB) Apple/Apple Lisa TTL
    (RGB) Apple/Mac 128-512-Plus TTL
    (RGB) Apple/Mac Classic TTL
    (RGB) Apple/Mac Radius FPD
    (RGB) Apple/Mac SE-SE30 TTL
    (RGB) Atari/Atari ST
    (RGB) Atari/Atari STE
    (RGB) Atari/Atari ST     (No Blanking)
    (RGB) Camputers + Oric + Sharp/Camputers Lynx
    (RGB) Camputers + Oric + Sharp/Oric
    (RGB) Camputers + Oric + Sharp/Sharp MZ-700
    (RGB) Colour Genie + ABC 80 + RML/ABC80
    (RGB) Colour Genie + ABC 80 + RML/Colour Genie
    (RGB) Colour Genie + ABC 80 + RML/RML 480Z
    (RGB) Commodore/Amiga
    (RGB) Commodore/Amiga 2000
    (RGB) Commodore/Amiga 3000
    (RGB) Commodore/Amiga ECS     (SW3-Set2=1280)
    (RGB) Commodore/Amiga ECS 2000     (SW3-Set2=1280)
    (RGB) Commodore/Amiga ECS 3000     (SW3-Set2=1280)
    (RGB) Commodore/Commodore 128 CGA Brown
    (RGB) Commodore/Commodore 128 RGBI Yellow
    (RGB) Commodore/PET 2001-4000 9in Series
    (RGB) Commodore/PET 4000 Series CRTC
    (RGB) Commodore/PET 8000 Series CRTC
    (RGB) Commodore/ Commodore 128 CGA Alt If Flashing Screen
    (RGB) Commodore/ Commodore 128 RGBI Alt If Flashing Screen
    (RGB) Enterprise + Sam Coupe/Enterprise
    (RGB) Enterprise + Sam Coupe/Sam Coupe
    (RGB) IBM PC Compatible/CGA     (IBM New)
    (RGB) IBM PC Compatible/CGA     (IBM Old)
    (RGB) IBM PC Compatible/CGA     (SAMSUNG)
    (RGB) IBM PC Compatible/EGA
    (RGB) IBM PC Compatible/EGA Wonder 800+
    (RGB) IBM PC Compatible/ET3000AX
    (RGB) IBM PC Compatible/HEGA AUTO
    (RGB) IBM PC Compatible/Hercules
    (RGB) IBM PC Compatible/MDA
    (RGB) IBM PC Compatible/NEC MDA
    (RGB) IBM PC Compatible/NEC PC-16-01
    (RGB) IBM PC Compatible/OTIVGA
    (RGB) IBM PC Compatible/Olivetti Prodest-PC1
    (RGB) IBM PC Compatible/PC-98
    (RGB) IBM PC Compatible/VIDEO7 MDA
    (RGB) IBM PC Compatible/Wyse WY-700
    (RGB) Intellivision + Videopac C52/Intellivision
    (RGB) Intellivision + Videopac C52/Videopac C52
    (RGB) Sinclair/Sinclair QL
    (RGB) Sinclair/Spectrum +2     (Grey)
    (RGB) Sinclair/Spectrum 128
    (RGB) Sinclair/ZX80 TTL
    (RGB) Tandy/TRS 80 Model 3
    (RGB) Tandy/TRS 80 Model 4
    (RGB) Tandy/Tandy 1000 200 lines
    (RGB) Tandy/Tandy 1000 225 lines
    (RGB) UK101 + Laser 128 + Aquarius/Aquarius
    (RGB) UK101 + Laser 128 + Aquarius/Laser 128
    (RGB) Base Profiles/Mono 3BPP Base     (Max 60Mhz)
    (RGB) Base Profiles/RGB 12BPP Base     (Max 16Mhz)
    (RGB) Base Profiles/RGB 3BPP Base     (Max 60Mhz)
    (RGB) Base Profiles/RGB 6BPP Base     (Max 30Mhz)
    (RGB) Other/Meldas CNC9 Mono
    (RGB) Other/Tektronix 571
    (RGB) Other/Triumph-Adler PC-8
    (RGB) Test/Colour Test
    (RGB) Test/Multi Test
    (RGB) Test/Test 12BPP-Composite

YUV CPLD with digital interface:

    (YUV) Apple/Apple II TTL
    (YUV) Apple/Apple IIc TTL
    (YUV) Apple/Apple IIe TTL
    (YUV) Commodore/PET 2001-4000 9in Series
    (YUV) Sinclair/ZX80 TTL
    (YUV) Tandy/TRS 80 Model 3
    (YUV) Tandy/TRS 80 Model 4
    (YUV) UK101 + Laser 128 + Aquarius/UK 101 TTL
    (YUV) Base Profiles/Mono 6BPP Base     (Max 30Mhz)
    (YUV) Base Profiles/RGB 6BPP Base     (Max 30Mhz)
    (YUV) Test/Colour Test


BBC CPLD with analog interface:

    (BBC) Acorn/BBC Master
    (BBC) Acorn/BBC Micro
    (BBC) Acorn/Electron
    (BBC) Acorn/System Teletext
    (BBC) Amstrad/Amstrad CPC
    (BBC) Camputers + Oric/Camputers Lynx
    (BBC) Camputers + Oric/Oric
    (BBC) RML + Sharp/RML 480Z
    (BBC) RML + Sharp/Sharp MZ-700
    (BBC) Sinclair/Sinclair QL
    (BBC) Sinclair/Spectrum +2A
    (BBC) Sinclair/Spectrum +2     (Grey)
    (BBC) Sinclair/Spectrum +3
    (BBC) Sinclair/Spectrum 128     (Diode lead)
    (BBC) Sinclair/Spectrum 48K+c0pperdragon RGB
    (BBC) Sinclair/ZX-Harlequin-Nuvo
    (BBC) Other/Analog CGA
    (BBC) Test/Colour Test

RGB CPLD with analog interface:

    (RGB) Acorn/Electron
    (RGB) Amstrad/Amstrad CPC
    (RGB) Atari/Atari 2600 Lumacode     (Unterm)
    (RGB) Atari/Atari 5200 Lumacode     (Unterm)
    (RGB) Atari/Atari 800 Lumacode     (Unterm)
    (RGB) Atari/Atari 800 YUV LC
    (RGB) Camputers + Oric/Camputers Lynx
    (RGB) Camputers + Oric/Oric
    (RGB) Commodore/Commodore 128 Lumacode     (Unterm)
    (RGB) Commodore/Commodore 64 Lumacode     (Unterm)
    (RGB) Commodore/VIC 20 Lumacode     (Unterm)
    (RGB) RML + Sharp/RML 480Z
    (RGB) RML + Sharp/Sharp MZ-700
    (RGB) Sinclair/Sinclair QL
    (RGB) Sinclair/Spectrum +2A
    (RGB) Sinclair/Spectrum +2     (Grey)
    (RGB) Sinclair/Spectrum +3
    (RGB) Sinclair/Spectrum 128     (Diode lead)
    (RGB) Sinclair/Spectrum 48K+c0pperdragon RGB
    (RGB) Sinclair/Spectrum 48K Lumacode     (Unterm)
    (RGB) Sinclair/Spectrum 48K VLA82S+
    (RGB) Sinclair/ZX-Harlequin-Nuvo
    (RGB) TMS9918A + TMS9928A + TMS9929A/ColecoVision Lumacode     (Unterm)
    (RGB) TMS9918A + TMS9928A + TMS9929A/MSX1 Lumacode     (Unterm)
    (RGB) TMS9918A + TMS9928A + TMS9929A/Memotech MTX Lumacode     (Unterm)
    (RGB) TMS9918A + TMS9928A + TMS9929A/NABU Lumacode     (Unterm)
    (RGB) TMS9918A + TMS9928A + TMS9929A/SV-318 SV-328 Lumacode     (Unterm)
    (RGB) TMS9918A + TMS9928A + TMS9929A/Sord M5 Lumacode     (Unterm)
    (RGB) TMS9918A + TMS9928A + TMS9929A/TI-99-4a Lumacode     (Unterm)
    (RGB) TMS9918A + TMS9928A + TMS9929A/Tatung Einstein Lumacode     (Unterm)
    (RGB) Tandy + Dragon/U7 Tandy CoCo3 50Hz hires
    (RGB) Tandy + Dragon/U7 Tandy CoCo3 50Hz lowres
    (RGB) Tandy + Dragon/U7 Tandy CoCo 3 60Hz
    (RGB) Base Profiles/Mono 6BPP Base     (Max 30Mhz)
    (RGB) Base Profiles/RGB 6BPP Base     (Max 30Mhz)
    (RGB) Experimental/EF9340
    (RGB) Experimental/EF9345
    (RGB) Experimental/TS9347 40 COL
    (RGB) Experimental/TS9347 80 COL
    (RGB) Other/Analog CGA
    (RGB) Other/HP 9000 Composite 36Mhz
    (RGB) Test/Colour Test
    (RGB) Test/Multi Test Colour
    (RGB) Test/Multi Test Mono
    (RGB) Test/Old Multi Test

YUV CPLD with analog interface:

    (YUV) Acorn/Atom
    (YUV) Acorn/System 5     (80 Column)
    (YUV) Apple/Apple II
    (YUV) Apple/Apple IIc
    (YUV) Apple/Apple IIe
    (YUV) Apple/Apple I
    (YUV) Apple/Apple Lisa
    (YUV) Atari/Atari 2600 Lumacode
    (YUV) Atari/Atari 5200 Lumacode
    (YUV) Atari/Atari 800 Lumacode
    (YUV) Atari/Atari 800 YUV
    (YUV) Atari/Atari 800 YUV LC
    (YUV) Commodore/Commodore 128 Lumacode
    (YUV) Commodore/Commodore 128 YUV
    (YUV) Commodore/Commodore 64 Lumacode
    (YUV) Commodore/Commodore 64 YUV
    (YUV) Commodore/VIC 20 Lumacode
    (YUV) Exidy + Nascom + Jupiter Ace/Exidy Sorcerer     (Diode Lead)
    (YUV) Exidy + Nascom + Jupiter Ace/Jupiter ACE Composite
    (YUV) Exidy + Nascom + Jupiter Ace/Nascom II
    (YUV) Sinclair/Spectrum 48K     (9 colour YUV)
    (YUV) Sinclair/Spectrum 48K Lumacode
    (YUV) Sinclair/ZX80 Composite
    (YUV) Sinclair/ZX80 Modulator In Via 220R
    (YUV) Sinclair/ZX81 Composite
    (YUV) Sinclair/ZX81 Modulator In Via 220R
    (YUV) Superboard II + UK101 + Microtan/Microtan 65
    (YUV) Superboard II + UK101 + Microtan/Microtan 65 MT65-R
    (YUV) Superboard II + UK101 + Microtan/Superboard II 24x24
    (YUV) Superboard II + UK101 + Microtan/Superboard II 24x24 CEGMON
    (YUV) Superboard II + UK101 + Microtan/Superboard II 48x24
    (YUV) Superboard II + UK101 + Microtan/UK 101
    (YUV) TMS9918A + TMS9928A + TMS9929A/ColecoVision Lumacode
    (YUV) TMS9918A + TMS9928A + TMS9929A/MSX1 Lumacode
    (YUV) TMS9918A + TMS9928A + TMS9929A/Memotech MTX Lumacode
    (YUV) TMS9918A + TMS9928A + TMS9929A/NABU Lumacode
    (YUV) TMS9918A + TMS9928A + TMS9929A/SV-318 SV-328 Lumacode
    (YUV) TMS9918A + TMS9928A + TMS9929A/Sord M5 Lumacode
    (YUV) TMS9918A + TMS9928A + TMS9929A/TI-99-4a Lumacode
    (YUV) TMS9918A + TMS9928A + TMS9929A/Tatung Einstein Lumacode
    (YUV) Tandy + Dragon/Dragon
    (YUV) Tandy + Dragon/TRS 80 Model 1
    (YUV) Tandy + Dragon/TRS 80 Modified 1
    (YUV) Tandy + Dragon/Tandy CoCo 1
    (YUV) Tandy + Dragon/Tandy CoCo 2
    (YUV) Tandy + Dragon/Tandy MC10 50Hz
    (YUV) Tandy + Dragon/Tandy MC10 60Hz
    (YUV) Base Profiles/Mono 6BPP Base     (Max 22Mhz)
    (YUV) Base Profiles/RGB 6BPP Base     (Max 22Mhz)
    (YUV) Experimental/Epson QX10
    (YUV) Experimental/TS9347 40 COL
    (YUV) Experimental/TS9347 80 COL
    (YUV) Experimental/U7 Colecovision 50Hz
    (YUV) Experimental/U7 Sega SC3000 50Hz
    (YUV) Experimental/U7 SpectraVideo 328 50Hz
    (YUV) Experimental/U7 TI-99-4a 50Hz
    (YUV) Other/HP 9000 Composite Test V2 - 18Mhz
    (YUV) Other/TI Presenter TI-73+82+83
    (YUV) Other/TI Presenter TI-73+82+83 Smoothed
    (YUV) Other/TI Presenter TI-84
    (YUV) Other/TI Presenter TI-84 Smoothed
    (YUV) Other/TI Presenter TI-85+86
    (YUV) Other/TI Presenter TI-85+86 Smoothed
    (YUV) Other/TI Presenter TI-89 Smoothed
    (YUV) Other/TI Presenter TI-92+V200
    (YUV) Other/TI Presenter TI-92+V200 Smoothed
    (YUV) Test/Colour Test
    (YUV) Test/Multi Test Colour
    (YUV) Test/Multi Test Mono
    (YUV) Test/Old Multi Test
    (YUV) Test/Raw Atari 800 Lumacode
    (YUV) Test/Raw C64 Lumacode


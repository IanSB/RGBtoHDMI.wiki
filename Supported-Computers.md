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

    Acorn Atom TTL
    Acorn Electron
    Acorn Teletext
    Amiga
    Apple IIc TTL
    BBC Master
    BBC Micro
    BBC NuLA 3bpp Mode7
    BBC NuLA 12bpp Mode7
    Camputers Lynx
    Communicator
    Communicator Mode7
    Oric
    RML 480Z
    Sam Coupe
    Sinclair QL
    ZX80 TTL

RGB CPLD with digital interface:
  
    ABC80
    Acorn Atom TTL
    Acorn Electron
    Amiga
    Amiga 2000
    Apple IIc TTL
    Apple IIGS
    Apple_II-IIe_TTL
    Apple Lisa
    Aquarius
    Atari ST
    Atari STE
    Camputers Lynx
    Colour Genie
    Commodore 128-80col
    Intellivision (60Hz)
    Laser 128
    Mac Classic
    Olivetti Prodest-PC1
    Oric
    PC 98
    PC CGA MDA
    PC EGA
    PC ET3000AX
    PC OTIVGA
    RML 480Z
    Sam Coupe
    Sinclair QL
    Spectrum 128 +2
    Tandy 1000 200 Lines
    Tandy 1000 225 Lines
    TRS_80_Model_3
    ZX80 TTL

YUV CPLD with digital interface:

    Apple IIc TTL
    Tandy TRS80 Model 3
    ZX80 TTL

BBC CPLD with analog interface:

    Acorn Electron
    Acorn Teletext
    Amstrad CPC
    BBC Master
    BBC Micro
    Camputers Lynx
    Oric
    RML 480Z
    Sinclair QL
    Spectrum +2A+3

RGB CPLD with analog interface:

    Acorn Electron
    Amstrad CPC
    Camputers Lynx
    Oric
    RML 480Z
    Sinclair QL
    Spectrum +2A+3
    Tandy Color Computer 3 (requires U7 fitted on rear of analog interface)

YUV CPLD with analog interface:

    Acorn Atom
    Acorn System 5
    Apple II / IIe / IIc (composite)
    Atari 800 (requires c0pperdragon's YUV interface)
    Commodore 64 (requires c0pperdragon's YUV interface)
    Dragon
    Jupiter ACE Composite
    Nascom II
    Spectrum 48K (No bright colours)
    Superboard II
    Tandy CoCo 1-2
    TRS 80
    UK 101
    ZX80 Composite
    ZX81 Composite

YUV mode also supports the following but they are experimental and also require U7 fitted to the analog interface

    Colecovision
    Sega SC3000
    SpectraVideo 328
    TI994a (PAL version only with YUV output)

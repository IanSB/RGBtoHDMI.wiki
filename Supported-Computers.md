See the [[Cables]] section for documentation on wiring up supported computers

Note: There are three different versions of the CPLD firmware which you can program into the RGBtoHDMI board.  

Each CPLD version contains features that allow it to work with different types of source but it was not possible to fit all the required features into the CPLD at the same time so they have been split as follows: 
 
The BBC CPLD supports capturing the BBC micro's mode 7 Teletext output  
The RGB CPLD supports separate syncs and additional bit depths and multipliers etc.  
The YUV CPLD supports YUV sub-sampling, leading sync edge triggering, PAL switch etc.  

All three CPLDs support a common subset of features so some profiles will work with any version as long as they only use that subset but any profile that uses one of the special features will only work with that version of the CPLD firmware. 

You can reprogram the CPLD firmware from the menus at any time so you can easily switch between BBC/RGB/YUV.  
The limiting factor restricting which computers will work with your RGBtoHDMI is which hardware interface you are using (i.e. Analog or Digital) and the profiles available to select will change depending on which CPLD firmware you have programmed and which interface you are using.

Note as mentioned above, some profiles will work with multiple combinations of CPLD and interface which may be convenient as it saves having to reprogram the CPLD or change the interface if you want to select them.

BBC CPLD with digital interface:

    Acorn_Atom_TTL
    Acorn_Electron
    Acorn Teletext
    Amiga
    Apple IIc TTL
    BBC_Master
    BBC_Micro
    BBC_NuLA_3bpp_Mode7
    BBC_NuLA_12bpp_Mode7
    Camputers_Lynx
    Communicator
    Communicator_Mode7
    Oric
    RML_480Z
    Sam Coupe
    Sinclair_QL
    ZX80_TTL

RGB CPLD with digital interface:

    Acorn_Atom_TTL
    Acorn_Electron
    Amiga
    Amiga 2000
    Apple IIc TTL
    Aquarius
    Atari_ST
    Atari STE
    Camputers_Lynx
    Colour_Genie
    Commodore_128-80col
    Laser 128
    Mac Classic
    Olivetti Prodest-PC1
    Oric
    PC CGA MDA
    PC EGA
    PC ET3000AX
    PC OTIVGA
    RML_480Z
    Sam Coupe
    Sinclair_QL
    Spectrum_128_+2
    Tandy_1000 200 Lines
    Tandy 1000 225 Lines
    ZX80_TTL

YUV CPLD with digital interface:

    Apple IIc TTL
    Tandy TRS80 Model 3
    ZX80 TTL

BBC CPLD with analog interface:

    Acorn_Electron
    Acorn Teletext
    Amstrad_CPC
    BBC_Master
    BBC_Micro
    Camputers_Lynx
    Oric
    RML_480Z
    Sinclair_QL
    Spectrum_+2A+3

RGB CPLD with analog interface:

    Acorn_Electron
    Amstrad_CPC
    Camputers_Lynx
    Oric
    RML_480Z
    Sinclair_QL
    Spectrum_+2A+3
    Tandy Color Computer 3 (requires U7 fitted on rear of analog interface)

YUV CPLD with analog interface:

    Acorn_Atom
    Acorn_System_5
    Apple_II / IIe / IIc (composite)
    Atari_800 (requires c0pperdragon's YUV interface)
    Commodore_64 (requires c0pperdragon's YUV interface)
    Dragon
    Jupiter_ACE_Composite
    Nascom_II
    Spectrum_48K (No bright colours)
    Superboard_II
    Tandy_CoCo_1-2
    TRS_80
    UK_101
    ZX80_Composite
    ZX81_Composite

YUV mode also supports the following but they are experimental and also require U7 fitted to the analog interface

    Colecovision
    Sega_SC3000
    SpectraVideo_328
    TI994a (PAL version only with YUV output)

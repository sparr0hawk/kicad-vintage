# About

This is my collection of suppport files for KiCad, and contains all custom dependent symbols, thruhole footprints, and 3D models for my projects. Because I develop historical replica PCBs, I need footprints that match my boards exactly, with custom pad sizes and markings. I also need symbols that are not available/ included in KiCad's native repositories or elsewhere. There are also many missing gaps in KiCad's 3D models that are filled here

## How to use

1) Clone this repository into a working location
2) within the kicad project window, go to manage symbol libraries and manage footprint libraries, assign global libraries by selecting the folder icon and selecting all kicad_._sym files in the /symbols/ directory and all .pretty folders within /footprints/
3) configure path "VINTAGE_3D_DIR" within path variables window, assign it to /kicad-vintage/3d

## Projects using this Repository

* pong
* pong-ls
* doppel-1
* a1slim
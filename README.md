# SuPretendo Jr
Open Source Hardware reproduction of the late model SNES (often referred to as the "model 2" or "Jr") main board.

<br/>
<p align="center">
  <img src="img/pcb_3d_top.jpg">
</p>
<p align="center">
  <img src="img/pcb_3d_bottom.jpg">
</p>

This project aims to recreate the original hardware as accurately as possible.  Changes to accomodate modern parts where the originals are no longer available may be included.  Further modifications such as video output restoration or digital audio output are possible, but will not be included in the master branch of this repository.  Such modifications will only be made in separate branches or forks.

This project also includes detailed 3D models of several unique mechanical components such as connectors and switches, to aid in future preservation efforts that may involve recreating those parts.  It does not include models of the console shell, as that is beyond my current modeling capabilities.

## Project Status
- [x] US Version Schematic: Complete
- [x] US Version PCB Layout: All Nets Complete
- [x] Zone Fills: Complete
- [ ] Test Pads: None
- [x] DRC Errors: 0

## Future Improvements
- [ ] Identify potential BOM substitutions for parts such as the input filter, power switch, etc.
- [ ] Document international assembly variants
- [ ] Add traces and components to restore RGB Video, S-Video, and CSync output
- [ ] Identify a better match for the PCB reference designator silkscreen font
- [ ] Finish modeling the remaining mechanical parts (controller port connectors, cartridge slot connector, etc)
- [ ] Convert all component 3D models to VRML, with proper, consistent material properties
- [ ] Improve power rail decoupling on the main SoC for better analog signal quality


## License
Licensed under the CERN Open Hardware License Version 2 - Strongly Reciprocal (https://ohwr.org/cern_ohl_s_v2.txt)

©qwertymodo 2025

Neither I nor this project are in any way affiliated with Nintendo.
Taken from [Build Sheet Manager & “Adjust Live Z”](https://klipper.discourse.group/t/build-sheet-manager-adjust-live-z/4013). This is a small group of macros that implements Prusa’s Build Sheet system and Adjust Live Z behavior in klipper. Specifically:

You can have as many build sheets as you like, each with a unique human readable name
Each sheet has its own Z offset
A sheet can be installed in the printer and this persists across restarts.

When you “Adjust Live Z” (AKA Baby Stepping) with your klipper UI of choice the offset change is saved instantly to the sheet that is installed.
Anything thats not a true “Adjust Live Z” call wont change the sheet’s z-offset value. You need to set MOVE=1 and ADJUST_Z= in your call to SET_GCODE_OFFSET. 

This is how Fluidd, Mainsail & Klipper Screen etc do it. 

All other call patterns won't change the sheet offset.

Default sheets are already included which are linked to the Bed types found in OrcaSlicer
| Associated Macro | OrcaSlicer Bed Type |
|----------|-------|
|INSTALL_SHEET_COOL| Cool Plate |
|INSTALL_SHEET_ENGINEERING| Engineering Plate |
|INSTALL_SHEET_SMOOTH| High Temp Plate |
|INSTALL_SHEET_TEXTURED| Textured PEI Plate |

Bed Type installed and z offset will auto adjust on print start. Offset will be reset to 0 on end of print.

For this to function Support Multi bed types must be activated in OrcaSlicer

![](https://github.com/SoftFever/OrcaSlicer/wiki/images/bed-types.gif)

_Image from [OrcaSlicer Wiki](https://github.com/SoftFever/OrcaSlicer/wiki/bed-types)_
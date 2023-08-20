### Printer Setup
The following settings need to be set in your `printer.cfg`. If already present please replace with these.
```
[gcode_macro _optionscfg]
# Place all your customized options here. This will prevent them resetting on updates as well make backing up easier.
# example:
#variable_audio_status: False
gcode: # This line is required by Klipper.
# Any code you put here will run at klipper startup.

[include Ananke/ananke.cfg]

[idle_timeout]
timeout: 1800
gcode: _IDLER

[pause_resume]

[respond]

[virtual_sdcard]
path: ~/gcode_files # UPDATE THIS FOR YOUR PATH!!!
on_error_gcode: CANCEL_PRINT

[display_status]

[exclude_object]
```
Then add the following setting to your `moonraker.conf`
```
[file_manager]
enable_object_processing: True
```
After you have restarted both Klipper and Moonraker Ananke will be active.


### Slicer Setup
To make use of Ananke's features add these to your slicer profiles. This I have tested and can confirm it is compatible with the Slic3r family (PrucerSlicer, SuperSlicer and OrcaSlicer).

##### KAMP
If you are using KAMP make sure the `Labeling Objects` is selected in your slicer's printer profile.

![](https://raw.githubusercontent.com/kyleisah/Klipper-Adaptive-Meshing-Purging/main/Photos/Meshing-Assets/slicer-setting.png)

_Image from [KAMP Repository](https://github.com/kyleisah/Klipper-Adaptive-Meshing-Purging)_

##### Start G-code
```
SET_GCODE_VARIABLE MACRO=_printcfg VARIABLE=extruder_temp VALUE={first_layer_temperature[initial_extruder]}
SET_GCODE_VARIABLE MACRO=_printcfg VARIABLE=bed_temp VALUE={first_layer_bed_temperature[initial_extruder]}
SET_GCODE_VARIABLE MACRO=_printcfg VARIABLE=total_layer_count VALUE={total_layer_count}
SET_GCODE_VARIABLE MACRO=_printcfg VARIABLE=nozzle_size VALUE=0.4 ; Manually set 
START_PRINT
```
##### End G-code
```
END_PRINT
```
##### Before layer change
```
SET_GCODE_VARIABLE MACRO=_printcfg VARIABLE=layer_num VALUE={layer_num}
SET_GCODE_VARIABLE MACRO=_printcfg VARIABLE=layer_z VALUE={layer_z}
LAYER_CHANGE_BEFORE
```
##### After layer change
```
SET_GCODE_VARIABLE MACRO=_printcfg VARIABLE=layer_num VALUE={layer_num}
LAYER_CHANGE_AFTER
```
##### Change Filament G-code
```
M600
```
##### Filament preset
```
SET_GCODE_VARIABLE MACRO=_printcfg VARIABLE=material_type VALUE={filament_settings_id[0]}
SET_GCODE_VARIABLE MACRO=_printcfg VARIABLE=material_color VALUE={filament_colour}
SET_GCODE_VARIABLE MACRO=_printcfg VARIABLE=nevermore VALUE=False
SET_GCODE_VARIABLE MACRO=_printcfg VARIABLE=use_scrubber VALUE=False
SET_GCODE_VARIABLE MACRO=_printcfg VARIABLE=chamber_temp VALUE={chamber_temperature}
```
It would be possible to set this up in Ultimaker Cura. Unfortunately due to its issues with layer change placeholders and commands as well as the limited UI, doing such would require post processing plugin. At this time I have not attempted this but will update once I have figured it out

If you are using KAMP make sure the `Labeling Objects` is selected in your slicer's printer profile.

![](https://raw.githubusercontent.com/kyleisah/Klipper-Adaptive-Meshing-Purging/main/Photos/Meshing-Assets/slicer-setting.png)

_Image from [KAMP Repository](https://github.com/kyleisah/Klipper-Adaptive-Meshing-Purging)_
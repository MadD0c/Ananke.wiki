All settings are available for customization.
They can be changed using one of the following methods:

**Console Command**
```
SET_GCODE_VARIABLE MACRO=_defaultcfg VARIABLE=[Setting] VALUE=[Required Value]
```
This can not only be used to adjust settings on the fly, but also added to your slicer settings to adjust on a per print basis. Note if changed this way it will not persist post reboot or completion a print.

**Added to `printer.cfg`**
```
[gcode_macro _optionscfg]
variable_audio_status: False
gcode: # This line is required by Klipper.
```
Add settings here to allow for persistence across reboots and prints. The prefex variable_ needs to be appended to the required setting and added under the line `[gcode_macro _optionscfg]` as shown in the example above.

KAMP Settings
| Setting | Default | Type | Description |
|----------|---------|------|-------|
| kamp_verbose_enable |True|Boolean| KAMP information output when running. This is useful for debugging. |
| kamp_mesh_margin |0|Integer| xpands the mesh size in millimeters if desired. Leave at 0 to disable. |
| kamp_fuzz_amount |0|Integer| Slightly randomizes mesh points to spread out wear from nozzle-based probes. Leave at 0 to disable. |
| kamp_probe_dock_enable |False|Boolean| Set to True to enable the usage of a dockable probe. |
| kamp_purge_height |0.8|Integer| Z position of nozzle during purge. |
| kamp_tip_distance |0|Integer| Distance between tip of filament and nozzle before purge. Should be similar to PRINT_END final retract amount. |
| kamp_purge_margin |10|Integer| Distance the purge will be in front of the print area. |
| kamp_purge_amount |30|Integer| Amount of filament to be purged prior to printing. |
| kamp_flow_rate |12|Integer|Flow rate of purge in mm3/s. |
| kamp_smart_park_height |10|Integer| Z position for Smart Park. |
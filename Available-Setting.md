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

### Print Prep Variables
| Setting | Default | Type | Description |
|----------|---------|------|-------|
| extruder_pretemp |150|Integer| |

### Printer Idle Variables
| Setting | Default | Type | Description |
|----------|---------|------|-------|
| idle_extruder |False|Boolean| |
| idle_bed |True|Boolean| |
| idle_chamber |False|Boolean| |
| idle_steppers |True|Boolean| |
| idle_power |False|Boolean| |
| idle_time |900|Integer| |


### Print Head Parking Variables
| Setting | Default | Type | Description |
|----------|---------|------|-------|
| park_x |10|Integer| |
| park_y |250|Integer| |
| park_z_delta |10|Integer| |
| park_z_min |50|Integer| |
| park_speed |2000|Integer| |
| park_extrude |1.0|Integer| |
| maint_x |75|Integer| |
| maint_y |0|Integer| |
| maint_z |100|Integer| |
| standby_x |150|Integer| |
| standby_y |150|Integer| |
| standby_z |10|Integer| |
| preheat_x |10|Integer| |
| preheat_y |10|Integer| |
| preheat_z |50|Integer| |
| park_kamp |True|Boolean| Set to True to enable KAMP Smart Park |


### Chamber Variables
| Setting | Default | Type | Description |
|----------|---------|------|-------|
| chamber_name |chamber|String| |
| chamber_type |temperature_sensor|String| |
| chamber_time |10|Integer| |
| heat_soak |False|Boolean| |
| time_soak |False|Boolean| |
| temp_soak |False|Boolean| |
| nevermore_name |nevermore|String| |
| nevermore_type |fan_generic|String| |
| nevermore_speed |1.0|Integer| |
| scrub_time |10|Integer| |
| scrub_speed |1.0|Integer| |
| hours_until_replacementv |0|Integer| |
| filter_replacement |M118 Replace Filter Media|String| |


### Controller Fan Variables
| Setting | Default | Type | Description |
|----------|---------|------|-------|
| controller_fan |False|Boolean| |
| controller_fan_start |SYSTEM_FANS_ON|Macro| | 
| controller_fan_stop |SYSTEM_FANS_OFF|Macro| |


### Probing and Tramming Variables
| Setting | Default | Type | Description |
|----------|---------|------|-------|
| docking_probe |False|Boolean| |
| attach_macro |Attach_Probe|Macro| |
| dock_macro |Dock_Probe|Macro| |
| z_tilt |True|Boolean| |
| qgl |False|Boolean| |

### Bed Mesh Variables
| Setting | Default | Type | Description |
|----------|---------|------|-------|
| bed_mesh |True|Boolean| Set to True to enable Autobed Leveling |
| mesh_profile |default|String| Name of saved mesh to load if KAMP disabled |
| kamp |True|Boolean| Set to True to enable KAMP Meshing |

### Nozzle Cleaning Variables 
| Setting | Default | Type | Description |
|----------|---------|------|-------|
| cleaning |False|Boolean| Set to True to enable Nozzel cleaning |
| location_bucket_rear |True|Boolean| If bucket is located in rear |
| enable_purge |True|Boolean| If you want the purging routine in your bucket enabled, set to True (and vice versa). |
| purge_len |10|Integer| Amount of filament, in mm, to purge. |
| purge_spd |150|Integer| Speed, in mm/min, of the purge. |
| purge_temp_min |240|Integer| Minimum nozzle temperature to permit a purge. Otherwise, purge will not occur. |
| purge_ret |2|Integer| Retract length, in mm, after purging to prevent slight oozing. Adjust as necessary. |
| ooze_dwell |2|Integer| Dwell/wait time, in seconds, after purging and retracting. |
| brush_top |10|Integer| Adjust this so that your nozzle scrubs within the brush. |
| clearance_z |5|Integer| When traveling, but not cleaning, the clearance along the z-axis between nozzle and brush. |
| wipe_qty |3|Integer| Number of complete (A complete wipe: left, right, left OR right, left, right) wipes. |
| prep_spd_xy |3000|Integer| ravel (not cleaning) speed along x and y-axis in mm/min. |
| prep_spd_z |1500|Integer| Travel (not cleaning) speed along z axis in mm/min. |
| wipe_spd_xy |5000|Integer| Nozzle wipe speed in mm/min. |
| brush_start |50|Integer| Brush start X location |
| brush_width |52|Integer| Width of brush |
| brush_front |0|Integer| rush start Y location* |
| brush_depth |0|Integer| Brush depth*|
| bucket_left_width |67|Integer| Left bucket width |
| bucket_right_width |40|Integer| Right Bucket width |   
| bucket_gap |22|Integer| Bucket start buckets gap width |
| bucket_start |0|Integer| Bucket start X location |

*_only used if location_bucket_rear is False_

### Print Purge Variables
| Setting | Default | Type | Description |
|----------|---------|------|-------|
| purging |True|Boolean| Set to True to enable prePrint Purging (Separate from Cleaning Purge) |
| purge_kamp |True|Boolean| Set to True to enable KAMP Purge |


#### Simple Purge Line Settings
| Setting | Default | Type | Description |
|----------|---------|------|-------|
| purge_z_height |0.4|Integer| Height above the bed to purge |
| purge_tip_distance |3|Integer| Distance between filament tip and nozzle before purge (this will require some tuning) |
| purge_amount |40|Integer| Amount of filament to purge |
| purge_flow_rate |10|Integer| Desired flow rate in mm3/s |
| purge_x_default |10|Integer| X location to purge, overwritten if adaptive is True |
| purge_y_default |10|Integer| Y location to purge, overwritten if adaptive is True |
| purge_size |10|Integer| Size of the logo |
| purge_travel_speed |300|Integer| Travel speed |


### M600 AND FILAMENT SENSOR CONFIGURATION
| Setting | Default | Type | Description |
|----------|---------|------|-------|
| auto_filament_sensor |False|Boolean| Filament sensor auto activation |
| filament_sensor |filament_sensor|String| Filament sensor name |
| auto_load |False|Boolean| Filament auto load on runout |
| auto_unload |False|Boolean| Filament auto unload on runout |

#### The following manage behavior during filament changes:
| Setting | Default | Type | Description |
|----------|---------|------|-------|
| default_temp |220|Integer| The default temperature used |
| x |-15|Integer| Filament change park coordinate for X |
| y |220|Integer| Filament change park coordinate for Y |
| zmin |150|Integer| Minimum filament change park height |
| z |10|Integer| Filament change z-hop height |
| load_delay |0|Integer| Delay before loading on filament insert |
| load_fast |400|Integer| Length to load the filament before reaching the hotend |
| load_slow |75|Integer| Length to extrude/purge filament out of hotend |
| unload_length |430|Integer| Length of filament to retract during unload |
| purge_length |50|Integer| Length of filament to extrude during purge |
| post_load_retraction |0|Integer| Amount to retract after loading to limit oozing (in mm) |
| fast_speed |1000|Integer| Speed for fast extruder moves (between extruder and hotend) |
| med_speed |500|Integer| Speed for medium extruder moves (extruder catching the new filament) |
| slow_speed |250|Integer| Speed for slow extruder moves (actual extrusion out of the hotend) |
| park_speed |9000|Integer| Speed of X/Y moves during parking |

                           # NOTE: Speeds are given in mm/min 
################################
##### Post Print Variables #####
################################
| Setting | Default | Type | Description |
|----------|---------|------|-------|
| end_print |True|Boolean| |
| power_off |False|Boolean| |
| off_macro |POWEROFF|Macro| |
| unload_filament |False|Boolean| |
| m600 |M600|Macro| |

KAMP Settings
| Setting | Default | Type | Description |
|----------|---------|------|-------|
| verbose_enable |True|Boolean| KAMP information output when running. This is useful for debugging. |
| mesh_margin |0|Integer| xpands the mesh size in millimeters if desired. Leave at 0 to disable. |
| fuzz_amount |0|Integer| Slightly randomizes mesh points to spread out wear from nozzle-based probes. Leave at 0 to disable. |
| probe_dock_enable |False|Boolean| Set to True to enable the usage of a dockable probe. |
| attach_macro |Attach_Probe|Macro| The macro that is used to attach the probe. |
| detach_macro |Dock_Probe|Macro| The macro that is used to store the probe. |
| purge_height |0.8|Integer| Z position of nozzle during purge, default is 0.8. |
| tip_distance |0|Integer| Distance between tip of filament and nozzle before purge. Should be similar to PRINT_END final retract amount. |
| purge_margin |10|Integer| Distance the purge will be in front of the print area, default is 10. |
| purge_amount |30|Integer| Amount of filament to be purged prior to printing. |
| flow_rate |12|Integer|Flow rate of purge in mm3/s. Default is 12. |
| smart_park_height |10|Integer| Z position for Smart Park, default is 10. |

### Notification Settings
| Setting | Default | Type | Description |
|----------|---------|------|-------|
| output |117|Integer| Select 116, 117 or 118 to specify output method for feedback |
| led_status |False|Boolean| Use LED Status macros such as on the stealthburner |
| audio_status |False|Boolean| Use audio feedback macros |
| audio_freq |5|Integer| The frequency to repeat the audio tone |
| audio_macro |CHANGE_TUNE|Macro| |
| use_telegram |False|Boolean| Use Telegram feedback macros |
| use_fluidd |True|Boolean| Output subsequent macro commands to console |
| error_output |118|Integer| Select 116, 117, or 118 to specify output method for feedback |

#### LED Presets
| Setting | Default | Type | Description |
|----------|---------|------|-------|
| status_led |Stealthburner|String| |
| status_led_index |1|Integer| |
| led_status_ready |STATUS_READY|Macro| |
| led_status_busy |STATUS_BUSY|Macro| |
| led_status_homing |STATUS_HOMING|Macro| |
| led_status_z_calibrating |STATUS_CALIBRATING_Z|Macro| |
| led_status_mesh |STATUS_MESHING|Macro| |
| led_status_clean |STATUS_CLEANING|Macro| |
| led_status_heat_extruder |STATUS_HEATING_EXTRUDER|Macro| |
| led_status_heat_bed |STATUS_HEATING_BED|Macro| |
| led_status_printing |STATUS_PRINTING|Macro| |
| led_status_error |STATUS_ERROR|Macro| |
| led_status_m600 |STATUS_M600|Macro| |
| led_status_load |STATUS_701|Macro| |
| led_status_part_ready |STATUS_PART_READY|Macro| |
| led_status_unload |STATUS_M702|Macro| |
#### Audio Tones
| Setting | Default | Type | Description |
|----------|---------|------|-------|
| start_audio |PRINT_START_TUNE|Macro| |
| error_audio |GAME_OVER_TUNE|Macro| |
| success_audio |MARIO_TUNE|Macro| |
| resume_audio |START_TONES|Macro| |
| m600_audio |CHANGE_TUNE|Macro| |
| clean_audio |CLEAN_NOZZLE|Macro| |
| alert_on |ALERT_BEEP_ON|Macro| |
#### Notification Macros
| Setting | Default | Type | Description |
|----------|---------|------|-------|
| telegram_runout |TELEGRAM_FILAMENT_RUNOUT|Macro| |
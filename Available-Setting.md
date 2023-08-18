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
| Setting | Default | Description |
|----------|---------|-------------|
| extruder_pretemp |150| |

### Printer Idle Variables
| Setting | Default | Description |
|----------|---------|-------------|
| idle_extruder |False| |
| idle_bed |True| |
| idle_chamber |False| |
| idle_steppers |True| |
| idle_power |False| |
| idle_time |900| |


### Print Head Parking Variables
| Setting | Default | Description |
|----------|---------|-------------|
| park_x |10| |
| park_y |250| |
| park_z_delta |10| |
| park_z_min |50| |
| park_speed |2000| |
| park_extrude |1.0| |
| maint_x |75| |
| maint_y |0| |
| maint_z |100| |
| standby_x |150| |
| standby_y |150| |
| standby_z |10| |
| preheat_x |10| |
| preheat_y |10| |
| preheat_z |50| |
| park_kamp |True| Set to True to enable KAMP Smart Park |


### Chamber Variables
| Setting | Default | Description |
|----------|---------|-------------|
| chamber_name |chamber| |
| chamber_type |temperature_sensor| |
| chamber_time |10 |
| heat_soak |False| |
| time_soak |False| |
| temp_soak |False| |
| nevermore_name |nevermore| |
| nevermore_type |fan_generic| |
| nevermore_speed |1.0| |
| scrub_time |10| |
| scrub_speed |1.0| |
| hours_until_replacementv |0| |
| filter_replacement |M118 Replace Filter Media| |


### Controller Fan Variables
| Setting | Default | Description |
|----------|---------|-------------|
| controller_fan |False| |
| controller_fan_start |SYSTEM_FANS_ON| | 
| controller_fan_stop |SYSTEM_FANS_OFF| | 


### Probing and Tramming Variables
| Setting | Default | Description |
|----------|---------|-------------|
| docking_probe |False| |
| attach_macro |Attach_Probe| |
| dock_macro |Dock_Probe| |
| z_tilt |True| |
| qgl |False| |

### Bed Mesh Variables
| Setting | Default | Description |
|----------|---------|-------------|
| bed_mesh |True| Set to True to enable Autobed Leveling |
| mesh_profile |default| Name of saved mesh to load if KAMP disabled |
| kamp |True| Set to True to enable KAMP Meshing |

### Nozzle Cleaning Variables 
| Setting | Default | Description |
|----------|---------|-------------|
| cleaning |False| Set to True to enable Nozzel cleaning |
| location_bucket_rear |True| If bucket is located in rear |
| enable_purge |True| If you want the purging routine in your bucket enabled, set to True (and vice versa). |
| purge_len |10| Amount of filament, in mm, to purge. |
| purge_spd |150| Speed, in mm/min, of the purge. |
| purge_temp_min |240| Minimum nozzle temperature to permit a purge. Otherwise, purge will not occur. |
| purge_ret |2| Retract length, in mm, after purging to prevent slight oozing. Adjust as necessary. |
| ooze_dwell |2| Dwell/wait time, in seconds, after purging and retracting. |
| brush_top |10| Adjust this so that your nozzle scrubs within the brush. |
| clearance_z |5| When traveling, but not cleaning, the clearance along the z-axis between nozzle and brush. |
| wipe_qty |3| Number of complete (A complete wipe: left, right, left OR right, left, right) wipes. |
| prep_spd_xy |3000| Travel (not cleaning) speed along x and y-axis in mm/min. |
| prep_spd_z |1500| Travel (not cleaning) speed along z axis in mm/min. |
| wipe_spd_xy |5000| Nozzle wipe speed in mm/min. |
| brush_start |50| Brush start X location |
| brush_width |52| Width of brush |
| brush_front |0| Brush start Y location ** only used if location_bucket_rear is False ** |
| brush_depth |0| Brush depth ** only used if location_bucket_rear is False ** |
| bucket_left_width |67| Left bucket width |
| bucket_right_width |40| Right Bucket width |   
| bucket_gap |22| Bucket start buckets gap width |
| bucket_start |0| Bucket start X location |

### Print Purge Variables
| Setting | Default | Description |
|----------|---------|-------------|
| purging |True| Set to True to enable prePrint Purging (Separate from Cleaning Purge) |
| purge_kamp |True| Set to True to enable KAMP Purge |
| |Simple Purge Line| |
| purge_z_height |0.4| Height above the bed to purge |
| purge_tip_distance |3| Distance between filament tip and nozzle before purge (this will require some tuning) |
| purge_amount |40| Amount of filament to purge |
| purge_flow_rate |10| Desired flow rate in mm3/s |
| purge_x_default |10| X location to purge, overwritten if adaptive is True |
| purge_y_default |10| Y location to purge, overwritten if adaptive is True |
| purge_size |10| Size of the logo |
| purge_travel_speed |300| Travel speed |

### M600 AND FILAMENT SENSOR CONFIGURATION
| Variable | Default | Description |
|----------|---------|-------------|
| auto_filament_sensor |False| Filament sensor auto activation |
| filament_sensor |filament_sensor| Filament sensor name |
| auto_load |False| Filament auto load on runout |
| auto_unload |False| Filament auto unload on runout |
| | #### The following manage behavior during filament changes:| |
| default_temp |220| The default temperature used |
| x |-15| Filament change park coordinate for X |
| y |220| Filament change park coordinate for Y |
| zmin |150| Minimum filament change park height |
| z |10| Filament change z-hop height |
| load_delay |0| Delay before loading on filament insert |
| load_fast |400| Length to load the filament before reaching the hotend |
| load_slow |75| Length to extrude/purge filament out of hotend |
| unload_length |430| Length of filament to retract during unload |
| purge_length |50| Length of filament to extrude during purge |
| post_load_retraction |0| Amount to retract after loading to limit oozing (in mm) |
| fast_speed |1000| Speed for fast extruder moves (between extruder and hotend) |
| med_speed |500| Speed for medium extruder moves (extruder catching the new filament) |
| slow_speed |250| Speed for slow extruder moves (actual extrusion out of the hotend) |
| park_speed |9000| Speed of X/Y moves during parking |
 #### NOTE: Speeds are given in mm/min 

#### Post Print Variables
| Setting | Default | Description |
|----------|---------|-------------|
| end_print |True| |
| power_off |False| |
| off_macro |POWEROFF| |
| unload_filament |False| |
| m600 |M600| |

#### KAMP Settings
| Setting | Default | Description |
|----------|---------|-------------|
| verbose_enable |True| Set to True to enable KAMP information output when running. This is useful for debugging. |
| mesh_margin |0| Expands the mesh size in millimeters if desired. Leave at 0 to disable. |
| fuzz_amount |0| Slightly randomizes mesh points to spread out wear from nozzle-based probes. Leave at 0 to disable. |
| probe_dock_enable |False| Set to True to enable the usage of a dockable probe. |
| attach_macro |Attach_Probe| The macro that is used to attach the probe. |
| detach_macro |Dock_Probe| The macro that is used to store the probe. |
| purge_height |0.8| Z position of nozzle during purge, default is 0.8. |
| tip_distance |0| Distance between tip of filament and nozzle before purge. Should be similar to PRINT_END final retract amount. |
| purge_margin |10| Distance the purge will be in front of the print area, default is 10. |
| purge_amount |30| Amount of filament to be purged prior to printing. |
| flow_rate |12| Flow rate of purge in mm3/s. Default is 12. |
| smart_park_height |10| Z position for Smart Park, default is 10. |

### Notification Settings
| Setting | Default | Description |
|----------|---------|-------------|
| output |117| Select 116, 117 or 118 to specify output method for feedback |
| led_status |False| Use LED Status macros such as on the stealthburner |
| audio_status |False| Use audio feedback macros |
| audio_freq |5| The frequency to repeat the audio tone |
| audio_macro |CHANGE_TUNE| The frequency to repeat the audio tone |
| use_telegram |False| Use Telegram feedback macros |
| use_fluidd |True| Output subsequent macro commands to console |
| error_output |118| Select 116, 117, or 118 to specify output method for feedback |

#### LED Presets
| Setting | Default | Description |
|----------|---------|-------------|
| status_led |Stealthburner| |
| status_led_index |1| |
| led_status_ready |STATUS_READY| |
| led_status_busy |STATUS_BUSY| |
| led_status_homing |STATUS_HOMING| |
| led_status_z_calibrating |STATUS_CALIBRATING_Z| |
| led_status_mesh |STATUS_MESHING| |
| led_status_clean |STATUS_CLEANING| |
| led_status_heat_extruder |STATUS_HEATING_EXTRUDER| |
| led_status_heat_bed |STATUS_HEATING_BED| |
| led_status_printing |STATUS_PRINTING| |
| led_status_error |STATUS_ERROR| |
| led_status_m600 |STATUS_M600| |
| led_status_load |STATUS_701| |
| led_status_part_ready |STATUS_PART_READY| |
| led_status_unload |STATUS_M702| |
#### Audio Tones
| Setting | Default | Description |
|----------|---------|-------------|
| start_audio |PRINT_START_TUNE| |
| error_audio |GAME_OVER_TUNE| |
| success_audio |MARIO_TUNE| |
| resume_audio |START_TONES| |
| m600_audio |CHANGE_TUNE| |
| clean_audio |CLEAN_NOZZLE| |
| alert_on |ALERT_BEEP_ON| |
#### Notification Macros
| Setting | Default | Description |
|----------|---------|-------------|
| telegram_runout |TELEGRAM_FILAMENT_RUNOUT| |
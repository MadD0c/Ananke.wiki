
### Print Prep Variables
| Setting | Default | Type | Description |
|----------|---------|------|-------|
| extruder_pretemp |150|Integer|Extruder pre-heat temperature|
| z_tilt |False|Boolean| Use Z-Tilt |
| qgl |False|Boolean| Use QGL |
| built_sheet |False|Boolean| Use Build Sheet Auto Z Macro |
| filament_offset |False|Boolean| Use Filament Auto offset adjustment |

### Printer Idle Variables
| Setting | Default | Type | Description |
|----------|---------|------|-------|
| idler_extruder |False|Boolean| |
| idler_bed |True|Boolean| |
| idler_chamber |False|Boolean| |
| idle_steppers |True|Boolean| |
| idler_power |False|Boolean| |
| idler_led_off |True|Boolean| |


### Print Head Parking Variables
| Setting | Default | Type | Description |
|----------|---------|------|-------|
| park_x |10|Integer| Routine parking x position |
| park_y |250|Integer| Routine parking y position |
| park_z_delta |10|Integer|  Routine parking z delta position |
| park_z_min |50|Integer|  Routine parking z minimum position |
| park_speed |2000|Integer|  Routine parking speed |
| park_extrude |1.0|Integer|  Routine parking extrusion |
| park_maint_x |75|Integer|  Maintanance parking x position |
| park_maint_y |0|Integer|  Maintanance parking y position |
| park_maint_z |100|Integer|  Maintanance parking z position |
| park_purge_x |250|Integer|  Purge parking x position |
| park_purge_y |305|Integer|  Purge parking y position |
| park_purge_z |10|Integer|  Purge parking z position |
| park_standby_x |150|Integer|  Standby parking x position |
| park_standby_y |150|Integer|  Standby parking y position |
| park_standby_z |10|Integer|  Standby parking z position |
| park_preheat_x |10|Integer|  Preheat parking x position |
| park_preheat_y |10|Integer|  Preheat parking y position |
| park_preheat_z |50|Integer|  Preheat parking z position |
| park_filament_x |10|Integer|  Preheat parking x position |
| park_filament_y |10|Integer|  Preheat parking y position |
| park_filament_z |50|Integer|  Preheat parking z position |

### Chamber Variables
| Setting | Default | Type | Description |
|----------|---------|------|-------|
| chamber_heater |heater_bed|String|   |
| chamber_heater_target |100|Integer|   |
| chamber_sensor_type |temperature_sensor|String|   |
| chamber_sensor_name |chamber|String|   |
| chamber_heater_soak_temp |30|Integer|   |
| chamber_heater_soak_time |30|Integer|   |


### Controller Fan Variables
| Setting | Default | Type | Description |
|----------|---------|------|-------|
| controller_fan |False|Boolean| |
| controller_fan_start |SYSTEM_FANS_ON|Macro| | 
| controller_fan_stop |SYSTEM_FANS_OFF|Macro| |


### Probing and Tramming Variables
| Setting | Default | Type | Description |
|----------|---------|------|-------|
| docking_probe |False|Boolean| Use Docking type probe eg Klicky |
| attach_macro |Attach_Probe|Macro| Your attach probe macro |
| detach_macro |Dock_Probe|Macro| Your Docking macro |


### Bed Mesh Variables
| Setting | Default | Type | Description |
|----------|---------|------|-------|
| bed_mesh |True|Boolean| Set to True to enable Autobed Leveling |
| mesh_profile |default|String| Name of saved mesh to load if disabled |
| adaptive_mesh |True|Boolean| Set to True to enable Adaptive Meshing |
| adaptive_mesh_margin |0|Integer| Expands the mesh size in millimeters if desired. Leave at 0 to disable. |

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
| purging |False|Boolean| Set to True to enable preprint Purging (Separate from Cleaning Purge) |
| purge_type |Line|String| Set to prefered Purge type - Line or Voron |
| purge_height |0.8|Integer| Z position of nozzle during purge. |
| purge_tip_distance |0|Integer| Distance between tip of filament and nozzle before purge. Should be similar to PRINT_END final retract amount. |
| purge_margin |50|Integer| Distance the purge will be in front of the print area. |
| purge_amount |30|Integer| Amount of filament to be purged prior to printing. |
| purge_flow_rate |12|Integer| Flow rate of purge in mm3/s. |
| purge_debug | False|Boolean| |


### Post Print Variables #####
| Setting | Default | Type | Description |
|----------|---------|------|-------|
| end_print |True|Boolean| |
| end_print_power_off |False|Boolean| Power off post print |
| end_print_unload_filament |False|Boolean| Unload fillament post print |
| end_print_unload_macro |UNLOAD_FILAMENT|String| |
| end_print_retract_filament |True|Boolean| |
| end_print_retract_length |300|Integer| |

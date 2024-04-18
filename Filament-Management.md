## Macros
## Settings
### Filament Sensor Settings
| Setting | Default | Type | Description |
|----------|---------|------|-------|
| auto_filament_sensor |False|Boolean| Filament sensor auto activation |
| filament_sensor |filament_sensor|String| Filament sensor name |
| auto_load |False|Boolean| Filament auto load on runout |
| auto_unload |False|Boolean| Filament auto unload on runout |

### Filament Change Settings
| Setting | Default | Type | Description |
|----------|---------|------|-------|
| m600_default_temp |220|Integer| The default temperature used |
| m600_x |-15|Integer| Filament change park coordinate for X |
| m600_y |220|Integer| Filament change park coordinate for Y |
| m600_zmin |150|Integer| Minimum filament change park height |
| m600_z |10|Integer| Filament change z-hop height |
| m600_load_delay |0|Integer| Delay before loading on filament insert |
| m600_load_fast |400|Integer| Length to load the filament before reaching the hotend |
| m600_load_slow |75|Integer| Length to extrude/purge filament out of hotend |
| m600_unload_length |430|Integer| Length of filament to retract during unload |
| m600_purge_length |50|Integer| Length of filament to extrude during purge |
| m600_post_load_retraction |0|Integer| Amount to retract after loading to limit oozing (in mm) |
| m600_fast_speed |1000|Integer| Speed for fast extruder moves (between extruder and hotend) |
| m600_med_speed |500|Integer| Speed for medium extruder moves (extruder catching the new filament) |
| m600_slow_speed |250|Integer| Speed for slow extruder moves (actual extrusion out of the hotend) |
| m600_park_speed |9000|Integer| Speed of X/Y moves during parking |

*_NOTE: Speeds are given in mm/min_

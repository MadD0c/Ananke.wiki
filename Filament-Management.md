## Filament Handling Macros

These are taken from [Filament Handling Macros](https://github.com/garethky/klipper-voron2.4-config/blob/mainline/printer_data/config/filaments.readme.md) and the ability to store z-Offsets has been added.

### What this does
* Keep a number of filament presets stored in save variables by name. Filaments can be created and updated with `SETUP_FILAMENT`.
* Assign a preset to the printer with `SET_FILAMENT`, the assignment survives printer restarts
    * If you have a multi-tool printer you can assign a filament to each tool by tool index
* Display all of the filaments with `LIST_FILAMENT` and show what filament is configured now with `FILAMENT_STATUS`

This does not link in with Spoolman it only provides a printer based set of filament presents.

### Multi-tool Printer Support
All macros require a `TOOL_INDEX=n` parameter when used in a multi-extruder printer. Different filament types can be configured on independent extruders for IDEX and tool changer setups.

Multi-tool printers also get a different `FILAMENT_STATUS` output that shows the status of each tool individually:
```
T0: None
T1: PETG: Exruder: 250C, Heater Bed: 85C
T2: None
T3: PLA: Exruder: 220C, Heater Bed: 60C
```

### Filaments Starter Pack
```
SETUP_FILAMENT NAME=PLA EXTRUDER=215 BED=60 OFFSET=0.00
SETUP_FILAMENT NAME=PETG EXTRUDER=250 BED=85 OFFSET=0.00
SETUP_FILAMENT NAME=ASA EXTRUDER=260 BED=100 OFFSET=0.00
SETUP_FILAMENT NAME=PC EXTRUDER=275 BED=100 OFFSET=0.00
SETUP_FILAMENT NAME=PVB EXTRUDER=215 BED=75 OFFSET=0.00
SETUP_FILAMENT NAME=ABS EXTRUDER=255 BED=100 OFFSET=0.00
SETUP_FILAMENT NAME=HIPS EXTRUDER=220 BED=100 OFFSET=0.00
SETUP_FILAMENT NAME=PP EXTRUDER=240 BED=100 OFFSET=0.00
SETUP_FILAMENT NAME=FLEX EXTRUDER=240 BED=50 OFFSET=0.00
```

Saved Offsets will added to any other offests at the start of the print and removed at the end.

## Filament Settings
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

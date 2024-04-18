## Macros

## Settings
### Notification Settings
| Setting | Default | Type | Description |
|----------|---------|------|-------|
| status_output |117|Integer| Select 116, 117 or 118 to specify output method for feedback |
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
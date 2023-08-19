## Installation
Clone this repository into your `printer_data/config`
```
git clone https://github.com/MadD0c/Ananke.git
ln -s ~/Ananke printer_data/config/Ananke
```
Add below to your `printer.cfg` file. All options available can be found in `system/settings.cfg`
```
[gcode_macro _optionscfg]
# Place all your customized options here. This will prevent them resetting on updates as well make backing up easier.
# example:
#variable_audio_status: False
gcode: # This line is required by Klipper.
# Any code you put here will run at klipper startup.

[include Ananke/ananke.cfg]
```
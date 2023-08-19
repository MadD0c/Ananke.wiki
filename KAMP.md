### KAMP Installation

If you would like to make use of KAMP it needs to be installed as per their instructions as below.
> The cleanest and easiest way to get started with KAMP is to use Moonraker's Update Manager utility. This will allow you to easily install and helps to provide future updates when more features are rolled out!

> 1. `ssh` into your Klipper device and execute the following commands:
>    ```bash
>     cd
>     
>     git clone https://github.com/kyleisah/Klipper-Adaptive-Meshing-Purging.git
>     
>     ln -s ~/Klipper-Adaptive-Meshing-Purging/Configuration printer_data/config/KAMP

>     cp ~/Klipper-Adaptive-Meshing-Purging/Configuration/KAMP_Settings.cfg ~/printer_data/config/KAMP_Settings.cfg
>     ```
>     > **Note:**
>     > This will change to the home directory, clone the KAMP repo, create a symbolic link of the repo to your printer's config folder, and create a copy of `KAMP_Settings.cfg` in your config directory, ready to edit.
>     > 
>     > It is also possible that with older setups of klipper or moonraker that your config path will be different. Be sure to use the correct config path for your machine when making the symbolic link, and when copying `KAMP_Settings.cfg` to your config directory.

> 2. Open your `moonraker.cfg` file and add this configuration:
>    ```yaml
>    [update_manager Klipper-Adaptive-Meshing-Purging]
>     type: git_repo
>     channel: dev
>     path: ~/Klipper-Adaptive-Meshing-Purging
>     origin: https://github.com/kyleisah/Klipper-Adaptive-Meshing-Purging.git
>     managed_services: klipper
>     primary_branch: main
>     ```

>     > **Note:**
>     > Whenever Moonraker configurations are changed, it must be restarted for changes to take effect. If you do not want moonraker to notify you of future updates to KAMP, feel free to skip this.

There is no need to continue after Step 2 of their instructions as at that point Ananke takes over. The only additional step is to add below into your `printer.cfg` file.
```
[include Ananke/ananke.cfg]
```
The rest can be modified via the settings.

### KAMP Settings
| Setting | Default | Type | Description |
|----------|---------|------|-------|
| kamp_verbose_enable |True|Boolean| KAMP information output when running. This is useful for debugging. |
| kamp_mesh_margin |0|Integer| xpands the mesh size in millimeters if desired. Leave at 0 to disable. |
| kamp_fuzz_amount |0|Integer| Slightly randomizes mesh points to spread out wear from nozzle-based probes. Leave at 0 to disable. |
| kamp_purge_height |0.8|Integer| Z position of nozzle during purge. |
| kamp_tip_distance |0|Integer| Distance between tip of filament and nozzle before purge. Should be similar to PRINT_END final retract amount. |
| kamp_purge_margin |10|Integer| Distance the purge will be in front of the print area. |
| kamp_purge_amount |30|Integer| Amount of filament to be purged prior to printing. |
| kamp_flow_rate |12|Integer|Flow rate of purge in mm3/s. |
| kamp_smart_park_height |10|Integer| Z position for Smart Park. |
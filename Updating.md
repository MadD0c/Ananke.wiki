## Updating
The easiest to update the collection is via Moonraker Update Manager. Add below to your `moonraker.cfg` and restart Klipper
```yaml
[update_manager Ananke]
type: git_repo
origin: https://github.com/MadD0c/Ananke.git
path: ~/printer_data/config/Ananke
managed_services: klipper
```
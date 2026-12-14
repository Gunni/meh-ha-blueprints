# LG webOS set picture settings

Blueprint: [meh_set_picture_settings.yaml](meh_set_picture_settings.yaml). This is part of a
[personal repo](../../../README.md), so expect changes without notice.

Sets backlight and brightness on an LG webOS TV.

| Field | Value |
| --- | --- |
| `wanted_backlight` | whole number, 0–100 |
| `wanted_brightness` | whole number, 0–100 |
| `human` | `Yes` or `No` (default). Notify on the TV if nothing changes |

A number you leave out keeps its current value. Call it with neither to only
read the TV and update the helpers.

## Why the number helpers

Home Assistant has no entity showing the TV's backlight or brightness. The two
optional `input_number` helpers hold the values, so dashboards and automations
can read them.

The script reads the current values from the TV itself, not from the helpers.
The helpers are only updated when it runs, so after a change made with the TV
remote, call it without values to sync them. Changing a helper by hand does not
change the TV.

Create both as Number helpers (Settings, Devices & services, Helpers) with
minimum 0, maximum 100 and step size 1. Or in `configuration.yaml`:

```yaml
input_number:
  living_room_tv_backlight:
    name: Living room TV backlight
    min: 0
    max: 100
    step: 1
  living_room_tv_brightness:
    name: Living room TV brightness
    min: 0
    max: 100
    step: 1
```

## Install

1. Copy the file to `/config/blueprints/script/lg_webos/meh_set_picture_settings.yaml`.
2. Reload scripts (Developer tools, YAML).
3. To replace an existing script and keep its entity ID, so callers keep
   working, open it, choose "Edit in YAML" and use:

```yaml
alias: TV picture settings
use_blueprint:
  path: lg_webos/meh_set_picture_settings.yaml
  input:
    tv: media_player.CHANGE_ME
    # optional
    backlight_helper: input_number.CHANGE_ME
    brightness_helper: input_number.CHANGE_ME
```

When an entity is renamed, change it here (or in the UI). The blueprint and the
callers stay the same.

## Update

Copy the new file over the old one, then reload scripts.

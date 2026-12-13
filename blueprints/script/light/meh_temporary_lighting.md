# Temporary lighting

Blueprint: [meh_temporary_lighting.yaml](meh_temporary_lighting.yaml). This is part of a
[personal repo](../../../README.md), so expect changes without notice.

Saves two lights, sets them to chosen levels, and puts them back later.

## Settings

Set once, when you create a script from the blueprint:

| Setting | Default |
| --- | --- |
| Two lights | required |
| Brightness of each | 100 % and 40 % |
| Color temperature of each | 2000 K |
| Auto reset after (minutes) | 60 |

## Using it

Run the script to turn the mode on, and run it again to turn it off. It takes no
fields.

## When the mode ends

- you run the script again
- the time is up
- something else changes one of the lights

A light is restored only if it is still as the script set it. So if you dim one
light by hand, it keeps your setting and the other one goes back.

Changes in the first 10 seconds are only noticed after those 10 seconds.

The script keeps running while the mode is on. A Home Assistant restart ends the
watching and loses the saved states, so the lights stay as they are.

## Install

Import the blueprint, create a script from it and pick the lights. To update,
re-import it.

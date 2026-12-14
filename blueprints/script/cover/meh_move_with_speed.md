# Move covers with a chosen speed

Blueprint: [meh_move_with_speed.yaml](meh_move_with_speed.yaml). This is part of a
[personal repo](../../../README.md), so expect changes without notice.

Moves one or more covers to a position, or toggles them, at a chosen speed.

A Home Assistant [cover group](https://www.home-assistant.io/integrations/group/)
works too: each member is moved at a speed it offers. A group made outside Home
Assistant, such as a Zigbee group, is one cover to the script, so it only gets a
speed if that cover offers one itself.

| Field | Value | Default |
| --- | --- | --- |
| `cover` | one cover or a list | required |
| `target` | whole number, 0 (closed) to 100 (open) | toggle |
| `speed` | a speed name or a list of them | `low`, `silent` |
| `normal_speed` | what a speed select is set back to | `high` |

```yaml
action: script.cover_move
data:
  cover:
    - cover.living_room_blind
    - cover.living_room_curtain
  target: 20
```

## Toggle

Without `target`, all the covers get the same command:

| Covers right now | They |
| --- | --- |
| any is closing | open |
| any is opening | close |
| none moving, any is open | close |
| all closed | open |

So calling it again while they move reverses them.

## Speed

Each cover uses the first name in `speed` that it offers, in one of two ways:

- **Sent with the move**, for covers with a `supported_speeds` attribute.
- **Through a select**, for covers whose device has a `select` entity with
  `speed` in its ID. It is set before the move and set to `normal_speed` after.

A cover with neither moves at its normal speed. If you pass `speed` and no cover
offers it, nothing moves and you get a notification.

A select can be left on the slow speed if the script is interrupted, for example
by a restart. The next run that finishes sets it back.

## Install

Import the blueprint and create one script from it. It has no settings, since the
covers are passed on each call. See [Update](#update) for later changes.

## Update

Re-import the blueprint, or copy the new file over the old one and reload
scripts.

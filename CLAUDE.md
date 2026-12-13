Home Assistant script blueprints, one per file under `blueprints/script/`.

- This repo is public: no secrets, tokens or IP addresses allowed
- Never reference actual entities, devices or script names, anywhere: files,
  comments or commit messages. This applies to git history too. Made-up examples
  (`media_player.living_room_tv`) are fine.
- Validate every field a caller can pass and every state the script reads. On
  failure, create a persistent notification naming the script and value, then
  `stop` with `error: true`. A `stop` message is not templated, and the error
  may not reach the caller.
- `default`, `required` and `selector` under `fields:` only affect the UI. Handle
  missing values in templates.
- `!input` cannot be used inside a template. Assign it to a variable first.
- Home Assistant's Jinja sandbox forbids `list.append` and `dict.update`.
- An optional entity input can be empty, so do not use `!input` for it in
  `entity_id`; template it inside an `if`. A literal empty ID fails when the
  script is loaded, even in a skipped step.
- Each blueprint has a README next to it with the same name (`name.yaml`,
  `name.md`), linked from the table in the main README.
- Do not commit until the work is done and owner says to commit. Leave changes
  uncommitted until then, and never push unless the owner asks.

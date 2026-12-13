# Medieval Cookery Configuration

Recipes are configured in `recipes.yml`. The plugin's only other setting, usage reporting,
lives in `config.yml`; both files are written to the plugin's data folder on first startup.

## config.yml

| Key | Default | Description |
|-----|---------|-------------|
| `usage-reporting.enabled` | `true` | Whether the plugin reports usage events (see below). Set to `false` to turn it off. Other spellings of the block or the switch (`usage_reporting:`, `usageReporting:`, `enable: false`, `disabled: true`), or `usage-reporting: false`, also count as off. |
| `usage-reporting.endpoint` | `https://trace.danielstephenson.dev` | The trace server events are sent to. An empty string (`endpoint: ""`) means reporting is off regardless of `enabled`; a key with no value at all is read as the default. |
| `usage-reporting.key` | the plugin's key | Identifies this plugin to the trace server so reports are attributed to it. Not a secret: it ships in the default config and can only report as MedievalCookery. Empty means reporting is off regardless of `enabled`. |

An existing `config.yml` in the data folder is never overwritten by a plugin update. A server
upgraded from a version before the `usage-reporting` block existed keeps its old file, and the
plugin reads the bundled defaults for any key that file lacks, so reporting is active there too
unless the block is added and `enabled` set to `false`.

### Usage reporting

When the plugin is enabled, a small event is sent to the author's
[trace](https://github.com/Stephenson-Software/trace-client-java) server so it is known which
plugins are actually in use. An event carries the plugin's name, the event name (`startup`), and
the plugin version, plus a random server ID (the `server-id` line in `plugins/trace/config.yml`, which identifies no person, account or IP address; deleting the line gets a new one) — nothing about players or the world. Medieval Cookery has no
commands, so `startup` is the only event it sends. Sending happens off the main thread, never
delays a tick, and is dropped silently if the server cannot be reached. Set
`usage-reporting.enabled` to `false` to turn it off. Two other switches win over that setting:
`enabled: false` in `plugins/trace/config.yml` turns reporting off for every plugin on the server
that reports to trace (the file is written by the first such plugin to start), and the environment
variables `TRACE_USAGE_REPORTING=off` and `DO_NOT_TRACK=1` turn it off for the whole process. The
plugin says on every startup whether reporting is on, and why it is off. Details:
https://danielstephenson.dev/usage-reporting.

Only a value that clearly means on (`true`, or the string `true`, `on`, `yes` or `1`) turns reporting on: a quoted
`"false"`, a typo or an empty value turns it off, as does a `config.yml` that cannot be parsed. The
environment variables fail closed: `TRACE_USAGE_REPORTING` set to anything but blank or
`true`/`on`/`yes`/`1` turns reporting off, as does `DO_NOT_TRACK` set to anything but blank or
`0`/`false`/`off`/`no`.

## recipes.yml

### Where recipes.yml Lives

On first startup the plugin writes its bundled default `recipes.yml` into its own data
folder, and it is that copy which is read on every subsequent startup. The data folder is
`plugins/MedievalCookery/` unless the server has been started with its plugins directory
somewhere else, in which case it is `MedievalCookery/` under that directory. Server owners
should edit the copy in the data folder; the file at `src/main/resources/recipes.yml` in
this repository is only the default that gets written out when no copy exists yet.

An existing `recipes.yml` in the data folder is never overwritten by a plugin update,
so recipes added to the bundled default in a later version are not picked up until the
server copy is removed or updated by hand.

### recipes.yml Fields

| Field | Required | Description |
|-------|----------|-------------|
| `pluginVersion` | No | Version marker at the top of the file. Present in the bundled default but not currently read by the plugin. |
| `recipes.<id>` | Yes | One entry per recipe. The `<id>` is the key Bukkit registers the recipe under (`medievalcookery:<id>`), so it may contain only lowercase letters, digits, `/`, `_` and `-` — for example `fish_stew`, not `Fish_Stew`, `fish stew` or `fish.stew`. |
| `recipes.<id>.name` | Yes | Display name of the food item. A crafted food is tagged with its recipe's `<id>` and recognised by that tag, so the name can be changed without stranding foods already crafted; changing the `<id>` does strand them. Foods crafted before the tag existed are matched on this name, case-insensitively, together with the recipe's skin, so for those the name should stay unique and unchanged. |
| `recipes.<id>.recipe` | Yes | 3×3 crafting grid pattern, as a list of exactly 3 strings. A space means "empty slot". |
| `recipes.<id>.symbols` | Yes | Maps single pattern characters to Bukkit material names (for example `W: "WHEAT"`). A name is matched in any case, and may carry the `minecraft:` prefix the game shows, so `wheat` and `minecraft:wheat` also name `WHEAT`. A `.` cannot be a symbol: it separates the levels of a YAML path here, so the entry is dropped when the file is read. |
| `recipes.<id>.hungerDecrease` | No | Duration, in ticks, of the Saturation potion effect applied after the food is eaten. Must be a positive whole number. Defaults to `1` when omitted; a value that is not a number (such as `lots`, or a quoted `"5"`) or is `0` or less is logged as an error at startup and replaced with `1`, and the recipe still loads. A decimal is cut down to a whole number (`2.5` gives `2`). |
| `recipes.<id>.afterEatItem` | No | Bukkit material returned to the player after eating (for example `BOWL`), matched in the same way as a `symbols` material. No item is returned when omitted. |
| `recipes.<id>.textureBase64` | No | Base64-encoded skin texture used for the custom player-head item. |

A recipe entry that cannot be used as configured is skipped, and the reason is logged with
the entry's id. The remaining recipes still load, and the plugin still enables. An entry is
skipped when:

- its `<id>` contains a character other than a lowercase letter, a digit, `/`, `_` or `-`. A `.`
  in an `<id>` is read as a nested section, so `fish.stew` is logged under that id and not loaded,
  and is not a recipe `fish` either;
- it has no `name`;
- it has no `symbols` section, or that section declares no symbols;
- one of its symbols is longer than a single character;
- one of its symbols names no material, or names a material Bukkit does not recognise. A
  material Minecraft has renamed is recognised under either of its names: `GRASS` and
  `SHORT_GRASS` (renamed in 1.20.3) both work on every server, so a `recipes.yml` written
  before the rename keeps working after a server upgrade;
- one of its symbols names a material that has no item form, such as `CARROTS` (the planted
  crop, where the item is `CARROT`), `WATER` or `AIR`, which could never be placed in a
  crafting grid;
- its `recipe` pattern is not exactly 3 rows of exactly 3 characters;
- its pattern uses a character the `symbols` section does not declare, or declares a symbol
  the pattern never uses.

Three other values are tolerated rather than skipping the recipe, because none of them
prevents it from being crafted:

- a `hungerDecrease` that is not a number, or is `0` or less, is logged, and the recipe loads
  with a Saturation duration of `1` tick. A decimal is cut down to a whole number without a
  log line, so `2.5` gives `2`, while `0.5` becomes `0` and is logged and replaced with `1`;
- an `afterEatItem` naming a material Bukkit does not recognise, or one with no item form, is
  logged, and the recipe loads with no after-eat behaviour;
- a `textureBase64` value that is absent or shorter than 20 characters is not logged, and the
  food is a default-skinned player head carrying the configured display name. A value that is
  long enough but holds no skin URL is treated the same way, and a skin the server refuses —
  it accepts only `textures.minecraft.net` — is logged with the reason.

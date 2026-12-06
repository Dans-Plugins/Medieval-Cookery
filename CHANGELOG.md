# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

## [Unreleased]

## [0.4.0] – 2026-11-21

### Fixed

- A food held in the off hand can now be eaten. Only a right-click from the main hand started a meal, so with a food in the off hand the click did nothing at all: in the air nothing happened, and against a block the head was refused placement. Vanilla eats an off-hand food whenever the main hand's item has no use for the click, and the plugin now does the same, under the same rules as the main hand. The food is taken from the hand the meal was started from, and moving it out of that hand, including swapping it to the other hand, abandons the meal. With a food in both hands, one meal starts, from the main hand.

## [0.3.2] – 2026-11-20

### Fixed

- Usage reporting could be turned back on by an upgrade when the opt-out was written in a way the plugin did not recognise: under another spelling of the block (`usage_reporting:`, `usageReporting:`), as `usage-reporting: false`, or with another spelling of the switch (`enable: false`, `disabled: true`). On each version change the plugin then added the bundled `usage-reporting` block, `enabled: true`, next to the operator's setting. Each of these now counts as off, and every save writes `usage-reporting.enabled: false` into the real block, so the file shows that reporting is off.
- Usage reporting could be read as on after it had been turned off. A quoted `enabled: "false"`, or any other value that is not clearly on, was read as on and now turns reporting off. A `config.yml` that cannot be parsed, which Bukkit loads as empty and so reads as the bundled `enabled: true`, now turns reporting off. The vendored trace client is now 0.8.0, in which every opt-out fails closed: in `plugins/trace/config.yml` a quoted `"false"`, an empty `enabled:`, a typo, or a file that is there but unreadable now turn reporting off, as do `TRACE_USAGE_REPORTING` set to anything but blank or `true`/`on`/`yes`/`1` and `DO_NOT_TRACK` set to anything but blank or `0`/`false`/`off`/`no`.
- An empty `usage-reporting.enabled:` (no value) now turns usage reporting off. Bukkit drops a key with no value, so the bundled `true` used to win.
- A right-click with a food in hand on a chiseled bookshelf, anywhere but its front, now starts a meal. A chiseled bookshelf was treated as having a use of its own wherever it was hit, so no meal started, the head was then refused placement, and nothing happened at all. Vanilla uses the click only on the shelf's front, where a slot gives up its book or takes one, and passes a click on a side, the back, the top or the bottom on to the held item, so a vanilla food is eaten by the same click. A click on the front still keeps it.

## [0.3.1] – 2026-11-18

### Fixed

- A right-click with a food in hand on a bell, at a spot that does not ring it, now starts a meal. A bell was treated as having a use of its own wherever it was hit, so no meal started, the head was then refused placement, and nothing happened at all. Vanilla rings a bell only from a side below the top of its block: a floor bell from its front or back, a wall bell from the sides it swings to, and a ceiling bell from any side. It passes any other click (on the top or bottom, on the top strip where the bell is mounted, or on a floor or wall bell's other sides) on to the held item, so a vanilla food is eaten by the same click. A click that would ring the bell still rings it.

## [0.3.0] – 2026-11-16

### Fixed

- A right-click with a food in hand on redstone dust running in a line, a corner or a T now starts a meal. Redstone dust was treated as having a use of its own in every shape, so no meal started, the head was then refused placement, and nothing happened at all. Vanilla uses the click only to toggle a dot of dust into a cross and back, and passes it on to the held item for any other shape, so a vanilla food is eaten by the same click. A dot or a cross still keeps the click, including a cross of four real connections, which vanilla cannot toggle and would pass on.
- A right-click with a food in hand on a respawn anchor with no charge, a sweet berry bush with no ripe berries, or cave vines with no glow berries now starts a meal. These blocks were treated as having a use of their own in every state, so no meal started, the head was then refused placement, and nothing happened at all. In those states vanilla passes the click on to the held item, so a vanilla food is eaten by the same click. A charged anchor, a ripe bush and vines with berries still keep the click.
- A right-click on a command block, chain or repeating command block, structure block or jigsaw block with a food in hand now starts a meal, unless the player is an operator in creative mode. These blocks were treated as having a use of their own for everyone, so no meal started, the head was then refused placement, and nothing happened at all. Vanilla opens them only for a creative operator and passes anyone else's click on to the held item, so a vanilla food is eaten by the same click. A creative operator still opens the block's screen.
- A right-click on a candle, an iron door or an iron trapdoor with a food in hand now starts a meal. These were treated as blocks with a use of their own, so no meal started, the head was then refused placement, and nothing happened at all. A candle only reacts to an empty hand, flint and steel, a fire charge or another candle, and an iron door or trapdoor opens only by redstone, so a vanilla food is eaten by the same click. A candle cake still keeps the click, because it is eaten as a cake.
- A material in `recipes.yml` no longer has to be the exact upper-case Bukkit name. A symbol written as `wheat`, or as `minecraft:wheat` as the game shows it, was reported as an unknown material and its whole recipe was skipped, and an `afterEatItem: bowl` was dropped. Material names are now matched in any case, with or without the `minecraft:` prefix, and with spaces for underscores, as Bukkit's `Material.matchMaterial` matches them. The `GRASS`/`SHORT_GRASS` rename is honoured in those forms too.

## [0.2.9] – 2026-11-08

### Fixed

- An empty `usage-reporting.endpoint` (`""`) in `config.yml` no longer throws out of plugin startup. The value went unchecked to the trace client, which refuses a blank URL, so an `IllegalArgumentException` escaped `onEnable` even with `enabled: false`, before the plugin had said whether reporting was on. An empty endpoint now means reporting is off, as an empty `usage-reporting.key` does; it does not fall back to the default server, because a server owner who emptied it may have done so to stop reports.

## [0.2.8] – 2026-11-07

### Fixed

- A player in spectator mode can no longer start a meal. The check for whether a player may eat looked only at the hunger bar and at creative mode, so a spectator who was not full passed it, although a spectator cannot use a vanilla food. The right-click now does nothing and the food is kept.

## [0.2.7] – 2026-11-06

### Fixed

- A recipe id containing a `.` is now reported under the id as written. The docs listed `.` as allowed, but it separates the levels of a YAML path, so `fish.stew` was read as a `stew` section inside an entry `fish`: the recipe never loaded, and the log blamed a `fish` recipe for having no `name`, or said nothing at all when a `fish` recipe existed. `.` is no longer listed as allowed, and `CONFIG.md` notes that it cannot be a symbol either.

## [0.2.6] – 2026-11-05

### Fixed

- A right-click on a fence with a food in hand now starts a meal. A fence was treated as a block with a use of its own, so no meal started, and the click then went on to the item and the head was refused placement, so nothing happened at all. A vanilla food is eaten by the same click. The same goes for pumpkins, TNT, cauldrons, beehives, bee nests and campfires, which only react to particular items. Fence gates still open, and a player leading a mob still ties it to the fence.

## [0.2.5] – 2026-11-04

### Fixed

- A meal no longer starts when another plugin has denied the right-click. A protection, lobby or jail plugin that cancels the click stops the server from eating a vanilla food, but the plugin started a meal regardless, so the food was taken and the Saturation effect applied where eating was meant to be impossible. The listener now honours the denial, and runs at `HIGH` priority so that a plugin denying the click at `NORMAL` or below has already done so. A right-click in the air, which every listener receives already marked cancelled because there is no block to use, still starts a meal.

## [0.2.4] – 2026-10-31

### Fixed

- Eating a food in creative mode no longer takes it from the stack or gives the recipe's `afterEatItem`. Vanilla leaves a creative player's food in the hand and gives no container back, but the plugin took one food per meal and, for Beet Salad and Bowl of Rice, handed over a new Bowl each time. The Saturation effect and the meal message are unchanged.

## [0.2.3] – 2026-10-30

### Fixed

- A meal no longer starts when the player's hunger bar is full. Every right-click with a food in hand started one, so a full player lost a food each time, for a Saturation effect that could not raise their hunger any further. Vanilla does not start eating an ordinary food in that case, and the plugin now does the same: the right-click does nothing and the food is kept. A player in creative mode can still eat at any hunger level, as in vanilla.

## [0.2.2] – 2026-10-29

### Fixed

- A meal is abandoned when the player dies before it finishes. With keepInventory on, the food stayed in the dead player's hand and the meal was still completed 32 ticks after the right-click, while the player was on the death screen. One food was taken and the `afterEatItem` was given, but the Saturation effect was applied to the dead player and did not survive the respawn, so the food was lost for nothing. The food is now kept, and the player can eat again after respawning.

## [0.2.1] – 2026-10-25

### Added

- `CustomFoodRecipeTest`, which checks that every bundled `textureBase64` yields a skin on Mojang's texture host, and that a value with no usable skin in it leaves the head default-skinned rather than failing the recipe.

### Changed

- The usage-reporting "Details" link (startup notice, `config.yml` and the docs) now points at https://danielstephenson.dev/usage-reporting, a public page; the previous link led to a private repository and returned 404 for everyone. The vendored trace client is now 0.6.1, which carries the same link in the `plugins/trace/config.yml` header it writes. Details: https://github.com/Stephenson-Software/trace-client-java/releases/tag/0.6.1.
- Documentation corrected against the source. `USER_GUIDE.md` points to the README's tested-version list, and `USER_GUIDE.md` and `CONFIG.md` describe how a food is recognised (see the recipe-tag entry under Fixed). In `CONFIG.md` the "Where recipes.yml Lives" and "recipes.yml Fields" sections are now nested under the `recipes.yml` heading, as "Usage reporting" is under `config.yml`, instead of sitting beside it and leaving that heading empty.
- The vendored trace client is now 0.4.0, which tags every usage event with the plugin version. The plugin sends only `startup`, which already carried it, so what is sent is unchanged.
- The plugin now requires Spigot 1.18.1 or newer (`api-version: 1.18`), and is compiled against the 1.20.4 API instead of 1.16.1. 1.18.1 is the first version with the `PlayerProfile` API, which is now how a food head gets its texture; an older server refuses to load the jar rather than failing part-way through recipe loading. The `com.mojang:authlib` dependency, which only the removed reflection used, is gone. Building now needs JDK 17 or newer, because the API jar is compiled for Java 17.
- The vendored trace client is now 0.3.0: `plugins/trace/config.yml` can carry a `tags:` block whose entries are added to every event reported by every plugin on the server (the release gates write `ci: "true"` there so that test-server boots are left out of real-installation figures). Nothing changes for a server without a `tags:` block. Details: https://github.com/Stephenson-Software/trace-client-java/releases/tag/0.3.0

### Fixed

- A food can no longer be placed as a block. Only the main-hand right-click that starts a meal was cancelled, so a food held in the off hand was still placed against the block it was clicked on, as was one in the main hand clicked against a block whose own use passes the click on to the item, such as a fence. The placed head did not keep the recipe tag a food is recognised by, so breaking the block gave back a head that was no longer that food. Every placement of a food is now refused.
- A meal is abandoned when the player logs out before it finishes. It used to be completed anyway, 32 ticks after the right-click, against the player who had already left: when their inventory had no room for the recipe's `afterEatItem`, that item was dropped on the ground where they logged out, while the food they had started eating was still theirs when they came back. Each right-click followed by a quit left a free Bowl behind.
- A recipe's `afterEatItem` is dropped at the player's feet when their inventory has no room for it. It was lost instead, because what did not fit was never handed back to the world. That was the usual outcome for a player with a full inventory eating from a stack of more than one food, since the food's own slot stays occupied: Beet Salad and Bowl of Rice took their Bowl with them.
- The plugin's recipes are removed from the server when it is disabled. Bukkit does not remove a plugin's recipes for it, so after the plugin was disabled on a running server (by a plugin manager, say) the foods could still be crafted, although nothing could eat them any more, and enabling it again added every recipe a second time under the same key.
- The message that confirms a meal says "an" before a food whose name starts with a vowel. It always said "a", so a recipe added as `Apple Pie` told every player `You ate a Apple Pie, it was delicious.` The first letter after any colour code decides. The five bundled foods all start with a consonant, so their message is unchanged.
- A `hungerDecrease` in `recipes.yml` that is not a number, such as `lots` or a quoted `"5"`, is now logged at startup. It was already replaced with the default of `1`, but silently, so a server owner who mistyped it got a 1-tick Saturation effect with no hint why. The recipe still loads.
- A `hungerDecrease` of `0` or less in `recipes.yml` is no longer passed on to the Saturation effect. `-1` is Bukkit's infinite potion duration, so a food configured with it granted Saturation that never wore off, and `0` gave no effect at all. Such a value is now logged at startup and replaced with the default of `1`; the recipe still loads.
- A recipe whose id in `recipes.yml` is not a valid Bukkit recipe key, such as `Fish_Stew` or `fish stew`, no longer stops the plugin from enabling. Bukkit allows only lowercase letters, digits, `/`, `.`, `_` and `-` in the key a recipe is registered under, and threw for anything else; that exception escaped recipe loading, so the recipes after it were never read and the listener that lets foods be eaten was never registered. Such an entry is now reported against its id and skipped, and the remaining recipes load. `README.md`, `CONFIG.md` and `CONTRIBUTING.md` now state the rule.
- A recipe symbol naming a material with no item form, such as `CARROTS` (the planted crop) where `CARROT` (the item) was meant, is now caught while `recipes.yml` is read: the recipe is skipped and the symbol and material are logged. It was previously accepted and handed to Bukkit as an ingredient that can never be placed in a crafting grid. An `afterEatItem` with no item form is logged, and the recipe loads with no after-eat behaviour, as an unrecognised one already was.
- A player head renamed in an anvil after a recipe is no longer eaten as that food. A crafted food carried no marker of its own and was recognised by its display name alone, so any head named e.g. `steak sandwich` granted the recipe's Saturation and after-eat item without its ingredients. A crafted food is now tagged with its recipe's id and recognised by that tag, which also means a food renamed in an anvil stays edible and changing a recipe's `name` no longer strands foods already crafted. A food crafted before this change has no tag and is still recognised by its name, but only when its skin is also the recipe's; for a recipe with no `textureBase64` such a food is no longer edible, because it cannot be told apart from a renamed head.
- Food heads get their texture on current servers. The texture was applied by calling CraftBukkit's private `CraftMetaSkull.setProfile(GameProfile)` through reflection, and that method no longer exists on Spigot 26.2, so every custom-head recipe logged a `NoSuchMethodException` stack trace during startup and produced a default-skinned head. The skin URL is now read out of the recipe's `textureBase64` and applied through the public `PlayerProfile` API, which every server since 1.18.1 has. A `textureBase64` that holds no skin URL leaves the head default-skinned, as a missing one always has, and a skin the server rejects — it accepts only `textures.minecraft.net` — is logged with the reason instead of throwing.
- Beet Salad loads again on current servers. Its recipe named the material `GRASS`, which Minecraft renamed to `SHORT_GRASS` in 1.20.3, so on a newer server the recipe was skipped as referencing an unknown material. The bundled `recipes.yml` now says `SHORT_GRASS`, and a material name on either side of that rename is accepted on every server, so a `recipes.yml` already on disk from before the rename keeps working after a server upgrade, and the new bundled file works on a server from before it.

## [0.2.0] – 2026-09-19

### Added

- The plugin now reports a `startup` usage event on enable to the author's trace server so it is known which plugins are in use. The event carries the plugin name, the event name and the plugin version; nothing about players or the server. Medieval Cookery has no commands, so there is no per-command event. Reporting runs off the main thread, never delays a tick, drops silently when the server is unreachable, and is turned off with `usage-reporting.enabled: false` in the new `config.yml`. The default config carries the plugin's key, so reporting is active out of the box unless turned off — including on servers upgraded from a version before `config.yml` existed, whose data folder is never rewritten: the plugin reads the bundled defaults for any key the file lacks.
- The foods can be eaten. Right-clicking one held in the main hand starts a meal that takes 32 ticks, the same as a vanilla food, with the eating sound playing throughout; the food is then taken from the hand, the Saturation effect lasts for the recipe's `hungerDecrease` ticks, and the `afterEatItem` is returned. Crafting was previously the only behaviour the plugin had: the foods are player heads, which vanilla does not treat as edible, so no consumption event was ever fired for them and the eating code had no caller. The right-click is cancelled, so a food is no longer placed as a block instead of eaten. A meal is cancelled, with nothing consumed and no effect applied, if the food leaves the main hand before the last bite. A block with a use of its own — a chest, a door, a workstation — keeps its right-click, as it does for a player carrying a vanilla food, so carrying a food does not make the world unusable; sneaking eats in front of one.
- `CustomFoodItemTest` and `EatListenerTest`, which cover what may begin a meal: that a left-click, a pressure plate, an ordinary food, a block, a mob head and a right-clicked container are each turned away before anything is consumed.
- `ConfigServiceTest`, which covers how a hand-edited `recipes.yml` entry is validated: the symbol-to-material mapping and the crafting pattern are each checked against a configuration written for the test, so the handling of a server owner's mistake is exercised rather than only the bundled default.
- A first automated test, `RecipesResourceTest`, which checks the bundled `recipes.yml` against the schema documented in `CONTRIBUTING.md`: every recipe must carry a display name, a 3×3 pattern, symbols that agree with that pattern and map to materials Bukkit recognises, and a positive `hungerDecrease`. JUnit 5 and Surefire are wired into the build, so `mvn test` and `mvn clean package` run it.
- A `Dev Release` workflow, which republishes a rolling `dev` prerelease of `main` on every non-documentation push. This is what Dan's Plugin Manager's experimental channel installs from: `/dpm get medievalcookery --experimental` reads `releases/tags/dev`, so without it there is nothing for that command to download. The prerelease is unreleased, unreviewed code and is marked as such.

### Changed

- Usage reporting is now disclosed on every startup: the plugin logs whether reporting is on — and what is sent, where, and how to turn it off — or why it is off. Two new opt-outs win over `usage-reporting.enabled`: `enabled: false` in `plugins/trace/config.yml`, a server-wide switch written by the first trace-reporting plugin to start, and the environment variables `TRACE_USAGE_REPORTING=off` / `DO_NOT_TRACK=1`. `README.md` gained a "Usage reporting" section. Nothing about what is sent changed.

### Fixed

- `recipes.yml` is read from the plugin's own data folder. The path was hardcoded as `./plugins/MedievalCookery/`, resolved against whatever directory the server process was started in, while the bundled default is written to the data folder the server assigns. On a server whose plugins directory is not `plugins/` beneath its working directory the two are different folders, so the default was written to one and a non-existent file read from the other: no recipe loaded, nothing was craftable, and every restart repeated it. The folder name is also no longer a second copy of the plugin's name, which had to agree with `plugin.yml` for the file to be found at all.
- An unreadable `recipes.yml` no longer leaves the loaded recipe list null. Recipe loading returns null when the file cannot be read or has no `recipes` section, and that null was stored as-is. It was harmless while nothing consulted the list, but the list is now read on every interaction, so it would have thrown once per right-click instead of once at startup. The list stays empty in that case.
- The plugin enables on servers whose world is not named `world`. Startup iterated the players of `getWorld("world")`, which is null on any server with a different `level-name`, so the plugin failed to enable there with a `NullPointerException`. Every online player is now iterated directly, which also covers players outside the default world.
- A malformed entry in `recipes.yml` no longer stops the plugin from enabling. A missing `symbols` section, a `recipe` pattern that is not 3 rows of 3 characters, a symbol the pattern never uses, and a recipe with no `textureBase64` each threw out of recipe loading and took the whole plugin down with them. Each is now reported against the offending entry's id, that one entry is skipped, and the remaining recipes load.
- An unusable material name in `recipes.yml` is detected where it is configured. Symbol material names were compared to the empty string by reference, so a symbol explicitly configured as `""` was accepted, and a name Bukkit does not recognise was accepted as well — both were stored as a null material and only surfaced later as a recipe that silently failed to register. Both are now caught while the entry is read, and reported with the symbol and the material name that was configured. An unrecognised `afterEatItem`, which was swallowed by a `catch` that could not fire, is now reported too.
- The version reported to Bukkit is now the real project version. `plugin.yml` carries `${project.version}`, but no resource filtering was configured, so the packaged file kept that literal string and every install reported its version as `${project.version}`. `src/main/resources/plugin.yml` is now filtered during the build; `recipes.yml` is still copied verbatim so that its Base64 texture data is left untouched.
- The project builds again on current JDKs. `pom.xml` declared `maven-compiler-plugin` twice, the second declaration pinning source and target level 7, which JDK 20 and newer reject outright. A single pinned declaration now compiles at level 8.
- The `Dev Release` workflow now retries publishing the `dev` prerelease before giving up. The release and its tag have to be deleted and recreated for the tag to move to the new commit, and a transient API failure inside that window previously left the repository with no `dev` release at all until the workflow was re-run by hand. Each attempt now starts from a clean slate, and an exhausted retry fails loudly.

## [0.2.0-SNAPSHOT-8-8-2026] – 2026-08-08

### Changed
- Medieval-Cookery is now developed AI-first. Day-to-day feature work, grooming, review and maintenance run through AI agents working directly against this repository, with the maintainers setting direction and approving what lands. The version bump marks that change in how the project is built — it is not a break in behaviour, configuration or stored data, and existing installations can upgrade in place. Released as `0.2.0-SNAPSHOT-8-8-2026`: the AI-first line has not yet been verified in live operation, and the dated snapshot designation stays until it has.

### Changed
- Documentation corrected against the source. `hungerDecrease` is documented as the duration in ticks of the Saturation potion effect rather than an amount of saturation; `CONFIG.md` and `USER_GUIDE.md` now direct server owners to `plugins/MedievalCookery/recipes.yml` rather than the bundled default; per-field requiredness, defaults and load-failure behaviour are documented; `USER_GUIDE.md` records that no event handler currently consumes a Medieval Cookery food item; `CONTRIBUTING.md` records that the build requires JDK 17; and `.github/copilot-instructions.md` points at the real source package.

### Fixed
- `plugin.yml`'s `main` class pointed to `com.gmail.medievalcookery.MedievalCookery`, which does not exist, preventing the plugin from loading at all. It now points to the actual main class, `dansplugins.medievalcookery.MedievalCookery`.

## [0.1]

### Added
- Craftable food recipes: Salmon Roll, Beet Salad, Bowl of Rice, Steak Sandwich, Salted Herring.
- Custom item textures via Base64-encoded skin data.
- `hungerDecrease` and `afterEatItem` recipe properties.

Don't write code unless explicitly asked to.  
Your job is to analyze user edits to check for errors or possible bugs.
Ignore unused imports.
Before decompiling mods, check if the source is available in this folder's folder.

## Project

**Item & Block Info Hud** (`itemblockinfohud`, Modrinth slug `ibihud`): Minecraft mod extracted from the `HudInfos`
feature of Insane's Survival Overhaul (ISO). Shows infos on the top left of the screen (cardinal direction, altitude,
biome, time/day) when the player has certain items in the inventory (also inside searchable containers), is looking
at an item frame holding one of them, or is looking at certain blocks.

Design decisions, to do and ideas are in `DESIGN.md`; user-facing changes go in `changelog.md` under `# Upcoming`.

## Stack

- Minecraft 26.1.2 (unobfuscated, no Parchment), NeoForge (ModDevGradle), Java 25. Versions in `gradle.properties`.
- Depends on **InsaneLib** (from Modrinth maven): features are classes extending `Feature` annotated with
  `@LoadFeature`, config fields are `public static` fields annotated with `@Config`, loaded through `ILModConfig`.
- `src/main/templates/META-INF/neoforge.mods.toml` is expanded with properties from `gradle.properties` by the
  `generateModMetadata` task.

## Structure (`src/main/java/insane96mcp/itemblockinfohud/`)

- `ItemBlockInfoHud` — common entrypoint: registers the `CLIENT` config, datagen, network payload.
- `ItemBlockInfoHudClient` — client entrypoint (`dist = Dist.CLIENT`): GUI layer, warning in chat on
  login if the server doesn't have the mod.
- `data/HUDInfo` — a HUD line: id (also the name of its item and block tag), renderer `(Player) -> List<Component>` (one per line),
  enabled config option, and consumers filling its tags' default contents in datagen. Holds the registry (registration
  order = render order) with the built-in infos (`cardinal_direction`, `depth`, `time`, `biome`); the registry is
  frozen when the config spec is built.
- `feature/IBIHFeature` — the whole HUD (`@LoadFeature` name "HUD Infos"): generates one config toggle per registered
  `HUDInfo` (`loadConfigOptions`), GUI layer and the checks (inventory, searchable containers via
  `CONTAINER`/`BUNDLE_CONTENTS` components, item frame, looked-at block).
- `data/generator/IBIH{Item,Block}TagsProvider` — generate each `HUDInfo`'s tag through its consumers, plus the item
  tag `searchable_containers`. Optional entries for other mods use `addOptional`.
- `util/Utils` — cardinal direction lang key and time formatting.
- `network/ServerPresencePayload` — never sent; registered as `optional()` only so the client can detect whether the
  server has the mod (`connection.hasChannel`).

## Key constraints

- The mod is needed server-side to work: tags are synced from the server and replace the client ones.
  Clients can join servers without it (a chat warning is shown instead), and the optional payload lets clients
  without it join servers that have it.
- HUD toggles are client config only; the server decides which items/blocks enable the infos, only through tags.
- Client-only code (`Minecraft`, GUI events) must not be reachable from the common entrypoint.
- Lang keys use the mod namespace (`itemblockinfohud.*`, built with `ItemBlockInfoHud.lang(path)`); biome names use
  vanilla `biome.<namespace>.<path>` keys.

## Commands

- `./gradlew build` — build the jar.
- `./gradlew runClient` / `runServer` — run the game.
- `./gradlew runData` — regenerate `src/generated/resources` (tags). Re-run after changing the tags providers and
  commit the generated files.
- `publish.sh` — publishes to maven local and triggers the GitHub `publish.yaml` workflow on the current branch.

## Website & Wiki

The website source (if any) is in `D:\Programming\Web Creations\Website\insane96.eu` (git repository, remote `Insane96/Website`). This mod's page is in `projects\mods\<modid>\`, with one folder per Minecraft version.  
The wiki source (if any) is in this repo's parent folder under `<mod_name>.wiki`.

## Changelog

Don't mention config option names in `changelog.md`: describe the change in gameplay terms only (e.g. "now get 2 sockets by default", not "`defaultSockets` config option").

# Ultimate Duckov Statistics

Ultimate Duckov Statistics (UDS) records proven single-player gameplay events in local per-save profiles. It never writes Duckov save files and has no telemetry or online account.

**Version 1.6.1** preserves the extraction summary across map travel, improves First Person Camera headshot tracking, and warns when recording capabilities are disabled at startup. See the [release notes](RELEASE_NOTES.md) and [GitHub downloads](https://github.com/bamboechop/ultimate-duckov-statistics/releases).

## Install and use

English and German are included. UDS follows the game's language, including changes while the panel is open. Tabs provide overflow indicators and scrolling controls; measured wrapping and spacing keep longer translations readable. Translation volunteers can leave their language in a Steam Workshop comment once the listing is available.

See [INSTALL.md](INSTALL.md) for installation, activation, data locations, export/reset and troubleshooting. The verified baseline is Duckov 2.3.30 / Steam build 24013657 / Unity 2022.3.62f2 on Windows, with the separately installed [HarmonyLib dependency](https://steamcommunity.com/sharedfiles/filedetails/?id=3589088839) at 2.4.1.0. Game, Unity and Harmony DLLs are never bundled.

Outside raids, open Statistics from the main menu, base pause menu or configurable keyboard shortcut. UDS defaults new settings to **Ctrl+Alt+S** and accepts a single key or any combination of Ctrl, Alt and Shift with a key. Existing bindings, including F8, remain unchanged; select the shortcut in Diagnostics to change it. For Ctrl+Alt chords use left Alt, because AltGr is reserved for text entry. See [shortcut behavior and native checks](docs/MODIFIER_SHORTCUTS.md). Opening by shortcut at base starts a native pause, which also stops camera rotation in the inspected First Person Camera build. Closing resumes only a pause UDS started; an existing pause menu stays open. The retained native shell contains Overview, Runs, Records, Combat, Equipment, Economy, Crafting, Item Use, About and Diagnostics. About introduces UDS and its author, and invites translation volunteers to leave a comment on the Steam Workshop page. It contains no external links or browser actions. Long localization text uses measured layout, clipping and scrolling. Missing required native objects can prevent construction; appearance differences do not reject the shell.

Since 1.2.0, opening displays the selected view's containers before filling in its data. Loading text appears only after 250 ms, and visited views stay cached while closed for reuse on reopening. Profile or native-canvas changes discard that cache. The user confirmed smooth opening and the removal of the initial visual flashes; see the [retained UI behavior and qualification](docs/RETAINED_UI_RESPONSIVENESS_EXPERIMENT.md).

## Statistics and evidence

- Runs, physical movement, teleport/transition-excluded distance, ordered maps and repeated visits use native lifecycle boundaries. Active raid time excludes loading and pause. Records retain eligibility and integrity evidence.
- Version 1.1.1 includes Runs → Map & Kills: automatic per-enemy encounters, animated walking paths, dotted teleports, separate visits and linked map/feed selection. Weapon/ammunition, damage and inspected loot retain recorded evidence. See [production integration and qualification](docs/COMBAT_ENCOUNTER_PRODUCTION.md).
- Overview and exports separate recorded base distance from recorded raid distance and show their combined total. Base collection begins with the first valid observation; it cannot reconstruct earlier movement. Collection-start and partial-coverage information describe its limits. Runs, routes and records remain raid-only.
- Accepted firing actions preserve proven weapon/ammunition pairing. Combat uses exact actual damage, actor ownership, player kills, observed world deaths, headshots and completed player projectiles. Delayed effects keep proven application-time source identity; unknown source evidence stays unknown while independently proven outcomes remain available. [Route completeness](docs/RUN_ATTRIBUTION.md) distinguishes source associations from per-map totals.
- Equipment records observed loadout, attachment, native-slot and nested-slot state and active-raid duration. Proven empty, missing and partially observed state remain distinct. Container counting uses native map/key identity.
- Item activation, consumption and attributed healing remain separate. Known, unknown and modded items retain stable identities and supported effect classifications.
- Money and physical Cash flows are separate from current holdings. Hydration, internal transfers and unproven source attribution do not invent economic activity. A constant-size activation/sequence cursor protects economy replay.
- Crafting records proven successful output delivery, actions, quantities, recipe/batch identity, proven consumed item resources and total currency charge. World time records forward native clock movement and independently proven sleep completion.

The verified baseline does not prove rejected trigger attempts, ammunition units consumed or projectiles created per firing callback, tote-effect activation, secured/lost acquired Cash, crafting workstation/run/map context, multiple-output recipes, or a Money/Cash split of crafting charges. Those metrics have no dormant adapter or permanently disabled export surface. Missing Harmony, foreign patch conflicts, later native drift and partial live evidence can still degrade otherwise supported metrics without erasing independent siblings.

The [native contract documents](docs/M17_NATIVE_CONTRACTS.md) and [M18 removal inventory](docs/M18_REMOVAL_INVENTORY.md) explain these boundaries. Unknown, Unavailable, Partial, repaired evidence and supported zero are never interchangeable.

UDS retains optional [First Person Camera, Become Veteran and Storage Search Bar compatibility](docs/MOD_COMPATIBILITY.md), preserving native behavior when their integration paths are inactive. Shared combat buff observation runs independently of healing attribution. Compatibility is limited to the inspected builds and callbacks; unknown patches and runtime changes can still disable affected recording. Enable Harmony and optional mods before UDS, then restart Duckov after changing the enabled mod set. The compatibility document separates completed gameplay checks from broader native checks and known limitations.

Since 1.4.0, UDS includes a consistent [results-screen summary](docs/EXTRACTION_SUMMARY.md) for active raid time, proven player kills and estimated net value. The estimate is the change in wallet Money plus 50% of durability-adjusted carried/equipped/pet item raw value; it is not sale proceeds. Death value remains unavailable without proven retained items. Disable the separate Match Total & Duration & Stash Value and Show kills on extract mods to avoid duplicate summaries.

The [game-day HUD](docs/GAME_DAY_HUD.md) shows `Day N` / `Tag N` beneath the weather using the loaded game clock. It follows the native HUD through scene fades and does not depend on when UDS was installed or its statistics were reset. Disable Show Game Days to avoid a duplicate label.

The optional [player kill feed](docs/PLAYER_KILL_FEED.md) shows confirmed player kills and deaths below the storm information, with weapon icons, known fatal distances and verified outgoing headshots. Configure it in **Diagnostics → Data & settings → Kill feed**. It defaults to six entries lasting ten seconds. Names use blue for the player and yellow for the other actor; distance sits beneath the weapon. Barrel kills use a distinct explosion icon and do not inherit gun headshots. Only player kills/deaths appear, and missing position evidence omits the distance. Entries clear when travelling between maps. Disable CS Like Kill Feed to avoid duplicate feeds; UDS does not change other mods' settings.

## Local data and current format

The first public format baseline is `uds-profile-v1`, **schema 1**, with data below `%USERPROFILE%/AppData/LocalLow/TeamSoda/Duckov/UltimateDuckovStatistics/v1/`. This deliberately starts fresh from the schema-18 development/RC profiles; they are incompatible and are not converted. If left on disk, the mod archives them intact and creates fresh statistics. Older `0.x` data is not imported or deleted. Clean installation and valid schema-1 reinstallation are supported; no development-data migration code ships. Incompatible/future profiles remain protected. Schema revisions follow stored-format changes independently of release versions.

Current source stores changed records in one SQLite database and loads completed-run details on demand. Automatic recovery-copy writes and promotion have been removed; SQLite WAL transactions retain FULL synchronization. Database corruption can make statistics unavailable because there is no automatic duplicate to restore. See [the single-database policy](docs/SINGLE_DATABASE_STORAGE.md). Valid current-format JSON profiles are imported once; SQLite then becomes authoritative. Diagnostics exports `statistics.zip` containing one `statistics.json` file; see the [JSON export contract](docs/JSON_EXPORT.md). Diagnostics can also [restore a saved JSON or ZIP export](docs/JSON_RESTORE.md) after validation and confirmation, replacing only the selected slot's UDS statistics. Current-format validation, interrupted-run/session recovery, generation isolation, deferred replay watermarks and reset/export safety remain required. Older JSON-only builds cannot read subsequent SQLite updates. A failed durability boundary retains pending data with bounded retry and diagnostics. Reset archives only the UDS generation and defaults to Cancel. Export captures an immutable generation snapshot as local zipped JSON.

Save fingerprints and native pre-save evidence prevent unrelated save generations from being combined. Playing while UDS is inactive can make continuity unprovable; the prior generation is then archived. See [local-data and privacy details](docs/LOCAL_DATA.md).

Every `0.x` GitHub download and v1 release candidate was a voluntary testing artifact. The supported Workshop upgrade baseline will be the version explicitly distributed through the verified Steam Workshop channel. A local build or GitHub testing download alone does not establish that baseline.

## Build and qualify

Install .NET 8 and set `DUCKOV_PATH` to the local game root. Run:

```powershell
./scripts/build.ps1 -DuckovPath $env:DUCKOV_PATH
```

This runs Debug/Release tests, the installed-native probe, warning-free native build, 13-file packaging and artifact audits. The package includes three UDS DLLs, pinned SQLite dependencies and notices, `INSTALL.md`, `LICENSE`, and the tracked `mod/info.ini` and `mod/preview.png`. The exact inventory is maintained in `scripts/package-inventory.ps1`; [SQLite dependency details](SQLITE_DEPENDENCIES.md) identify the bundled libraries. Deployment copies and verifies the full package. The isolated shell suite source-links real panel/shell code and tests access, overflow, input/focus, listener and private-material ownership through boundary doubles. It cannot establish native rendering or GPU resource behavior.

`verify-reproducibility.ps1` builds an immutable commit under two checkout roots and compares all three UDS DLLs, their portable PDBs and deterministic ZIP bytes. `audit-artifacts.ps1 -OrdinaryRelease` checks builder-path leakage and absence of diagnostic IL call sites. `deploy.ps1` requires a closed game, retains a verified previous UDS package outside the native loader scan root and reads back exact deployed hashes.

Follow [PERFORMANCE.md](PERFORMANCE.md), [validation evidence](TESTING.md) and the [release procedure](docs/RELEASE_PROCESS.md). The [M18 acceptance record](docs/M18_ACCEPTANCE.md) and [RC2 record](docs/RC2_RELEASE.md) preserve completed reviews and native qualification, including accepted performance deviations and coverage limits. Synthetic stress tests support diagnosis; recorded ordinary Release versus Harmony-only gameplay captures establish the bounded native performance evidence. Version-only changes require new artifact verification, not a repeated unaffected gameplay campaign.

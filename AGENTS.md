# AGENTS.md

## Language

All documentation in this repository (README, AGENTS.md, code comments, commit messages) is written in **English**.

## Project

WoW addon `ActiveGearHighlight` (shown as "Active Gear Highlight"): one smart macro per equipment set that equips the set, or saves/re-equips it when the player changed the set they're wearing. Marks the button of the worn set on any action bar with a static border (and a glow while changed).

- `ActiveGearHighlight.toc`: addon manifest, interface `16001` (WoW Forever only, Classic Era is not supported), SavedVariables `ActiveGearHighlightDB` (account-wide options) and `ActiveGearHighlightCharDB` (per character: `current` = set ID of the worn set, `names[setID]` = last known set names for rename detection, `specs[setID]` = spec group 1/2 to switch to before equipping the set)
- `Locales.lua`: all user-facing strings. English is the base table, other locales only override keys. Exposed as `ns.L`. Covers every text locale of the WoW Forever client (product `wowf`, `supported_text_locales` in its product config): enUS, deDE, frFR, esES, esMX (copy of esES with a few overrides), ptBR, ruRU, koKR, zhCN, zhTW. There is no itIT client. The TOC has a localized `Notes-xxXX` for each.
- `Core.lua`: options defaults, set helpers (`ns.Diff` compares equipped items with a set slot by slot, honoring ignored slots; by item ID and by `GetItemLocations`, because a set stores the exact item and you can own the same item twice with different enchants), tracking of the worn set, the dual spec link (switch the spec, then equip), the actions (`ns.Smart`, `ns.Equip`, `ns.Save`, `ns.RequestSave`), the `/agh` command and all events
- `Macros.lua`: parsing `/agh` macros, creating them (character macros first), and keeping them in sync (set icon, renamed sets, the "current set" macro's name and icon). Macros can't be created or edited in combat; syncing is deferred to `PLAYER_REGEN_ENABLED`.
- `Buttons.lua`: finding action buttons of all bar addons (named lists, Blizzard's `ActionBarButtonEventsFrame.frames`, LibActionButton registries, plus one walk over all frames), reading the action slot of a button, the border/glow overlay, and the action tooltip hook (`GameTooltip:SetAction`)
- `Dialog.lua`: the save/re-equip window listing the changed slots
- `EquipmentManager.lua`: hooks `PaperDollEquipmentManagerPane_InitButton` so dragging a set from the Equipment Manager picks up our macro (Shift-drag keeps Blizzard's set button) and the set shows its linked spec group (number in Blizzard's `SpecRing`). Adds the spec choice to the set's gear-button menu with `Menu.ModifyMenu("MENU_PAPERDOLL_FRAME", ...)`; the set is the one whose `EditButton` is under the mouse while the menu is built.
- `Options.lua`: options page with Blizzard's Settings API (vertical layout)

Key behavior:

- "Worn set" = the set equipped last (`EQUIPMENT_SWAP_FINISHED` carries the set ID). If the gear stops matching it but matches another set exactly, that set takes over. During a swap (`EQUIPMENT_SWAP_PENDING` until `..._FINISHED`) nothing is re-evaluated.
- A macro belongs to us when a line starts with `/agh` or `/activegear`, or with `/sgs` or `/smartgear` (the commands of the old name "Smart Gear Switcher", still registered so old macros keep working). One-line macros with the old commands are rewritten to `/agh` on the next macro sync. Managed set macros have the exact body `/agh <set name>`; the "current set" macro is `/agh current`. A set name always wins over the keywords (`save`, `restore`, `equip`, `macro`, `current`).
- Button states: `worn`, `changed`, `missing` (worn set, `ns.StateOf`) always win; otherwise `spec` (static border, same thickness) when the set is linked to the active spec group (`ns.IsActiveSpecSet`). `spec` only exists in `Buttons.lua`, tooltip and dialog use `ns.StateOf`.
- Saving sets the save-ignore flags to the set's ignored slots, calls `C_EquipmentSet.SaveEquipmentSet`, then restores the previous flags (the Equipment Manager uses them for its own display).
- None of the C_EquipmentSet functions used are protected in Forever, but armor can't be swapped in combat: equipping in combat is queued until combat ends.
- Dual spec in Forever: spec groups 1 (primary) and 2 (secondary), `GetNumSpecGroups()` > 1 once unlocked, `C_SpecializationInfo.GetActiveSpecGroup()` / `SetActiveSpecGroup(group)` (a cast of a few seconds, `/usetalents` doesn't exist). Labels are Blizzard's `DUAL_SPEC_PRIMARY` / `DUAL_SPEC_SECONDARY`; Forever has no simple spec name per group (talents are one Traits tree). Equipping a linked set while the other group is active calls `SetActiveSpecGroup`, remembers the cast (`UNIT_SPELLCAST_START` right after), and runs the click again once the talent events report the group active; an interrupted or failed cast cancels it, a 30 s timeout drops it. Blizzard's own `C_EquipmentSet.AssignSpecToEquipmentSet` (spec index, hidden in Forever's UI) is not used.

The Forever UI source is mirrored at https://github.com/Gethe/wow-ui-source (branch `forever`, game type "Camelot"). Check it before relying on Blizzard frame or function names.

When adding a user-facing string, add the key to the English base table and to every locale in `Locales.lua`.

## Installed copies

The addon is installed as a plain copy (not a clone) in:

- `C:\Program Files (x86)\World of Warcraft\_forever_\Interface\AddOns\ActiveGearHighlight`

After changing the `.toc` or any `.lua`, copy them to the Forever installation. The folder name must stay `ActiveGearHighlight`.

## Testing

There is no automated test setup. Changes are verified in game with `/reload`; Lua errors show up with `/console scriptErrors 1`. A syntax check is possible with `luajit -bl <file>.lua`.

## Releasing

Published on CurseForge as project `1788950` (https://www.curseforge.com/wow/addons/active-gear-highlight) and as GitHub releases. Releases are built by `.github/workflows/release.yml` with the BigWigs packager (`.pkgmeta` sets the folder name and leaves out `AGENTS.md`/`CLAUDE.md`).

1. Commit and push the changes to `main`.
2. Tag and push: `git tag -a vX.Y.Z -m "X.Y.Z"` and `git push origin vX.Y.Z` (semantic versioning).
3. The workflow packages the addon, replaces `@project-version@` in the TOC with the tag, uploads the zip to CurseForge (game version from the TOC interface, WoW Forever) and creates the GitHub release.

The CurseForge upload needs the repository secret `CF_API_TOKEN`. Never edit `## Version` in the TOC by hand; installed dev copies show `@project-version@`.

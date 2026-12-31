# Changelog

All notable changes to this project are documented here. This project follows Semantic Versioning.

## [Unreleased]

## [3.0.0] - 2026-12-28
- In-game text in all 12 game languages; mod description in 11 (`modinfo.json` has no Brazilian slot)
- Breaking: moved everything that is not a specialist to the separate [Oddities](https://github.com/peeweeh/anno-117-oddities) mod: +50t storage, 6/8/12 loading slots, the Materials Care Package, and the Pax Amicitia diplomacy boost
- The Legacy Chest now grants only the 12 specialists; its 75-each starter goods are gone because the Oddities materials chest covers them
- The Legacy Chest grants 5 Gracchus Duilius instead of 1
- Scipio now gives only +5 population; his happiness, health, fire safety, knowledge, belief and prestige bonuses are removed
- Update both mods together: a saved Materials Care Package keeps its GUID and needs Oddities to exist

## [2.5.0] - 2026-12-27
- Reduced Duilius's archer, ballista, and catapult weapon range bonus from +1000% to +200% to make target selection more manageable

## [2.4.0] - 2026-12-27
- Made the auto-granted Materials Care Package reusable; each use grants 100 of each of the 13 Construction Materials

## [2.3.0] - 2026-12-27
- Renamed Gracchus Britannicus to Gracchia Flora and Gracchus Aegyptius to Gracchia Isidora; GUIDs and effects are unchanged
- Duilius: now works on any ship, with +40 archer, ballista and catapult offense, +900% hull, +200% self-repair, +1000% weapon range, +100 accuracy and no workforce upkeep; replaces +300 attack speed
- Boosted the positive diplomacy tendencies granted by Pax Amicitia research; war and feud penalties remain unchanged
- Fixed blank specialist portraits at 4K: icons are now also shipped under `data/ui/4k`

## [2.2.1] - 2026-12-26
- Replaced the base-game face icons with 12 original transparent PNG portraits; item and buff icons now use the mod's bundled assets
- Reduced Crassus production from +450% to +350%
- Raised level-1 warehouse and Granary loading slots to 6 from day one; upgrades have 8 and 12

## [2.2.0] - 2026-12-11
- Removed the last personal-range GUIDs (`2001000097/98` and `2001000100/01`, shipped in v1.0.4); every mod-owned GUID and text ID is inside the registered range `1500050000-1500059999`, and the release workflow now fails on any personal-range GUID
- Fixed the Aegyptus trader pools: Heron (`174416`) and Kandis (`174410`) now stock the specialists; the previously guessed pool GUIDs `153068` and `153070` matched no node
- Consolidated the Latium, Albion, and Aegyptus workforce specialists into Gaius, covering all 14 known residence assets and workforce GUIDs
- Retired Lucius and Agrippa from the item assets, trader pool, and Legacy Chest; the active roster is now 12 specialists with Marcellus
- Consolidated the five regional residence-stat specialists into universal Scipio; Gaius remains the universal workforce specialist
- Retired Julia, Cornelia, Cassius, Marius, and Appius; the active roster is now 7 specialists
- Added 50t of storage to each normal warehouse tier and every Granary tier, including all upgrade tiers and the embankment tiers
- Added Marcellus: -75% recruitment cost, +300% recruitment speed, +100% troop health/morale/movement, and +100 offense/defense/armor/shields/attack speed
- Added Gracchus Latinus, Britannicus, and Aegyptius: each gives the island it is equipped on every fertility and lode of its region at 100% (Latium 14, Albion 15, Aegyptus 15); the active roster is now 10 specialists at 990 Denarii. In-game behavior is unverified
- Split Gaius into three regional workforce specialists: Gaius (Latium), Lucius (Albion), and Agrippa (Aegyptus). Each supplies only its own region's workforces to that region's residences, and together they cover the same 14 residences and 14 workforces as before; the active roster is now 12 specialists at 1188 Denarii. Lucius and Agrippa use new GUIDs, and the retired GUIDs stay retired
- Separated production from warehouse effects: Tiberius is now +150% productivity and Crassus +450%, with no warehouse bonus. Fulvia is now the warehouse specialist, with +450% loading speed for warehouses, granaries, trading posts, and piers. The +250% production tier is retired
- Doubled the parallel loading slots (ramps) of every warehouse and Granary tier: level 1 from 2 to 4, level 2 from 4 to 8, level 3 from 6 to 12
- Fixed the storage bonus coverage: it now reaches the embankment warehouse upgrades and Granary tiers 1 to 3 (Granary level 1 could not be selected by the old patch and is now set explicitly)

## [2.1.0] - 2026-11-09
- Added a separately auto-granted, one-use Materials Care Package chest with 100 of each of the 13 Construction Materials
- Added a distinct trigger so existing saves can receive the new chest independently of the Legacy Chest trigger

## [2.0.0] - 2026-11-09
- Rebuilt the roster as 13 Gracchus specialists: two home tiers and one industry item per region, three production/warehouse tiers, and Duilius
- Set all specialist prices to 99 Denarii
- Replaced the global intensity option with fixed +100%, +250%, and +450% production variants, each with +150% loading speed
- Added Aegyptus residence and industry coverage and Aegyptus vendor stock
- Updated the Gracchi Legacy Chest to grant all 13 items
- Breaking change: retired standalone specialist assets were removed

## [1.2.4] - 2026-09-05
- Removed the F12 keybind for re-requesting the Gracchi Legacy Chest (didn't trigger in-game). The chest
  is now auto-granted once at game start only; missing specialists can still be bought from any trader

## [1.2.3] - 2026-08-29
- Fixed bug: Cassius was showing Lucius's description (copy-paste leftover) instead of his own
- Rewrote the 6 v1.2.0 specialist descriptions (Marius, Appius, Agrippa, Diocles, Maecenas, Varro) to
  match the rest of the roster's humor, grounded in real history instead of dry fact recitation
- Removed all em-dashes from specialist text (Tiberius, Lucius, Cassius)
- Removed dead text entries left over from the Sextus/Decimus retirement in v1.2.0

## [1.2.2] - 2026-08-29
- Gave Diocles an actual effect: +15 prestige, +10 happiness on residences in radius (was previously a
  flavor-only item with no buff, which felt bad for 69 Denarii)

## [1.2.1] - 2026-08-29
- Fixed missing names/descriptions for the 6 v1.2.0 specialists (Marius, Appius, Agrippa, Diocles,
  Maecenas, Varro) and the Gracchi Legacy Chest - texts_english.xml LineId entries were never added,
  so they displayed blank in-game

## [1.2.0] - 2026-08-29
- Added 6 new specialists: Marius (Legion Master, Troops), Appius (City Watch Captain, Citywatch),
  Agrippa (Harbor Master, Harbor), Diocles (Circus Champion, collectible), Maecenas (Treasury Advisor,
  Income), Varro (Scholar, Knowledge) - fills role gaps (Troops/Citywatch/Harbor/Racer/Income/Knowledge)
  not previously covered
- Added Gracchi Legacy Chest: auto-granted at game start, bundles all
  16 specialists plus a 75x starter kit of 7 core Roman building-material goods
- Retired Sextus and Decimus: found to be 100% redundant with Gaius/Cornelia (identical targets and
  workforce grants), a leftover copy-paste bug from initial development
- Total specialists: 16

## [1.1.0] - 2026-08-29
- Added `Options` support: new "Specialist Power" setting (100/50/25) scales all numeric specialist
  buffs (production, ship stats, attributes, maintenance) via `active-options.jsonc` - no separate
  balanced mod needed
- Documented trader/item mod conflict workarounds in README (LoadAfter, mod-loader.log)
- Verified modinfo.json and file structure against current Anno 117 modloader spec - no changes required

## [1.0.4] - 2025-12-20
- Reverted Income attribute from Scipio (did not display in-game)
- Updated release workflow for better mod.io compatibility
- Fixed workflow for proper folder structure in releases

## [1.0.3] - 2024-11-22
- Added Gracchus Crassus: Rich Benefactor (-50% residence maintenance within radius)
- Removed Gracchus Columella: effects were out of scope
- Fixed broken icons for Cassius, Duilius, and Decimus
- Fixed Crassus using MaintenanceUpgrade (income boost does not exist in Anno 117)
- Total specialists: 12
- Total cost: 828 Denarii

## [1.2.0] - 2024-11-22
- Added Gracchus Lucius: Patrician Workforce Master for Latium (adds Citizen & Patrician workforce to Tier 1 Latium residences)
- Added Gracchus Cassius: Patrician Workforce Master for Albion (adds Patrician workforce to Tier 1 Albion residences)
- Added Gracchus Sextus: Peasant Workforce Master for Latium (adds Peasant workforce to Tier 3 & 4 Latium buildings)
- Added Gracchus Decimus: Peasant Workforce Master for Albion (adds Peasant workforce to Tier 3 & 4 Albion buildings)
- Workforce specialists now region-specific to prevent cross-region conflicts
- Total specialists: 12

## [1.1.0] - 2024-11-20
- Added Gracchus Julia: Population Booster (+5 pop per residence, +5 happiness)
- Added Gracchus Columella: Harvest Master (-50% workforce, +50% field capacity, +50% transporter range, +10 happiness)
- Updated trader integration: all specialists now available from traders
- Added icons for all specialists
- Total specialists: 8

## [1.0.0] - 2024-11-19
- Initial public release
- 6 specialists: Tiberius, Gaius, Cornelia, Scipio, Fulvia, Duilius
- GUID range: 1500050000-1500059999

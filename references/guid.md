# GUID Catalog

This is the canonical index for this mod's GUIDs and the base-game GUIDs its ModOps target. Keep the XML comments beside each item/buff definition and target aligned with this catalog. `Site-listed` means the Anno 117 Tools index names the asset; it does not prove that a ModOp path still exists in the installed game build.

Mod-owned GUIDs and text IDs must stay inside `1500050000-1500059999` (registered to mrfixit in the community registry). The personal-use range `2001000000-2001009999` is not allowed in published files; the retired `2001000097/98` and `2001000100/01` below shipped in v1.0.4 and were removed.

## Aegyptus Farms and Agriculture

| Building | Aegyptus GUID | Kind | Fertility / module note | Evidence status |
|---|---:|---|---|---|
| Apiary | 152279 | Meadow producer | Catalog only; module path unverified | Site-listed Aegyptus variant |
| Barley Farm | 151993 | Arable field | Normal field target; floodplain variant targeted separately | Fertility ModOp applied; in-game limit unverified |
| Barley Farm, floodplain variant | 155404 | Arable field | Floodplain field target | Fertility ModOp applied; in-game limit unverified |
| Blue Lotus Plantation | 152107 | Plantation | Module-limit target | Fertility ModOp applied; in-game limit unverified |
| Date Farm | 152272 | Forest crop | Requires forest terrain; catalog only until module path is confirmed | Site-listed Aegyptus variant |
| House of Kamels | 152012 | Livestock | Catalog only; not a field-module target unless game data proves otherwise | Site-listed Aegyptus asset |
| Hemp Farm | 152144 | Arable field | Fertility ModOp sets module limit to 72 | Site-listed Aegyptus variant; loader/in-game check pending |
| Oat Farm | 152151 | Arable field | Normal field target; floodplain variant targeted separately | Fertility ModOp applied; in-game limit unverified |
| Oat Farm, floodplain variant | 155409 | Arable field | Floodplain field target | Fertility ModOp applied; in-game limit unverified |
| Olive Grower | 152153 | Plantation | `ModuleOwner/ModuleLimits/Main` target | Fertility ModOp applied; in-game limit unverified |
| Pomegranate Farm | 152145 | Plantation | `ModuleOwner/ModuleLimits/Main` target | Fertility ModOp applied; in-game limit unverified |
| Reed Gatherer | 151997 | Marsh gatherer | Fertility ModOp sets module limit to 100 | Site-listed Aegyptus variant; loader/in-game check pending |
| Sanga Cattle Farm | 152257 | Livestock | Catalog only; not a field-module target unless game data proves otherwise | Site-listed Aegyptus asset |
| Sesame Farm | 151994 | Arable field | Normal field target; floodplain variant targeted separately | Fertility ModOp applied; in-game limit unverified |
| Sesame Farm, floodplain variant | 155406 | Arable field | Floodplain field target | Fertility ModOp applied; in-game limit unverified |
| Hemp Farm, floodplain variant | 155408 | Arable field | Fertility ModOp sets module limit to 72 | Site-listed Aegyptus variant; loader/in-game check pending |
| Sheep Farm | 152256 | Livestock | Catalog only; not a field-module target unless game data proves otherwise | Site-listed; Aegyptus variant split from combined footer |
| Wheat Farm | 152143 | Arable field | Fertility ModOp sets module limit to 72 | Site-listed Aegyptus variant; loader/in-game check pending |
| Wheat Farm, floodplain variant | 155407 | Arable field | Fertility ModOp sets module limit to 72 | Site-listed Aegyptus variant; loader/in-game check pending |

Auroch Farm (`5847`) and Shell Gatherer (`8431`) are excluded from the Aegyptus-built list: the index says they are built in Albion, even where Aegyptus residents can unlock or staff them.

Super Fertility currently has 28 module-limit operations. Wheat Farm variants `2693` and `5972` are Latium targets; Aegyptus Wheat Farm `152143` and its floodplain variant `155407` are also targeted at 72. Other Aegyptus 72-limit targets are `151993`, `155404`, `152151`, `155409`, `151994`, `155406`, `152153`, `152145`, `152107`, `152144`, and `155408`; Aegyptus Reed Gatherer `151997` is set to 100. Verify the new Wheat Farm paths and caps in a fresh loader log and in game. Herb Garden `31764` was removed because its module-limit path was missing.

## Aegyptus Residents and Workforce

| Name | Residence GUID | Workforce GUID | Status |
|---|---:|---:|---|
| Thresher | 149684 | 149685 | Residence site-listed; workforce GUID is reference-listed, tier mapping provisional |
| Potter | 150584 | 150543 | Residence site-listed; workforce GUID is reference-listed, tier mapping provisional |
| Chanter | 150585 | 150544 | Residence site-listed; workforce GUID is reference-listed, tier mapping provisional |
| Scribe | 150586 | 150545 | Residence site-listed; workforce GUID is reference-listed, tier mapping provisional |
| Gymnasiarch | 150587 | 150546 | Residence site-listed; workforce GUID is reference-listed, tier mapping provisional |

The downloaded Praefectus Liberius XML contains the five workforce IDs but does not label their names. The current roster uses the IDs in tier bundles as a provisional crosswalk; confirm those names against extracted game assets before describing them as specific occupations.

Scipio is the single residence-stat specialist and targets all 14 residence assets. Gaius (Latium), Lucius (Albion), and Agrippa (Aegyptus) each supply their own region's workforce GUIDs to that region's residences; together they cover all 14 residences and all 14 workforce GUIDs exactly once.

The Aegyptus workforce names remain provisional pending extracted game-data confirmation.

## Other Residence Targets

| Region | Residence | GUID | Home tier group |
|---|---|---:|---|
| Latium | Libertus | 3087 | Lower |
| Latium | Plebeian | 3141 | Lower |
| Latium | Eques | 3142 | Higher |
| Latium | Patrician | 3145 | Higher |
| Albion | Wader | 6414 | Lower |
| Albion | Smith | 6471 | Lower |
| Albion | Mercator | 6475 | Lower |
| Albion | Alderman | 6472 | Higher |
| Albion | Noble | 6514 | Higher |

## Specialist Target Groups and Chest References

| Name | GUID | Use |
|---|---:|---|
| Production Buildings | 38370 | Global productivity and regional industry target group; site lists 143 buildings |
| Warehouses | 38564 | Asset pool of all 13 land warehouse GUIDs, every level and variant (verified in extracted game data); Fulvia target |
| Recruitment Building group | 53358 | Barracks, Equitum Campus, and Siege Workshop; reference/sample GUID, loader confirmation pending |
| Storage capacity targets | Land warehouses `3310`, `3311`, `3312`, `3313`, `7055`, `7056`, `7057`, `149842`, `149848`, `149849`, `182646`, `182647`, `182648`; Granary `152969`, `153059`, `153060` | +50t per instance via `WarehouseStorage/StorageMax`; Granary level 1 holds no node and is set to 150 explicitly; see Warehouse Storage and Ramps |
| Egyptian Granaries | 160476 | Asset pool of Granary `152969`, `153059`, `153060`; Fulvia target |
| Piers | 31666 | Asset pool of Harbor Pier `31608`, `31611`, `179570`; Fulvia target |
| Trading Posts | 37202 | Asset pool of the Roman `184413`, Roman Celtic `184412` and Egyptian `159313` kontor pools, including Aegyptus river posts; Fulvia target |
| All Buildings in Aegyptus | 151971 | Catalog only; do not use as a production-only target |
| All Aegyptus Province Residences | 152041 | Catalog group from the site; verify before using as a ModOp target |
| Add-next-sibling base asset | 41350 | Base asset anchor used to create mod-owned assets |
| Roman trader reward pools | 43018, 43021, 43019, 43020 | Specialist trader integration |
| Aegyptus trader reward pools | 174416 (Heron), 174410 (Kandis) | Each trader's `OfferedItems` pool in the game data; specialist trader integration; in-game confirmation pending |
| Trader item-slot assets | 32777, 27124, 32778, 27079, 153067, 153069 | Specialist vendor slot ModOp |
| Gracchi Legacy Chest | 1500050050 | Mod-owned; grants the specialist roster and starter goods |
| Gracchi Legacy Chest text | 1500059936 | Mod-owned chest label LineId/OasisId |
| Auto-grant trigger | 1500050052 | Mod-owned start trigger; grants chest `1500050050` |
| Gracchi Materials Care Package | 1500050053 | Mod-owned one-use chest; grants 100 of each of 13 Construction Materials |
| Materials Care Package text | 1500059940, 1500059941 | Mod-owned name and description LineId/OasisId values |
| Materials Care Package trigger | 1500050054 | Separate mod-owned start trigger; grants chest `1500050053` |

Aegyptus river-post assets in the Trading Posts group:

| Building | GUID |
|---|---:|
| Riverside Trading Post | 149683 |
| Improved River Post | 150642 |
| Grand River Post | 150645 |

Epistrategos Heron is seller GUID `153067` and Kandis of Kashta is seller GUID `153069`; their `OfferedItems` reward pools are `174416` and `174410`. The earlier guesses `153068` (another Aegyptus trader participant), `153070` (the Thresher character), and the Port of Naukratis building `153121` hold no `RewardPool/ItemsPool` node and are not targeted. Confirm Aegyptus stock in game.

Construction Material goods granted by the Materials Care Package, 100 each: Timber `2174`, Tiles `2176`, Concrete `2178`, Marble `2179`, Mosaics `2152`, Rope `2171`, Sails `2172`, Weapons `2173`, Armour `13810`, Wattle & Daub `2169`, Granite `31709`, Mud Bricks `151704`, and Limestone Bricks `151705`. The Legacy Chest's existing starter kit remains at 75 each of Timber, Tiles, Concrete, Marble, Mosaics, Wattle & Daub, and Granite.

## Active Gracchus Roster GUIDs

All active item display names use the `Gracchus` prefix. `Name LineId` is the item's displayed name; `Description LineId` is the buff GUID, except for the fertility specialists, which have dedicated description LineIds; `Buff-name LineId` is the active buff label.

| Role | Display name | Item GUID | Buff GUID | Name LineId | Description LineId | Buff-name LineId |
|---|---|---:|---:|---:|---:|---:|
| Production +150% | Gracchus Tiberius | 1500050001 | 1500050002 | 1500059900 | 1500050002 | 1500059901 |
| Latium residence workforce | Gracchus Gaius | 1500050004 | 1500050005 | 1500059902 | 1500050005 | 1500059903 |
| Albion residence workforce | Gracchus Lucius | 1500050120 | 1500050121 | 1500059959 | 1500050121 | 1500059960 |
| Aegyptus residence workforce | Gracchus Agrippa | 1500050122 | 1500050123 | 1500059961 | 1500050123 | 1500059962 |
| Army recruitment and combat | Gracchus Marcellus | 1500050055 | 1500050056 | 1500059932 | 1500050056 | 1500059933 |
| All-residence population/stats | Gracchus Scipio | 1500050010 | 1500050011 | 1500059906 | 1500050011 | 1500059907 |
| Warehouse loading speed +450% | Gracchus Fulvia | 1500050013 | 1500050014 | 1500059908 | 1500050014 | 1500059909 |
| Ship captain | Gracchus Duilius | 1500050016 | 1500050017 | 1500059910 | 1500050017 | 1500059911 |
| Production +450% | Gracchus Crassus | 1500050031 | 1500050032 | 1500059924 | 1500050032 | 1500059925 |
| Latium fertility | Gracchus Latinus | 1500050060 | 1500050061 to 1500050074 | 1500059950 | 1500059951 | 1500059952 |
| Albion fertility | Gracchus Britannicus | 1500050080 | 1500050081 to 1500050095 | 1500059953 | 1500059954 | 1500059955 |
| Aegyptus fertility | Gracchus Aegyptius | 1500050100 | 1500050101 to 1500050115 | 1500059956 | 1500059957 | 1500059958 |

Retired specialist assets: Diocles item/buff `1500050043/1500050044`; Maecenas `1500050046/1500050047`; Varro `1500050048/1500050049`; Columella `2001000100/2001000101`; Lucius `1500050019/1500050020`; Agrippa `1500050040/1500050041`; Cornelia `1500050007/1500050008`; Julia `2001000097/2001000098`; Cassius `1500050025/1500050026`; Marius `1500050034/1500050035`; Appius `1500050037/1500050038`. Do not reuse retired GUIDs for a different specialist. Lucius and Agrippa are active again as regional workforce specialists with new GUIDs; their retired GUIDs (the old production-building workforce items) stay retired.

## Warehouse Storage and Ramps

Storage and ramps are always-on ModOps, because a specialist buff can change loading speed, a storage percentage and overflow risk, but not the ramp count (`LogisticNode/QueueConfiguration/ProcessingQueueParallelCount`). Game values were read from the game's `config.rda`. Level 1 assets hold no ramp node and inherit 2 from the Warehouse template; land warehouses hold `StorageMax` 0, and Granary level 1 holds none and inherits 100. Ramps are doubled at every level, so the gain grows with the level.

| GUID | Asset | Level | Ramps, game to mod | Storage in tons, game to mod |
| --- | --- | ---: | --- | --- |
| 3310 | Warehouse Roman 01 | 1 | 2 to 4 | 0 to 50 |
| 3311 | Warehouse Roman 02 | 2 | 4 to 8 | 0 to 50 |
| 3312 | Warehouse Roman 03 | 3 | 6 to 12 | 0 to 50 |
| 3313 | Warehouse Roman 04 (deprecated name) | 3 | 6 to 12 | 0 to 50 |
| 7055 | Warehouse Roman Celtic 01 | 1 | 2 to 4 | 0 to 50 |
| 7056 | Warehouse Roman Celtic 02 | 2 | 4 to 8 | 0 to 50 |
| 7057 | Warehouse Roman Celtic 03 | 3 | 6 to 12 | 0 to 50 |
| 149842 | Warehouse Greco Roman 01 | 1 | 2 to 4 | 0 to 50 |
| 149848 | Warehouse Greco Roman 02 | 2 | 4 to 8 | 0 to 50 |
| 149849 | Warehouse Greco Roman 03 | 3 | 6 to 12 | 0 to 50 |
| 182646 | Warehouse Greco Roman Embankment 01 | 1 | 2 to 4 | 0 to 50 |
| 182647 | Warehouse Greco Roman Embankment 02 | 2 | 4 to 8 | 0 to 50 |
| 182648 | Warehouse Greco Roman Embankment 03 | 3 | 6 to 12 | 0 to 50 |
| 152969 | Granary Egyptian 01 | 1 | 2 to 4 | 100 to 150 |
| 153059 | Granary Egyptian 02 | 2 | 4 to 8 | 200 to 250 |
| 153060 | Granary Egyptian 03 | 3 | 6 to 12 | 300 to 350 |

Harbor warehouses (trading posts) and piers have their own ramp and pier values and are not changed. Fulvia raises their loading speed through buff targets only.

## Regional Workforce Specialists

Each specialist is an `ItemWithBoost` item with `Radius` scope. Its buff adds the region's workforce GUIDs through `BuildingUpgrade/AdditionalWorkforces`, and it targets only that region's residences. Together the three cover each of the 14 residence assets and 14 workforce GUIDs exactly once.

| Specialist | Region | Residence targets | Workforce GUIDs |
| --- | --- | --- | --- |
| Gracchus Gaius | Latium | 3087, 3141, 3142, 3145 | 2181, 2184, 2185, 2186 |
| Gracchus Lucius | Albion | 6414, 6471, 6472, 6475, 6514 | 2192, 2196, 2197, 2198, 2199 |
| Gracchus Agrippa | Aegyptus | 149684, 150584, 150585, 150586, 150587 | 149685, 150543, 150544, 150545, 150546 |

Aegyptus workforce names and tiers remain provisional (see Aegyptus Residents and Workforce). Evidence status: structure validated offline; the previous all-region Gaius used the same mechanism, so in-game behavior per region is expected to match but is not re-verified.

## Regional Fertility Specialists

Each specialist is an `ObjectsInArea` item (island only). Every buff adds one fertility through `FactoryUpgrade/AddedFertility`; omitting `FertilityPercent` gives the full 100%. The item applies all of its buffs to all of its target buildings, so one island receives the whole regional set. Definitions live in `data/base/config/export/fertility.include.xml`.

Fertility and building GUID pairs were cross-checked against the published The Perfect Fertilities Pack (mod.io 5489605). Evidence status: structure and pairings validated offline; in-game behavior of `ObjectsInArea` with `AddedFertility`, and of many `AddedFertility` buffs stacking on one building, is unverified.

| Fertility | Fertility GUID | Latinus (Latium): buff, buildings | Britannicus (Albion): buff, buildings | Aegyptius (Aegyptus): buff, buildings |
| --- | ---: | --- | --- | --- |
| Flax | 2202 | 1500050061: 2669 | 1500050081: 5971 | 1500050101: 152142, 155405 |
| Grapes | 2205 | 1500050062: 2694, 23723 | none | 1500050102: 152141 |
| Mackerel | 2206 | 1500050063: 2956 | none | none |
| Oysters | 2208 | 1500050064: 8586 | none | none |
| Lavender | 2209 | 1500050065: 2698 | none | 1500050103: 152152 |
| Olives | 2210 | 1500050066: 2699 | none | 1500050104: 152153 |
| Ponies | 2211 | none | 1500050082: 5975 | none |
| Barley | 2212 | none | 1500050083: 2799 | 1500050105: 151993, 155404 |
| Herbs | 2214 | none | 1500050084: 31764 | none |
| Dye Plants | 2217 | none | 1500050085: 2800 | none |
| Saltwort | 2218 | none | 1500050086: 2796 | none |
| Small Birds | 2219 | none | 1500050087: 5851 | none |
| Iron Ore | 4049 | 1500050067: 2918, 5982 | 1500050088: 5982 | 1500050106: 152243 |
| Murex Snails | 4051 | 1500050068: 8580 | none | none |
| Sandarac | 4052 | 1500050069: 8579 | none | none |
| Minerals | 4053 | 1500050070: 2920 | none | 1500050107: 152247 |
| Marble | 4062 | 1500050071: 2954 | none | none |
| Copper Ore | 4063 | none | 1500050089: 5290 | 1500050108: 152006 |
| Tin Ore | 4064 | none | 1500050090: 5291 | 1500050109: 152005 |
| Granite | 4066 | none | 1500050091: 5295 | 1500050110: 152007 |
| Beavers | 4082 | none | 1500050092: 31759 | none |
| Sea Shells | 8432 | none | 1500050093: 8431 | none |
| Silver Ore | 8487 | none | 1500050094: 5980 | none |
| Sturgeon | 8577 | 1500050072: 2971 | none | none |
| Gold Ore (Latium) | 32027 | 1500050073: 31753, 50280 | none | none |
| Resin | 51212 | 1500050074: 31752, 31761 | 1500050095: 31761 | none |
| Sesame | 149818 | none | none | 1500050111: 151994, 155406 |
| Blue Lotus | 149819 | none | none | 1500050112: 152107 |
| Hippos | 149820 | none | none | 1500050113: 152000 |
| Pomegranates | 150477 | none | none | 1500050114: 152145 |
| Gold Ore (Aegyptus) | 150506 | none | none | 1500050115: 152204, 152249 |

Buildings `5982` (Iron Ore) and `31761` (Resin) are shared by Latium and Albion and appear in both lists. Aegyptus gold has its own fertility GUID `150506`. Do not use fertility GUIDs `1999100001` or `1999100538`; they belong to another mod's compatibility layer.

## External Super Specialists GUID Reference

Extracted from `[Specialists] super-specialists [gz2k2]`, `ModID` `gz2k2-super-specialists-mod`, version `2.3.0`. These GUIDs belong to the external mod and are reference-only; do not reuse them for this mod's assets.

| Specialist | Item GUID | Buff GUID | Description GUID |
| --- | ---: | ---: | ---: |
| Praefectus Adriana (Troops) | 2144000003 | 2144000004 | 2144000005 |
| Praefectus Antonius (Defense) | 2144000006 | 2144000007 | 2144000008 |
| Praefectus Aurelia (Ship Combat) | 2144000009 | 2144000010 | 2144000011 |
| Praefectus Aurora (Ship Logistics) | 2144000027 | 2144000028 | 2144000029 |
| Praefectus Caius (Citywatch) | 2144000012 | 2144000013 | 2144000014 |
| Praefectus Juno (Harbor) | 2144000015 | 2144000016 | 2144000017 |
| Praefectus Laetitia (City) | 2144000018 | 2144000019 | 2144000020 |
| Praefectus Liberius (Production) | 2144000021 | 2144000022 | 2144000023 |
| Praefectus Lucius (Production) | 2144000024 | 2144000025 | 2144000026 |
| Praefectus Maximilian (Racer) | 2144000030 | 2144000031 | 2144000032 |

| Other external asset | GUID |
| --- | ---: |
| Praefectus All Specialists Chest Account | 2144000000 |
| Praefectus All Specialists Chest Trader | 2144000001 |
| Keybind trigger | 2144000002 |
| Unlock-from-start trigger | 2144000100 |

## GUID Maintenance

- Add a short XML comment beside every mod-owned item/buff definition with its Gracchus name and item/buff/text GUIDs.
- Label each base-game target GUID by name in a nearby XML comment; keep the Aegyptus farm/residence target names aligned with the tables above.
- Add new GUIDs here before using them. Remove active status when a GUID is retired; never silently repurpose one.
- Run a duplicate-GUID/catalog parity check after roster edits and verify every target with a fresh Anno 117 3.0 loader log.

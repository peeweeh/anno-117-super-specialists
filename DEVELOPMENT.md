# Development Guide - Super Specialists

> **📚 Developer Documentation:** This is the comprehensive development guide. For user-facing information, see [README.md](README.md).

Complete technical documentation for modders and contributors who want to understand, modify, or extend this mod.

## Table of Contents
- [Quick Reference](#quick-reference)
- [Mod.io Packaging](#modio-packaging)
- [Current Specialists](#current-specialists)
- [Creating New Specialists](#creating-new-specialists---detailed-guide)
- [Technical Reference](#technical-reference-from-prd)

---

## Quick Reference

### Release Checklist (maintainers)
1) Bump `Version` in modinfo.json; update README badge + Latest Release summary.
2) Ensure README stats/effects match `data/base/config/export/assets.xml` and localization.
3) Update changelog in CHANGELOG.md; keep README to short highlights + link.
4) Refresh mod.io block (summary, stats, changelog snippet, File to Upload `super-specialists-v<version>.zip`); the description HTML lives in `modio.html`.
5) GUID check: no `2001000000-2001009999` in `data/` or `modinfo.json` (the release workflow fails on it).
6) Package: the `v*.*.*` tag builds the folder-wrapped zip in CI; for a local build use the [Quick Command](#quick-command).
7) git status -> commit "Release <version>" -> tag `v<version>` -> push and push tags.

### Naming Convention
All specialists use **lastname firstname** format (e.g., "Gracchus Tiberius") to maintain thematic consistency with Roman history.

### Specialist Portrait Assets
All 12 specialists use original transparent 256x256 RGBA PNG portraits stored in `data/ui/fhd/base/icon_content/items_specialist/gracchi/`. Item and buff `IconFilename` values point to these bundled files.

### GUID Range
Every mod-owned GUID and text ID stays inside `1500050000-1500059999`, registered to mrfixit in the [community GUID registry](https://github.com/anno-mods/GuidRanges/blob/main/117/guids.md). Never use the registry's personal-use range `2001000000-2001009999` in anything published; mod.io reviewers flag it. Check [references/guid.md](references/guid.md) before allocating IDs.

## Installation
1. Locate your Anno 117 mods folder (typically in game installation directory)
2. Copy the entire `super-specialists` folder into the mods directory
3. Launch Anno 117: Pax Romana
4. Enable the mod in the in-game Mod Manager (if available)
5. Visit any trader and check the Specialists tab

## Mod.io Packaging

### Quick Command
When ready to package for mod.io upload, run:
```bash
root=$PWD
version=$(jq -r '.Version' modinfo.json)
staging=$(mktemp -d)
mkdir -p "$staging/super-specialists"
cp -r modinfo.json data/ README.md LICENSE "$staging/super-specialists/"
(cd "$staging" && zip -r "$root/super-specialists-v$version.zip" super-specialists)
rm -rf "$staging"
```

### Versioning Structure
Follow semantic versioning (MAJOR.MINOR.PATCH):

- **MAJOR** (1.x.x): Breaking changes, incompatible with saves, major rework
- **MINOR** (x.1.x): New specialists, new features, backward compatible
- **PATCH** (x.x.1): Bug fixes, balance tweaks, text corrections

**Examples:**
- `1.0.0` → `1.1.0`: Added new specialist (Gracchus Duilius)
- `1.1.0` → `1.1.1`: Fixed incorrect buff value
- `1.1.1` → `2.0.0`: Completely reworked all specialists (breaking)

**Before packaging:**
1. Update `Version` in `modinfo.json`
2. Add entry to "Version History" section below
3. Test in-game with updated version
4. Run packaging command
5. Upload to mod.io

**What gets packaged:**
- ✅ `modinfo.json` (mod metadata)
- ✅ `data/` (all mod files)
- ✅ `README.md` (documentation)

**What gets excluded:**
- ❌ `.git/`, `.github/`, `.vscode/` (dev files)
- ❌ `plans/`, `references/`, `scripts/` (internal docs)
- ❌ `references/guid.md` (development-only GUID catalog)
- ❌ `*.zip` files (previous builds)

## Current Specialists

All 12 active items use Gracchus names. Each costs 99 Denarii and appears in the trader pool and Legacy Chest.

| Specialist | Role | Fixed Effect |
|------------|------|--------------|
| Gracchus Tiberius | Production tier 1 | +150% productivity |
| Gracchus Fulvia | Warehouse speed | +450% loading speed on warehouses, granaries, trading posts, and piers |
| Gracchus Crassus | Production tier 2 | +350% productivity |
| Gracchus Scipio | All residences | +5 population, +15 happiness, +10 to five other attributes |
| Gracchus Gaius | Latium workforce | Adds all Latium workforce tiers to Latium residences in radius |
| Gracchus Lucius | Albion workforce | Adds all Albion workforce tiers to Albion residences in radius |
| Gracchus Agrippa | Aegyptus workforce | Adds all Aegyptus workforce tiers to Aegyptus residences in radius |
| Gracchus Marcellus | Recruitment buildings | -75% recruitment cost, +300% recruitment speed, and broad unit upgrades |
| Gracchus Duilius | Ship captain | Any ship (asset pool 38995); buffed hull, offense and range |
| Gracchus Latinus | Latium fertility | All 14 Latium fertilities and lodes on the island |
| Gracchus Britannicus | Albion fertility | All 15 Albion fertilities and lodes on the island |
| Gracchus Aegyptius | Aegyptus fertility | All 15 Aegyptus fertilities and lodes on the island |

See [references/guid.md](references/guid.md) for active GUIDs and target groups.

### Regional Fertility Specialists

- **Files**: items and buffs live in `data/base/config/export/fertility.include.xml`, pulled in by an `<Include>` line in `assets.xml`; texts are in `texts_english.xml`.
- **Mechanism**: a `BuildingBuff` with `FactoryUpgrade/AddedFertility` holds one fertility GUID; omitting `FertilityPercent` gives 100%. Each item lists one buff per fertility and targets every fertility building of its region with `ObjectsInArea` (island only).
- **Adding a fertility**: add a buff, append its GUID to the item's `Buffs`, append the building GUIDs to `Targets`, and update the table in [references/guid.md](references/guid.md).
- **Unverified in game**: `ObjectsInArea` with `AddedFertility`, and many `AddedFertility` buffs stacking on one building. If a building honors only one of its buffs, fall back to one item per fertility group.

### Warehouse Specialist, Storage and Ramps

- **Fulvia**: a `BuildingBuff` with `WarehouseUpgrade/AdditionalLoadingSpeedInPercent` +450, targeting the asset pools 38564 (all 13 land warehouses), 160476 (the 3 Egyptian granaries), 37202 (trading posts) and 31666 (piers). The base game's own Mercury unload effect targets the same kinds of pools.
- **Always on, not specialist-gated**: a buff can only change loading speed, a storage percentage and overflow risk. The ramp count (`LogisticNode/QueueConfiguration/ProcessingQueueParallelCount`) has no buff, so ModOps set level 1 assets to 6 loading slots (from the template's 2), level 2 to 8, and level 3 to 12.
- **Storage**: `Merge` on `StorageMax` only selects assets that already hold the node. Granary level 1 holds none and inherits 100 from the template, so it is set to 150 by a separate ModOp.
- **Source of the values**: read from the game's `config.rda` with `RdaConsole extract` (bundled with the Anno Modding Tools extension); see the table in [references/guid.md](references/guid.md).

### Historical Context
- **Tiberius Gracchus** (163-133 BC): Roman tribune who championed land reform for the common people
- **Gaius Gracchus** (154-121 BC): Younger brother who continued reform efforts with grain subsidies and colonies
- **Cornelia Africana** (c. 190-100 BC): Mother of the Gracchi, celebrated for her wisdom and influence in Roman society
- **Scipio Africanus** (c. 236-183 BC): Grandfather of the Gracchi, legendary general who defeated Hannibal at Zama
- **Fulvia** (c. 83-40 BC): Powerful Roman woman known for her political influence and administrative abilities
- **Gaius Duilius** (c. 260 BC): First Roman admiral to win a major naval victory at the Battle of Mylae

## How to Use
1. Visit any trader ship or harbor
2. Navigate to the Specialists tab
3. Purchase your desired specialist(s)
4. Slot the specialist into your Guild House or appropriate building
5. Effects apply to buildings within the specialist's radius or globally (depending on specialist)

## Balance Notes
- **Intentionally Overpowered**: Designed for late-game players
- **Radius Limited**: Effects only apply within Villa/Officium influence radius
- **Affordable**: Easy to acquire for testing

## Guide to Creating Great Specialists

Based on our development experience, here's how to create effective and fun specialists:

### 1. **Structure Requirements**
- **Template**: Use `ItemWithBoost` for the specialist item
- **GUID Assignment**: Use free GUIDs from `1500050000-1500059999` (see [references/guid.md](references/guid.md))
- **OasisId Separation**: Use **3 separate OasisIds** for:
  - Item name (Text > OasisId)
  - Item description (InfoDescription)
  - Buff effect name (Buff Text > OasisId)

### 2. **Text Localization**
- **Item Name**: Lastname Firstname format (e.g., "Gracchus Tiberius")
- **Description**: Thematic, historically-inspired flavor text (e.g., "The People's Tribune")
- **Effect Name**: Short and clear (e.g., "900% Productivity Boost")
- **File**: Add to `texts_english.xml` with matching LineIds

### 3. **Buff Design**
- **Template**: `BuildingBuff` for most, `ShipBuffTemplate` for naval
- **Targets**: Use GUID pools (e.g., 38370 for all production buildings)
- **Enhancements**: Add `AdditionalWorkforces` for diversity
- **Conditional**: Use `<Need><Template>Profile_3rdParty_PatronX</Template></Need>` for patron-specific specialists

### 4. **Item Properties**
- **Rarity**: Legendary for premium feel
- **Allocation**: GuildHouse
- **Niche**: "Specialist" or specific type
- **Locked/Hide**: Set appropriately
- **Icon**: Choose from extracted list using the PowerShell script

### 5. **Trader Integration**
- Roman trader pools: `43018,43021,43019,43020`
- Aegyptus trader pools: Heron `174416`, Kandis `174410` (each trader's `OfferedItems` pool; in-game check pending)
- Path: `/Values/RewardPool/ItemsPool`

### 6. **Testing Tips**
- Start simple: Focus on one buff type
- Use PowerShell scripts for icon extraction
- Test loading and in-game display
- Ensure OasisIds match localization

### 7. **Expansion Ideas**
- Pop culture themes for fun naming
- Patron conditions for variety
- Stacking effects for power players
- Different rarities for progression

## File Structure
```
super-specialists/
├── .gitignore           # Git ignore rules
├── modinfo.json         # Mod metadata
├── prd.md              # Product requirements document
├── README.md           # This file
├── data/
│   ├── base/
│   │   └── config/
│   │       ├── export/
│   │       │   ├── assets.xml      # Specialist definitions
│   │       │   └── fertility.include.xml # Regional fertility specialists
│   │       └── gui/
│   │           └── texts_english.xml # English localization
│   └── graphics/       # (Reserved for custom graphics)
├── references/         # Reference files and documentation
│   ├── extracted_specialist_icons.txt
│   ├── guid.md
│   ├── making-new-specialists.md
│   └── traders.xml
├── real-specialists/   # Original specialist XML for reference
└── scripts/           # PowerShell helper scripts
    └── extract_specialist_icons.ps1
```

## Modification Guide

### Adding New Specialists
Each specialist requires two assets:
1. **Item Asset**: What you purchase and slot (GUID: odd numbers)
2. **Buff Asset**: The actual effects (GUID: even numbers)

**Naming Convention:** Use lastname firstname format (e.g., "Gracchus [Name]") to maintain consistency.

Template:
```xml
<!-- ITEM ASSET -->
<ModOp Type="addNextSibling" GUID="51885">
  <Asset>
    <Template>ItemTemplate</Template>
    <Values>
      <Standard>
        <GUID>[ITEM_GUID]</GUID>
        <Name>[LASTNAME FIRSTNAME]</Name>
        <IconFilename>[ICON_PATH]</IconFilename>
        <InfoDescription>[BUFF_GUID]</InfoDescription>
      </Standard>
      <Effect>
        <EffectScope>Radius</EffectScope>
        <Buffs><Item><GUID>[BUFF_GUID]</GUID></Item></Buffs>
        <Targets>
          <Item><Template>[TARGET_TEMPLATE]</Template></Item>
        </Targets>
      </Effect>
      <Item>
        <Rarity>[EPIC/LEGENDARY]</Rarity>
        <TradePrice>[PRICE]</TradePrice>
      </Item>
    </Values>
  </Asset>
</ModOp>

<!-- BUFF ASSET -->
<ModOp Type="addNextSibling" GUID="51886">
  <Asset>
    <Template>BuildingBuffTemplate</Template>
    <Values>
      <Standard>
        <GUID>[BUFF_GUID]</GUID>
        <Name>[NAME] Buff</Name>
      </Standard>
      <[UpgradeType]>
        <[EffectType]>
          <Value>[VALUE]</Value>
          <Percental>[0_OR_1]</Percental>
        </[EffectType]>
      </[UpgradeType]>
    </Values>
  </Asset>
</ModOp>
```

### Common Upgrade Types
- `FactoryUpgrade`: Production buildings
- `ResidenceUpgrade`: Housing
- `VehicleUpgrade`: Ships
- `BuildingUpgrade`: Construction
- `AttackUpgrade`: Military
- `ResearchUpgrade`: Science
- `WarehouseUpgrade`: Trade
- `MaintenanceUpgrade`: Costs

### Target Templates
- `FarmBuilding`: Farms
- `FactoryBuilding7`: All production
- `WorkshopBuilding`: Workshops
- `ResidenceBuilding7`: Residences
- `NavalUnit`: Ships
- `MilitaryBuilding`: Military structures
- `ResearchBuilding`: Labs
- `Warehouse`: Storage
- `Harbor`: Ports
- `All`: Everything

### Effect Values
- **Percental="1"**: Percentage bonus (400 = +400%)
- **Percental="0"**: Absolute bonus (2.0 = +2.0 happiness)
- **Negative values**: Reductions (-50 = -50%)

## Troubleshooting
- **Specialists not appearing**: Refresh trader inventory, check mod is active
- **Effects not working**: Ensure buildings are within Villa radius, verify buff icons appear
- **Game crashes**: Disable mod, check for GUID conflicts
- **Icons missing**: Verify icon paths exist in game files

## Compatibility
- Works with existing saves
- Compatible with most other mods
- May conflict with other specialist mods using similar GUIDs

## Credits
The roster's custom portraits are original AI-generated artwork, bundled as transparent PNGs.

## Development
- **Repository**: Ready for version control with .gitignore
- **Scripts**: PowerShell scripts available for icon extraction
- **Documentation**: Comprehensive reference files in `/references/`

## Version History
- **v1.1.0**: Added Gracchus Scipio (residence buffs) and Gracchus Marcus (warehouse speed) - 5 specialists total
- **v1.0.0**: Renamed to Gracchi family (Tiberius, Gaius, Cornelia) with semi-realistic icons - ready for public release
- **v0.3.0**: Three working specialists with production and workforce buffs
- **v0.2.0**: Added workforce specialists with proper ItemWithBoost structure
- **v0.1.0**: Initial release with production specialist

## Contributing
Feel free to fork and extend this mod! This README contains comprehensive guidance for creating new specialists.

⚠️ **CRITICAL:** Before creating new specialists, read `/plans/SYNTAX-REFERENCE.md` to avoid common XML errors that break the mod.
---

## Creating New Specialists - Detailed Guide

### Working Examples in This Mod

#### 1. Gracchus Tiberius and Crassus - Production Masters
- **GUIDs:** Tiberius item 1500050001, buff 1500050002; Crassus item 1500050031, buff 1500050032 (text IDs in [references/guid.md](references/guid.md))
- **Effect:** +150% (Tiberius) or +350% (Crassus) productivity
- **Template:** Item
- **Scope:** ObjectsInArea (island-wide)
- **Targets:** 38370 (All Production Buildings)
- **Icon:** icon_3d_roman_male_041.png (Tiberius), icon_3d_roman_male_006.png (Crassus)

#### 2. Gracchus Gaius, Lucius, Agrippa - Regional Workforce Masters
- **GUIDs:** Gaius item 1500050004, buff 1500050005; Lucius item 1500050120, buff 1500050121; Agrippa item 1500050122, buff 1500050123 (text IDs in [references/guid.md](references/guid.md))
- **Effect:** Each adds its region's workforce types (Latium 4, Albion 5, Aegyptus 5) to that region's residences in radius
- **Template:** ItemWithBoost
- **Scope:** Radius
- **Targets:** The region's residence assets (Latium 4, Albion 5, Aegyptus 5); together they cover all 14 once
- **Icon:** icon_3d_roman_male_027.png

#### 3. Gracchus Scipio - Residence Master
- **GUIDs:** item 1500050010, buff 1500050011
- **Effect:** +5 population, +15 happiness, +10 to five other attributes
- **Template:** ItemWithBoost
- **Scope:** Radius
- **Targets:** All 14 residence assets (list in [references/guid.md](references/guid.md))
- **Icon:** icon_3d_roman_male_055.png

#### 4. Gracchus Fulvia - Warehouse Master
- **GUIDs:** item 1500050013, buff 1500050014
- **Effect:** +450% loading speed
- **Template:** Item
- **Scope:** ObjectsInArea (island-wide)
- **Targets:** 38564 (land warehouses), 160476 (Egyptian granaries), 37202 (trading posts), 31666 (piers)
- **Icon:** icon_3d_roman_female_028.png

### Real Game Specialists Reference

Check `/real-specialists/` folder for base game examples:

- **agriculture.xml** - Farms/plantations specialist with patron condition (Ceres)
- **dorian.xml** - Cooper/Cookhouse specialist with health condition
- **livia.xml** - Dresser/Artisan specialist with prestige condition
- **tarragon.xml** - Fishery/Pasture specialist with happiness condition

### GUID Structure (Critical!)

Each specialist needs **3 consecutive GUIDs**:
- **X** - Item/specialist name (used in Item's `<GUID>` and `<OasisId>`)
- **X+1** - Buff GUID (used in Item's `<InfoDescription>` and Buff's `<GUID>`)
- **X+2** - Buff display text (used in Buff's Text `<OasisId>`)

**Next available:** Check [references/guid.md](references/guid.md); do not infer availability from numeric order.

**Safe range:** Use only a range confirmed in the community registry and recorded in `references/guid.md`.

### Step-by-Step: Create New Specialist

#### Step 1: Choose GUIDs and Icon

Pick a reserved three-GUID block recorded in `references/guid.md`.
Add a 256x256 transparent PNG portrait under `data/ui/fhd/base/icon_content/items_specialist/gracchi/`.

#### Step 2: Add Item to assets.xml

Copy Gracchus Gaius or Gracchus Tiberius item structure. Key sections:

**Standard:**
```xml
<Standard>
  <GUID>YOUR_GUID_X</GUID>
  <Name>Gracchus YourName</Name>
  <IconFilename>data/ui/fhd/base/icon_content/items_specialist/gracchi/gracchus_yourname.png</IconFilename>
  <InfoDescription>YOUR_GUID_X+1</InfoDescription>
</Standard>
```

**Text (for ItemWithBoost):**
```xml
<Text>
  <LocaText>
    <English>
      <Text>Specialist</Text>
      <Status>Exported</Status>
      <ExportCount>1</ExportCount>
    </English>
  </LocaText>
  <OasisId>YOUR_GUID_X</OasisId>
</Text>
```

**Effect:**
```xml
<Effect>
  <EffectScope>Radius</EffectScope>
  <Buffs>
    <Item><GUID>YOUR_GUID_X+1</GUID></Item>
  </Buffs>
  <Targets>
    <Item><GUID>TARGET_BUILDING_GUID</GUID></Item>
  </Targets>
</Effect>
```

**Item properties:**
```xml
<Item>
  <MaxStackSize>20</MaxStackSize>
  <Rarity>Legendary</Rarity>
  <ItemType>Specialist</ItemType>
  <Allocation>GuildHouse</Allocation>
  <TradePrice>69</TradePrice>
  <TradePriceOnlineCurrency>69</TradePriceOnlineCurrency>
  <Niche>Civic</Niche>
</Item>
```

**ItemWithBoost (if using ItemWithBoost template):**
```xml
<ItemWithBoost>
  <BoostBuffs>
    <Item><GUID>YOUR_GUID_X+1</GUID></Item>
  </BoostBuffs>
  <BoostHint>-6903508852426753616</BoostHint>
</ItemWithBoost>
```

#### Step 3: Add Buff to assets.xml

```xml
<ModOp Type="addNextSibling" GUID="41350">
  <Asset>
    <Template>BuildingBuff</Template>
    <Values>
      <Standard>
        <GUID>YOUR_GUID_X+1</GUID>
        <Name>Gracchus YourName Buff</Name>
      </Standard>
      <Buff>
        <SourceCategory>Item</SourceCategory>
      </Buff>
      <Text>
        <OasisId>YOUR_GUID_X+2</OasisId>
      </Text>
      <BuildingUpgrade>
        <!-- Your buff effects here -->
      </BuildingUpgrade>
    </Values>
  </Asset>
</ModOp>
```

#### Step 4: Add Texts to texts_english.xml

```xml
<ModOp Add="/TextExport/Texts">
  <Text>
    <Text>Gracchus YourName</Text>
    <LineId>YOUR_GUID_X</LineId>
  </Text>
</ModOp>

<ModOp Add="/TextExport/Texts">
  <Text>
    <Text>Long description explaining what this specialist does...</Text>
    <LineId>YOUR_GUID_X+1</LineId>
  </Text>
</ModOp>

<ModOp Add="/TextExport/Texts">
  <Text>
    <Text>Buff Name</Text>
    <LineId>YOUR_GUID_X+2</LineId>
  </Text>
</ModOp>
```

#### Step 5: Add to Trader Pools

```xml
<ModOp Type="add" GUID="43018,43021,43019,43020" Path="/Values/RewardPool/ItemsPool">
  <Item>
    <ItemLink>YOUR_GUID_X</ItemLink>
  </Item>
</ModOp>
```

### Buff Types Examples

#### Productivity Boost (like Gracchus Tiberius)

```xml
<FactoryUpgrade>
  <ProductivityUpgrade>
    <Value>400</Value>
    <Percental>1</Percental>
  </ProductivityUpgrade>
</FactoryUpgrade>
```

#### Additional Workforce (like Gracchus Gaius/Cornelia)

```xml
<BuildingUpgrade>
  <AdditionalWorkforces>
    <Item>
      <WorkforceGUID>2181</WorkforceGUID>
    </Item>
    <Item>
      <WorkforceGUID>2192</WorkforceGUID>
    </Item>
  </AdditionalWorkforces>
</BuildingUpgrade>
```

#### Building Attributes (like Gracchus Scipio)

```xml
<BuildingUpgrade>
  <AdditionalAttributes>
    <Happiness>
      <AmountOrPercent>
        <Value>10</Value>
        <Percental>0</Percental>
      </AmountOrPercent>
    </Happiness>
    <Health>
      <AmountOrPercent>
        <Value>10</Value>
        <Percental>0</Percental>
      </AmountOrPercent>
    </Health>
    <!-- Add more attributes as needed -->
  </AdditionalAttributes>
</BuildingUpgrade>
```

#### Warehouse Speed (like Gracchus Marcus)

```xml
<WarehouseUpgrade>
  <AdditionalLoadingSpeedInPercent>100</AdditionalLoadingSpeedInPercent>
</WarehouseUpgrade>
```

#### Maintenance Reduction

```xml
<MaintenanceUpgrade>
  <MaintenanceFactorUpgrade>
    <Value>-50</Value>
    <Percental>1</Percental>
  </MaintenanceFactorUpgrade>
</MaintenanceUpgrade>
```

### Finding Target Building GUIDs

Look in `/real-specialists/*.xml` for examples:

**From agriculture.xml:**
- 42602 - All Farms pool
- 51905 - All Plantations pool

**From dorian.xml:**
- 50606 - All Coopers pool
- 50610 - All Cookhouses pool
- 3142 - Individual Cooper building

**From livia.xml:**
- 50611 - All Dressers pool
- 50604 - All Artisans pool

**From tarragon.xml:**
- 50601 - All Fisheries pool
- 50224 - All Pastures pool

**Other common targets:**
- 38370 - All production buildings
- 38564 - All warehouses
- ResidenceBuilding7 - All residences (use Template instead of GUID)

**Pattern:** Building pools (GUID 50XXX, 42XXX) affect all buildings of that type. Individual GUIDs (3XXX, 6XXX) affect specific buildings.

### Template Comparison

#### Item Template (Simple - Gracchus Tiberius/Marcus)
- No ItemWithBoost section
- Uses `<EffectScope>ObjectsInArea</EffectScope>` (island-wide)
- Niche: `None`
- Best for: Simple production/warehouse/maintenance buffs

#### ItemWithBoost Template (Advanced - Gracchus Gaius/Cornelia/Scipio)
- Requires ItemWithBoost section with BoostBuffs + BoostHint
- Uses `<EffectScope>Radius</EffectScope>` (local area)
- Niche: `Civic`
- Best for: Workforce additions, building attributes, conditional effects

### Advanced: Conditional Boosts

From `/real-specialists/agriculture.xml` - boost when Ceres patron is dominant:

```xml
<ItemWithBoost>
  <BoostCondition>
    <IsBaseAutoCreateAsset>1</IsBaseAutoCreateAsset>
    <Values>
      <PreConditionList>
        <Condition>
          <Template>ConditionDominantPatron</Template>
          <Values>
            <Condition/>
            <ConditionDominantPatron>
              <PatronGUID>43594</PatronGUID>
            </ConditionDominantPatron>
          </Values>
        </Condition>
      </PreConditionList>
    </Values>
  </BoostCondition>
  <BoostBuffs>
    <Item><GUID>BOOSTED_BUFF_GUID</GUID></Item>
  </BoostBuffs>
  <BoostHint>-6904324744489641815</BoostHint>
</ItemWithBoost>
```

Other conditions from real specialists:
- **Health condition** (dorian.xml): NeedAttributeType = Health, Amount = 800
- **Prestige condition** (livia.xml): NeedAttributeType = Prestige, Amount = 10000
- **Happiness condition** (tarragon.xml): NeedAttributeType = Happiness, Amount = 800

### Common Mistakes

1. Using 2 GUIDs instead of 3 (need name + description + buff name)
2. Buff OasisId = X+1 (should be X+2)
3. Item OasisId = X+1 (should be X)
4. Missing BoostHint in ItemWithBoost
5. Wrong buff GUID in Item Effect (should be X+1)
6. Copy-pasting without changing ALL GUIDs
7. Wrong icon path (check extracted_specialist_icons.txt)
8. Using ResidenceUpgrade for attributes (use BuildingUpgrade > AdditionalAttributes)
9. Wrong EffectScope (ObjectsInArea for island-wide, Radius for local)

### Testing Checklist

- [ ] 3 unique consecutive GUIDs chosen
- [ ] All GUID references updated (X, X+1, X+2)
- [ ] Icon path exists in extracted list
- [ ] 3 text entries added to texts_english.xml
- [ ] Target building GUIDs are valid
- [ ] Buff type matches desired effect
- [ ] Correct template (Item vs ItemWithBoost)
- [ ] Correct EffectScope (ObjectsInArea vs Radius)
- [ ] Added to trader pools (43018,43021,43019,43020)
- [ ] Load game and check trader inventory
- [ ] Verify buffs apply and icons show

### Quick Clone Method

1. Open `/data/base/config/export/assets.xml`
2. Find Gracchus Gaius or Gracchus Tiberius (depending on your needs)
3. Copy entire Item + Buff sections
4. Find/Replace all GUIDs with your reserved block from `1500050000-1500059999`
5. Update Name, Icon, Targets, Effect values
6. Copy 3 text blocks from texts_english.xml
7. Update text content
8. Add to trader pool
9. Save and test

### Resources

- **Working examples:** `/data/base/config/export/assets.xml` (this mod)
- **Real specialists:** `/real-specialists/*.xml` (base game)
- **Icon list:** `/references/extracted_specialist_icons.txt`
- **GUID ranges:** `/references/guid.md`
- **Text strings:** `/data/base/config/gui/texts_english.xml`

### Tips

- Start by copying an existing working specialist
- Change one thing at a time
- Test after each change
- Use Find/Replace for GUID changes (be careful!)
- Add XML comments for clarity
- Keep backup of working version

---

## Technical Reference from PRD

### Effect Types Reference

#### Production Effects

```xml
<FactoryUpgrade>
  <ProductivityUpgrade>
    <Value>400</Value>
    <Percental>1</Percental>
  </ProductivityUpgrade>
</FactoryUpgrade>
```

#### Economic Effects

```xml
<ResidenceUpgrade>
  <IncomeUpgrade>
    <Value>200</Value>
    <Percental>1</Percental>
  </IncomeUpgrade>
</ResidenceUpgrade>
```

#### Ship Effects

```xml
<VehicleUpgrade>
  <SpeedUpgrade>
    <Value>300</Value>
    <Percental>1</Percental>
  </SpeedUpgrade>
  <MaxHitpointsUpgrade>
    <Value>100</Value>
    <Percental>1</Percental>
  </MaxHitpointsUpgrade>
</VehicleUpgrade>
```

#### Military Effects

```xml
<AttackUpgrade>
  <AttackUpgrade>
    <Value>300</Value>
    <Percental>1</Percental>
  </AttackUpgrade>
  <AttackRangeUpgrade>
    <Value>100</Value>
    <Percental>1</Percental>
  </AttackRangeUpgrade>
</AttackUpgrade>
```

#### Construction Effects

```xml
<BuildingUpgrade>
  <ConstructionCostUpgrade>
    <Value>-70</Value>
    <Percental>1</Percental>
  </ConstructionCostUpgrade>
  <ConstructionTimeUpgrade>
    <Value>-90</Value>
    <Percental>1</Percental>
  </ConstructionTimeUpgrade>
</BuildingUpgrade>
```

### Target Templates Reference

| Template | Affects |
|----------|---------|
| `FarmBuilding` | All farms |
| `FactoryBuilding7` | All factories/production |
| `WorkshopBuilding` | All workshops |
| `ResidenceBuilding7` | All residences |
| `NavalUnit` | All ships |
| `MilitaryBuilding` | Military structures |
| `PublicServiceBuilding` | Public buildings |
| `ResearchBuilding` | Research facilities |
| `Warehouse` | Storage buildings |
| `Harbor` | Port/harbor structures |

### Universal Targeting

For specialists affecting everything:
```xml
<Targets>
  <Item><Template>FarmBuilding</Template></Item>
  <Item><Template>FactoryBuilding7</Template></Item>
  <Item><Template>WorkshopBuilding</Template></Item>
  <Item><Template>ResidenceBuilding7</Template></Item>
  <Item><Template>PublicServiceBuilding</Template></Item>
</Targets>
```
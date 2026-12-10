# spell

**Table purpose:** Spell game-data records and effect/requirement data.

## Rebuild

- **Setup script:** [spell.ss.php](https://github.com/Sarjuuk/aowow/blob/master/setup/tools/sqlgen/spell.ss.php). **Command:** `php aowow --sql=spell`.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `mediumint(8) unsigned` | No | `—` |
| [`category`](#category) | `smallint(5) unsigned` | No | `—` |
| [`dispelType`](#dispeltype) | `tinyint(3) unsigned` | No | `—` |
| [`mechanic`](#mechanic) | `tinyint(3) unsigned` | No | `—` |
| [`attributes0`](#attributes0-7) | `int(10) unsigned` | No | `—` |
| [`attributes1`](#attributes0-7) | `int(10) unsigned` | No | `—` |
| [`attributes2`](#attributes0-7) | `int(10) unsigned` | No | `—` |
| [`attributes3`](#attributes0-7) | `int(10) unsigned` | No | `—` |
| [`attributes4`](#attributes0-7) | `int(10) unsigned` | No | `—` |
| [`attributes5`](#attributes0-7) | `int(10) unsigned` | No | `—` |
| [`attributes6`](#attributes0-7) | `int(10) unsigned` | No | `—` |
| [`attributes7`](#attributes0-7) | `int(10) unsigned` | No | `—` |
| [`cuFlags`](#cuflags) | `int(10) unsigned` | No | `0` |
| [`typeCat`](#typecat) | `smallint(6)` | No | `—` |
| [`stanceMask`](#stancemask) | `int(11) unsigned` | No | `—` |
| [`stanceMaskNot`](#stancemasknot) | `int(11) unsigned` | No | `—` |
| [`targets`](#targets) | `mediumint(8) unsigned` | No | `—` |
| [`spellFocusObject`](#spellfocusobject) | `smallint(5) unsigned` | No | `—` |
| [`casterAuraSpell`](#casterauraspell) | `mediumint(8) unsigned` | No | `—` |
| [`targetAuraSpell`](#targetauraspell) | `mediumint(8) unsigned` | No | `—` |
| [`casterAuraSpellNot`](#casterauraspellnot) | `mediumint(8) unsigned` | No | `—` |
| [`targetAuraSpellNot`](#targetauraspellnot) | `mediumint(8) unsigned` | No | `—` |
| [`castTimeId`](#casttimeid) | `smallint(5) unsigned` | No | `—` |
| [`recoveryTime`](#recoverytime) | `int(10) unsigned` | No | `—` |
| [`recoveryCategory`](#recoverycategory) | `int(10) unsigned` | No | `—` |
| [`startRecoveryTime`](#startrecoverytime) | `mediumint(8) unsigned` | No | `—` |
| [`startRecoveryCategory`](#startrecoverycategory) | `smallint(5) unsigned` | No | `—` |
| [`procChance`](#procchance) | `tinyint(3) unsigned` | No | `—` |
| [`procCharges`](#proccharges) | `mediumint(8) unsigned` | No | `—` |
| [`procCustom`](#proccustom) | `float` | No | `—` |
| [`procCooldown`](#proccooldown) | `smallint(5) unsigned` | No | `—` |
| [`maxLevel`](#maxlevel) | `smallint(5) unsigned` | No | `—` |
| [`baseLevel`](#baselevel) | `smallint(5) unsigned` | No | `—` |
| [`spellLevel`](#spelllevel) | `smallint(5) unsigned` | No | `—` |
| [`talentLevel`](#talentlevel) | `tinyint(3) unsigned` | No | `—` |
| [`durationId`](#durationid) | `smallint(5) unsigned` | No | `—` |
| [`powerType`](#powertype) | `smallint(6)` | No | `—` |
| [`powerCost`](#powercost) | `smallint(5) unsigned` | No | `—` |
| [`powerCostPerLevel`](#powercostperlevel) | `tinyint(3) unsigned` | No | `—` |
| [`powerCostPercent`](#powercostpercent) | `tinyint(3) unsigned` | No | `—` |
| [`powerPerSecond`](#powerpersecond) | `smallint(5) unsigned` | No | `—` |
| [`powerPerSecondPerLevel`](#powerpersecondperlevel) | `tinyint(3) unsigned` | No | `—` |
| [`powerGainRunicPower`](#powergainrunicpower) | `smallint(5) unsigned` | No | `—` |
| [`powerCostRunes`](#powercostrunes) | `smallint(5) unsigned` | No | `—` |
| [`rangeId`](#rangeid) | `smallint(5) unsigned` | No | `—` |
| [`stackAmount`](#stackamount) | `mediumint(8) unsigned` | No | `—` |
| [`tool1`](#tool1-2) | `mediumint(8) unsigned` | No | `—` |
| [`tool2`](#tool1-2) | `mediumint(8) unsigned` | No | `—` |
| [`toolCategory1`](#toolcategory1-2) | `tinyint(3) unsigned` | No | `—` |
| [`toolCategory2`](#toolcategory1-2) | `tinyint(3) unsigned` | No | `—` |
| [`reagent1`](#reagent1-8) | `mediumint(9)` | No | `—` |
| [`reagent2`](#reagent1-8) | `mediumint(9)` | No | `—` |
| [`reagent3`](#reagent1-8) | `mediumint(9)` | No | `—` |
| [`reagent4`](#reagent1-8) | `mediumint(9)` | No | `—` |
| [`reagent5`](#reagent1-8) | `mediumint(9)` | No | `—` |
| [`reagent6`](#reagent1-8) | `mediumint(9)` | No | `—` |
| [`reagent7`](#reagent1-8) | `mediumint(9)` | No | `—` |
| [`reagent8`](#reagent1-8) | `mediumint(9)` | No | `—` |
| [`reagentCount1`](#reagentcount1-8) | `tinyint(4)` | No | `—` |
| [`reagentCount2`](#reagentcount1-8) | `tinyint(4)` | No | `—` |
| [`reagentCount3`](#reagentcount1-8) | `tinyint(4)` | No | `—` |
| [`reagentCount4`](#reagentcount1-8) | `tinyint(4)` | No | `—` |
| [`reagentCount5`](#reagentcount1-8) | `tinyint(4)` | No | `—` |
| [`reagentCount6`](#reagentcount1-8) | `tinyint(4)` | No | `—` |
| [`reagentCount7`](#reagentcount1-8) | `tinyint(4)` | No | `—` |
| [`reagentCount8`](#reagentcount1-8) | `tinyint(4)` | No | `—` |
| [`equippedItemClass`](#equippeditemclass) | `tinyint(4)` | No | `—` |
| [`equippedItemSubClassMask`](#equippeditemsubclassmask) | `int(11)` | No | `—` |
| [`equippedItemInventoryTypeMask`](#equippediteminventorytypemask) | `int(10) unsigned` | No | `—` |
| [`effect1Id`](#effect1-3id) | `smallint(5) unsigned` | No | `—` |
| [`effect2Id`](#effect1-3id) | `smallint(5) unsigned` | No | `—` |
| [`effect3Id`](#effect1-3id) | `smallint(5) unsigned` | No | `—` |
| [`effect1DieSides`](#effect1-3diesides) | `int(11)` | No | `—` |
| [`effect2DieSides`](#effect1-3diesides) | `int(11)` | No | `—` |
| [`effect3DieSides`](#effect1-3diesides) | `int(11)` | No | `—` |
| [`effect1RealPointsPerLevel`](#effect1-3realpointsperlevel) | `float` | No | `—` |
| [`effect2RealPointsPerLevel`](#effect1-3realpointsperlevel) | `float` | No | `—` |
| [`effect3RealPointsPerLevel`](#effect1-3realpointsperlevel) | `float` | No | `—` |
| [`effect1BasePoints`](#effect1-3basepoints) | `int(11)` | No | `—` |
| [`effect2BasePoints`](#effect1-3basepoints) | `int(11)` | No | `—` |
| [`effect3BasePoints`](#effect1-3basepoints) | `int(11)` | No | `—` |
| [`effect1Mechanic`](#effect1-3mechanic) | `tinyint(3) unsigned` | No | `—` |
| [`effect2Mechanic`](#effect1-3mechanic) | `tinyint(3) unsigned` | No | `—` |
| [`effect3Mechanic`](#effect1-3mechanic) | `tinyint(3) unsigned` | No | `—` |
| [`effect1ImplicitTargetA`](#effect1-3implicittargeta) | `smallint(6)` | No | `—` |
| [`effect2ImplicitTargetA`](#effect1-3implicittargeta) | `smallint(6)` | No | `—` |
| [`effect3ImplicitTargetA`](#effect1-3implicittargeta) | `smallint(6)` | No | `—` |
| [`effect1ImplicitTargetB`](#effect1-3implicittargetb) | `smallint(6)` | No | `—` |
| [`effect2ImplicitTargetB`](#effect1-3implicittargetb) | `smallint(6)` | No | `—` |
| [`effect3ImplicitTargetB`](#effect1-3implicittargetb) | `smallint(6)` | No | `—` |
| [`effect1RadiusMin`](#effect1-3radiusmin) | `smallint(5) unsigned` | No | `—` |
| [`effect1RadiusMax`](#effect1-3radiusmax) | `smallint(5) unsigned` | No | `0` |
| [`effect2RadiusMin`](#effect1-3radiusmin) | `smallint(5) unsigned` | No | `—` |
| [`effect2RadiusMax`](#effect1-3radiusmax) | `smallint(5) unsigned` | No | `0` |
| [`effect3RadiusMin`](#effect1-3radiusmin) | `smallint(5) unsigned` | No | `—` |
| [`effect3RadiusMax`](#effect1-3radiusmax) | `smallint(5) unsigned` | No | `0` |
| [`effect1AuraId`](#effect1-3auraid) | `smallint(5) unsigned` | No | `—` |
| [`effect2AuraId`](#effect1-3auraid) | `smallint(5) unsigned` | No | `—` |
| [`effect3AuraId`](#effect1-3auraid) | `smallint(5) unsigned` | No | `—` |
| [`effect1Periode`](#effect1-3periode) | `mediumint(8) unsigned` | No | `—` |
| [`effect2Periode`](#effect1-3periode) | `mediumint(8) unsigned` | No | `—` |
| [`effect3Periode`](#effect1-3periode) | `mediumint(8) unsigned` | No | `—` |
| [`effect1ValueMultiplier`](#effect1-3valuemultiplier) | `float` | No | `—` |
| [`effect2ValueMultiplier`](#effect1-3valuemultiplier) | `float` | No | `—` |
| [`effect3ValueMultiplier`](#effect1-3valuemultiplier) | `float` | No | `—` |
| [`effect1ChainTarget`](#effect1-3chaintarget) | `smallint(5) unsigned` | No | `—` |
| [`effect2ChainTarget`](#effect1-3chaintarget) | `smallint(5) unsigned` | No | `—` |
| [`effect3ChainTarget`](#effect1-3chaintarget) | `smallint(5) unsigned` | No | `—` |
| [`effect1CreateItemId`](#effect1-3createitemid) | `int(11)` | No | `—` |
| [`effect2CreateItemId`](#effect1-3createitemid) | `int(11)` | No | `—` |
| [`effect3CreateItemId`](#effect1-3createitemid) | `int(11)` | No | `—` |
| [`effect1MiscValue`](#effect1-3miscvalue) | `int(11)` | No | `—` |
| [`effect2MiscValue`](#effect1-3miscvalue) | `int(11)` | No | `—` |
| [`effect3MiscValue`](#effect1-3miscvalue) | `int(11)` | No | `—` |
| [`effect1MiscValueB`](#effect1-3miscvalueb) | `mediumint(9)` | No | `—` |
| [`effect2MiscValueB`](#effect1-3miscvalueb) | `mediumint(9)` | No | `—` |
| [`effect3MiscValueB`](#effect1-3miscvalueb) | `mediumint(9)` | No | `—` |
| [`effect1TriggerSpell`](#effect1-3triggerspell) | `mediumint(9)` | No | `—` |
| [`effect2TriggerSpell`](#effect1-3triggerspell) | `mediumint(9)` | No | `—` |
| [`effect3TriggerSpell`](#effect1-3triggerspell) | `mediumint(9)` | No | `—` |
| [`effect1PointsPerComboPoint`](#effect1-3pointspercombopoint) | `mediumint(9)` | No | `—` |
| [`effect2PointsPerComboPoint`](#effect1-3pointspercombopoint) | `mediumint(9)` | No | `—` |
| [`effect3PointsPerComboPoint`](#effect1-3pointspercombopoint) | `mediumint(9)` | No | `—` |
| [`effect1SpellClassMaskA`](#effect1-3spellclassmaska-c) | `int(11) unsigned` | No | `—` |
| [`effect1SpellClassMaskB`](#effect1-3spellclassmaska-c) | `int(11) unsigned` | No | `—` |
| [`effect1SpellClassMaskC`](#effect1-3spellclassmaska-c) | `int(11) unsigned` | No | `—` |
| [`effect2SpellClassMaskA`](#effect1-3spellclassmaska-c) | `int(11) unsigned` | No | `—` |
| [`effect2SpellClassMaskB`](#effect1-3spellclassmaska-c) | `int(11) unsigned` | No | `—` |
| [`effect2SpellClassMaskC`](#effect1-3spellclassmaska-c) | `int(11) unsigned` | No | `—` |
| [`effect3SpellClassMaskA`](#effect1-3spellclassmaska-c) | `int(11) unsigned` | No | `—` |
| [`effect3SpellClassMaskB`](#effect1-3spellclassmaska-c) | `int(11) unsigned` | No | `—` |
| [`effect3SpellClassMaskC`](#effect1-3spellclassmaska-c) | `int(11) unsigned` | No | `—` |
| [`effect1DamageMultiplier`](#effect1-3damagemultiplier) | `float` | No | `—` |
| [`effect2DamageMultiplier`](#effect1-3damagemultiplier) | `float` | No | `—` |
| [`effect3DamageMultiplier`](#effect1-3damagemultiplier) | `float` | No | `—` |
| [`effect1BonusMultiplier`](#effect1-3bonusmultiplier) | `float` | No | `—` |
| [`effect2BonusMultiplier`](#effect1-3bonusmultiplier) | `float` | No | `—` |
| [`effect3BonusMultiplier`](#effect1-3bonusmultiplier) | `float` | No | `—` |
| [`iconId`](#iconid) | `smallint(5) unsigned` | No | `0` |
| [`iconIdBak`](#iconidbak) | `smallint(5) unsigned` | No | `0` |
| [`iconIdAlt`](#iconidalt) | `mediumint(8) unsigned` | No | `0` |
| [`rankNo`](#rankno) | `tinyint(3) unsigned` | No | `—` |
| [`spellVisualId`](#spellvisualid) | `smallint(5) unsigned` | No | `—` |
| [`name_loc0`](#name_locn) | `varchar(115)` | Yes | `NULL` |
| [`name_loc2`](#name_locn) | `varchar(115)` | Yes | `NULL` |
| [`name_loc3`](#name_locn) | `varchar(115)` | Yes | `NULL` |
| [`name_loc4`](#name_locn) | `varchar(115)` | Yes | `NULL` |
| [`name_loc6`](#name_locn) | `varchar(115)` | Yes | `NULL` |
| [`name_loc8`](#name_locn) | `varchar(184)` | Yes | `NULL` |
| [`rank_loc0`](#rank_locn) | `varchar(21)` | Yes | `NULL` |
| [`rank_loc2`](#rank_locn) | `varchar(25)` | Yes | `NULL` |
| [`rank_loc3`](#rank_locn) | `varchar(22)` | Yes | `NULL` |
| [`rank_loc4`](#rank_locn) | `varchar(21)` | Yes | `NULL` |
| [`rank_loc6`](#rank_locn) | `varchar(29)` | Yes | `NULL` |
| [`rank_loc8`](#rank_locn) | `varchar(56)` | Yes | `NULL` |
| [`description_loc0`](#description_locn) | `text` | Yes | `NULL` |
| [`description_loc2`](#description_locn) | `text` | Yes | `NULL` |
| [`description_loc3`](#description_locn) | `text` | Yes | `NULL` |
| [`description_loc4`](#description_locn) | `text` | Yes | `NULL` |
| [`description_loc6`](#description_locn) | `text` | Yes | `NULL` |
| [`description_loc8`](#description_locn) | `text` | Yes | `NULL` |
| [`buff_loc0`](#buff_locn) | `text` | Yes | `NULL` |
| [`buff_loc2`](#buff_locn) | `text` | Yes | `NULL` |
| [`buff_loc3`](#buff_locn) | `text` | Yes | `NULL` |
| [`buff_loc4`](#buff_locn) | `text` | Yes | `NULL` |
| [`buff_loc6`](#buff_locn) | `text` | Yes | `NULL` |
| [`buff_loc8`](#buff_locn) | `text` | Yes | `NULL` |
| [`maxTargetLevel`](#maxtargetlevel) | `tinyint(3) unsigned` | No | `—` |
| [`spellFamilyId`](#spellfamilyid) | `tinyint(3) unsigned` | No | `—` |
| [`spellFamilyFlags1`](#spellfamilyflags1-3) | `int(11) unsigned` | No | `—` |
| [`spellFamilyFlags2`](#spellfamilyflags1-3) | `int(11) unsigned` | No | `—` |
| [`spellFamilyFlags3`](#spellfamilyflags1-3) | `int(11) unsigned` | No | `—` |
| [`maxAffectedTargets`](#maxaffectedtargets) | `tinyint(3) unsigned` | No | `—` |
| [`damageClass`](#damageclass) | `tinyint(3) unsigned` | No | `—` |
| [`minFactionId`](#minfactionid) | `smallint(6) unsigned` | No | `—` |
| [`minReputation`](#minreputation) | `tinyint(3) unsigned` | No | `—` |
| [`skillLine1`](#skillline1) | `smallint(6)` | No | `0` |
| [`skillLine2OrMask`](#skillline2ormask) | `bigint(20)` | No | `0` |
| [`reqRaceMask`](#reqracemask) | `smallint(5) unsigned` | No | `0` |
| [`reqClassMask`](#reqclassmask) | `smallint(5) unsigned` | No | `0` |
| [`reqSpellId`](#reqspellid) | `mediumint(8) unsigned` | No | `0` |
| [`reqSkillLevel`](#reqskilllevel) | `smallint(5) unsigned` | No | `0` |
| [`learnedAt`](#learnedat) | `smallint(5) unsigned` | No | `0` |
| [`skillLevelGrey`](#skilllevelgrey) | `smallint(5) unsigned` | No | `0` |
| [`skillLevelYellow`](#skilllevelyellow) | `smallint(5) unsigned` | No | `0` |
| [`schoolMask`](#schoolmask) | `tinyint(3) unsigned` | No | `—` |
| [`spellDescriptionVariableId`](#spelldescriptionvariableid) | `smallint(6)` | No | `—` |
| [`trainingCost`](#trainingcost) | `int(10) unsigned` | No | `—` |

## Description

### id

The row identifier for this record.

<br>

### category

The category identifier for this record.

<br>

### dispelType

The dispel type value stored for this record.

<br>

### mechanic

The mechanic value stored for this record.

<br>

### attributes[0-7]

These fields store the indexed attributes values for indices 0 through 7.

<br>

### cuFlags

see defines.php for flags

<br>

### typeCat

The type cat value stored for this record.

<br>

### stanceMask

Bit flags controlling stance; interpretation depends on the consuming game-data field.

<br>

### stanceMaskNot

Bit flags controlling stance  not; interpretation depends on the consuming game-data field.

<br>

### targets

The targets value stored for this record.

<br>

### spellFocusObject

The spell focus object value stored for this record. References [spellfocusobject.id](db-spellfocusobject#id).

<br>

### casterAuraSpell

The caster aura spell value stored for this record. References [spell.id](db-spell#id).

<br>

### targetAuraSpell

The target aura spell value stored for this record. References [spell.id](db-spell#id).

<br>

### casterAuraSpellNot

The caster aura spell not value stored for this record. References [spell.id](db-spell#id).

<br>

### targetAuraSpellNot

The target aura spell not value stored for this record. References [spell.id](db-spell#id).

<br>

### castTimeId

Identifier for the associated cast time record.

<br>

### recoveryTime

The recovery time value stored for this record.

<br>

### recoveryCategory

The recovery category value stored for this record.

<br>

### startRecoveryTime

The start recovery time value stored for this record.

<br>

### startRecoveryCategory

The start recovery category value stored for this record.

<br>

### procChance

The proc chance value stored for this record.

<br>

### procCharges

The proc charges value stored for this record.

<br>

### procCustom

The proc custom value stored for this record.

<br>

### procCooldown

The proc cooldown value stored for this record.

<br>

### maxLevel

The maximum level allowed for this record.

<br>

### baseLevel

The base level value stored for this record.

<br>

### spellLevel

The spell level value stored for this record.

<br>

### talentLevel

The talent level value stored for this record.

<br>

### durationId

Identifier for the associated duration record.

<br>

### powerType

The power type value stored for this record.

<br>

### powerCost

The power cost value stored for this record.

<br>

### powerCostPerLevel

The power cost per level value stored for this record.

<br>

### powerCostPercent

The power cost percent value stored for this record.

<br>

### powerPerSecond

The power per second value stored for this record.

<br>

### powerPerSecondPerLevel

The power per second per level value stored for this record.

<br>

### powerGainRunicPower

The power gain runic power value stored for this record.

<br>

### powerCostRunes

The power cost runes value stored for this record.

<br>

### rangeId

Identifier for the associated range record.

<br>

### stackAmount

The stack amount value stored for this record.

<br>

### tool[1-2]

These fields store the indexed tool values for indices 1 through 2.

<br>

### toolCategory[1-2]

These fields store the indexed tool category values for indices 1 through 2.

<br>

### reagent[1-8]

These fields store the indexed reagent values for indices 1 through 8.

<br>

### reagentCount[1-8]

These fields store the indexed reagent count values for indices 1 through 8.

<br>

### equippedItemClass

The equipped item class value stored for this record.

<br>

### equippedItemSubClassMask

Bit flags controlling equipped item sub class; interpretation depends on the consuming game-data field.

<br>

### equippedItemInventoryTypeMask

Bit flags controlling equipped item inventory type; interpretation depends on the consuming game-data field.

<br>

### effect[1-3]Id

Identifier for the associated effect record. This meaning applies to indices 1 through 3.

<br>

### effect[1-3]DieSides

These fields store the indexed effect die sides values for indices 1 through 3.

<br>

### effect[1-3]RealPointsPerLevel

These fields store the indexed effect real points per level values for indices 1 through 3.

<br>

### effect[1-3]BasePoints

These fields store the indexed effect base points values for indices 1 through 3.

<br>

### effect[1-3]Mechanic

These fields store the indexed effect mechanic values for indices 1 through 3.

<br>

### effect[1-3]ImplicitTargetA

These fields store the indexed effect implicit target a values for indices 1 through 3.

<br>

### effect[1-3]ImplicitTargetB

These fields store the indexed effect implicit target b values for indices 1 through 3.

<br>

### effect[1-3]RadiusMin

These fields store the indexed effect radius min values for indices 1 through 3.

<br>

### effect[1-3]RadiusMax

These fields store the indexed effect radius max values for indices 1 through 3.

<br>

### effect[1-3]AuraId

Identifier for the associated effect aura record. This meaning applies to indices 1 through 3.

<br>

### effect[1-3]Periode

These fields store the indexed effect periode values for indices 1 through 3.

<br>

### effect[1-3]ValueMultiplier

These fields store the indexed effect value multiplier values for indices 1 through 3.

<br>

### effect[1-3]ChainTarget

These fields store the indexed effect chain target values for indices 1 through 3.

<br>

### effect[1-3]CreateItemId

Identifier for the associated effect create item record. This meaning applies to indices 1 through 3. References [items.id](db-items#id).

<br>

### effect[1-3]MiscValue

These fields store the indexed effect misc value values for indices 1 through 3.

<br>

### effect[1-3]MiscValueB

These fields store the indexed effect misc value b values for indices 1 through 3.

<br>

### effect[1-3]TriggerSpell

These fields store the indexed effect trigger spell values for indices 1 through 3.

<br>

### effect[1-3]PointsPerComboPoint

These fields store the indexed effect points per combo point values for indices 1 through 3.

<br>

### effect[1-3]SpellClassMask[A-C]

Bit flags controlling effect spell class a - c; interpretation depends on the consuming game-data field. This meaning applies to indices 1 through 3.

<br>

### effect[1-3]DamageMultiplier

These fields store the indexed effect damage multiplier values for indices 1 through 3.

<br>

### effect[1-3]BonusMultiplier

These fields store the indexed effect bonus multiplier values for indices 1 through 3.

<br>

### iconId

The icon identifier for this record. References [icons.id](db-icons#id).

<br>

### iconIdBak

The icon id bak value stored for this record.

<br>

### iconIdAlt

The icon id alt value stored for this record.

<br>

### rankNo

The rank no value stored for this record.

<br>

### spellVisualId

Identifier for the associated spell visual record.

<br>

### name_locN
<br>

### rank_locN
<br>

### description_locN
<br>

### buff_locN

Fields store localized values for their corresponding base fields. The numeric suffix identifies the locale:

| Locale ID | Locale code |
|:-:|:-:|
| 0 | `enUS` |
| 2 | `frFR` |
| 3 | `deDE` |
| 4 | `zhCN` |
| 6 | `esES` |
| 8 | `ruRU` |

<br>

### maxTargetLevel

The maximum target level allowed for this record.

<br>

### spellFamilyId

Identifier for the associated spell family record.

<br>

### spellFamilyFlags[1-3]

Bit flags controlling spell family; interpretation depends on the consuming game-data field. This meaning applies to indices 1 through 3.

<br>

### maxAffectedTargets

The maximum affected targets allowed for this record.

<br>

### damageClass

The damage class value stored for this record.

<br>

### minFactionId

Identifier for the associated min faction record. References [factions.id](db-factions#id).

<br>

### minReputation

The minimum reputation allowed for this record.

<br>

### skillLine1

The skill line1 value stored for this record.

<br>

### skillLine2OrMask

Bit flags controlling skill line2 or; interpretation depends on the consuming game-data field.

<br>

### reqRaceMask

Bit flags controlling req race; interpretation depends on the consuming game-data field.

<br>

### reqClassMask

Bit flags controlling req class; interpretation depends on the consuming game-data field.

<br>

### reqSpellId

Identifier for the associated req spell record. References [spell.id](db-spell#id).

<br>

### reqSkillLevel

The req skill level value stored for this record.

<br>

### learnedAt

The learned at value stored for this record.

<br>

### skillLevelGrey

The skill level grey value stored for this record.

<br>

### skillLevelYellow

The skill level yellow value stored for this record.

<br>

### schoolMask

Bit flags controlling school; interpretation depends on the consuming game-data field.

<br>

### spellDescriptionVariableId

Identifier for the associated spell description variable record.

<br>

### trainingCost

The training cost value stored for this record.

## Indexes

- **PRIMARY KEY:** `id`
- **spell (KEY):** `id`
- **iconId (KEY):** `iconId`
- **reagent1 (KEY):** `reagent1`
- **reagent2 (KEY):** `reagent2`
- **reagent3 (KEY):** `reagent3`
- **reagent4 (KEY):** `reagent4`
- **reagent5 (KEY):** `reagent5`
- **reagent6 (KEY):** `reagent6`
- **reagent7 (KEY):** `reagent7`
- **reagent8 (KEY):** `reagent8`
- **effect1CreateItemId (KEY):** `effect1CreateItemId`
- **effect2CreateItemId (KEY):** `effect2CreateItemId`
- **effect3CreateItemId (KEY):** `effect3CreateItemId`
- **effect1Id (KEY):** `effect1Id`
- **effect2Id (KEY):** `effect2Id`
- **effect3Id (KEY):** `effect3Id`
- **effect1AuraId (KEY):** `effect1AuraId`
- **effect2AuraId (KEY):** `effect2AuraId`
- **effect3AuraId (KEY):** `effect3AuraId`
- **idx_skill1 (KEY):** `skillLine1`
- **idx_skill2 (KEY):** `skillLine2OrMask`
- **idx_spellfamily (KEY):** `spellFamilyId`
- **idx_miscvalue1 (KEY):** `effect1MiscValue`
- **idx_miscvalue2 (KEY):** `effect2MiscValue`
- **idx_miscvalue3 (KEY):** `effect3MiscValue`
- **idx_triggerspell1 (KEY):** `effect1TriggerSpell`
- **idx_triggerspell2 (KEY):** `effect2TriggerSpell`
- **idx_triggerspell3 (KEY):** `effect3TriggerSpell`
- **idx_name0 (KEY):** `name_loc0`
- **idx_name2 (KEY):** `name_loc2`
- **idx_name3 (KEY):** `name_loc3`
- **idx_name6 (KEY):** `name_loc6`
- **idx_name8 (KEY):** `name_loc8`
- **idx_typecat (KEY):** `typeCat`
- **idx_category (KEY):** `category`
- **idx_toolcategory1 (KEY):** `toolCategory1`
- **idx_casttime (KEY):** `castTimeId`
- **idx_duration (KEY):** `durationId`
- **idx_toolcategory2 (KEY):** `toolCategory2`

---

[Database table index](database)

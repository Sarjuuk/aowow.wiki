# items

**Table purpose:** Item game-data records and display properties.

## Rebuild

1. **Setup script:** [items.ss.php](https://github.com/Sarjuuk/aowow/blob/master/setup/tools/sqlgen/items.ss.php). **Command:** `php aowow --sql=items`.
2. **Setup script:** [sounds.ss.php](https://github.com/Sarjuuk/aowow/blob/master/setup/tools/sqlgen/sounds.ss.php). **Command:** `php aowow --sql=sounds`.
3. **Setup script:** [source.ss.php](https://github.com/Sarjuuk/aowow/blob/master/setup/tools/sqlgen/source.ss.php). **Command:** `php aowow --sql=source`.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `mediumint(8) unsigned` | No | `0` |
| [`class`](#class) | `tinyint(3) unsigned` | No | `0` |
| [`classBak`](#classbak) | `tinyint(4)` | No | `—` |
| [`subClass`](#subclass) | `tinyint(4)` | No | `0` |
| [`subClassBak`](#subclassbak) | `tinyint(4)` | No | `—` |
| [`soundOverrideSubclass`](#soundoverridesubclass) | `tinyint(4)` | No | `—` |
| [`subSubClass`](#subsubclass) | `tinyint(4)` | No | `—` |
| [`name_loc0`](#name_locn) | `varchar(127)` | Yes | `NULL` |
| [`name_loc2`](#name_locn) | `varchar(127)` | Yes | `NULL` |
| [`name_loc3`](#name_locn) | `varchar(127)` | Yes | `NULL` |
| [`name_loc4`](#name_locn) | `varchar(127)` | Yes | `NULL` |
| [`name_loc6`](#name_locn) | `varchar(127)` | Yes | `NULL` |
| [`name_loc8`](#name_locn) | `varchar(127)` | Yes | `NULL` |
| [`iconId`](#iconid) | `smallint(5) unsigned` | No | `0` |
| [`displayId`](#displayid) | `mediumint(8) unsigned` | No | `0` |
| [`spellVisualId`](#spellvisualid) | `smallint(5) unsigned` | No | `0` |
| [`itemVisualId`](#itemvisualid) | `smallint(5) unsigned` | No | `0` |
| [`quality`](#quality) | `tinyint(3) unsigned` | No | `0` |
| [`flags`](#flags) | `int(10) unsigned` | No | `0` |
| [`flagsExtra`](#flagsextra) | `int(10) unsigned` | No | `0` |
| [`buyCount`](#buycount) | `tinyint(3) unsigned` | No | `1` |
| [`buyPrice`](#buyprice) | `int(11)` | No | `0` |
| [`sellPrice`](#sellprice) | `int(10) unsigned` | No | `0` |
| [`repairPrice`](#repairprice) | `int(10) unsigned` | No | `—` |
| [`slot`](#slot) | `tinyint(4)` | No | `—` |
| [`slotBak`](#slotbak) | `tinyint(3) unsigned` | No | `0` |
| [`requiredClass`](#requiredclass) | `smallint(5) unsigned` | No | `0` |
| [`requiredRace`](#requiredrace) | `smallint(5) unsigned` | No | `0` |
| [`itemLevel`](#itemlevel) | `smallint(5) unsigned` | No | `0` |
| [`requiredLevel`](#requiredlevel) | `tinyint(3) unsigned` | No | `0` |
| [`requiredSkill`](#requiredskill) | `smallint(5) unsigned` | No | `0` |
| [`requiredSkillRank`](#requiredskillrank) | `smallint(5) unsigned` | No | `0` |
| [`requiredSpell`](#requiredspell) | `mediumint(8) unsigned` | No | `0` |
| [`requiredHonorRank`](#requiredhonorrank) | `mediumint(8) unsigned` | No | `0` |
| [`requiredCityRank`](#requiredcityrank) | `mediumint(8) unsigned` | No | `0` |
| [`requiredFaction`](#requiredfaction) | `smallint(5) unsigned` | No | `0` |
| [`requiredFactionRank`](#requiredfactionrank) | `smallint(5) unsigned` | No | `0` |
| [`maxCount`](#maxcount) | `int(11)` | No | `0` |
| [`cuFlags`](#cuflags) | `int(10) unsigned` | No | `0` |
| [`model`](#model) | `varchar(50)` | No | `—` |
| [`stackable`](#stackable) | `int(11)` | Yes | `1` |
| [`slots`](#slots) | `tinyint(3) unsigned` | No | `0` |
| [`statType1`](#stattype1-10) | `tinyint(3) unsigned` | No | `0` |
| [`statValue1`](#statvalue1-10) | `smallint(6)` | No | `0` |
| [`statType2`](#stattype1-10) | `tinyint(3) unsigned` | No | `0` |
| [`statValue2`](#statvalue1-10) | `smallint(6)` | No | `0` |
| [`statType3`](#stattype1-10) | `tinyint(3) unsigned` | No | `0` |
| [`statValue3`](#statvalue1-10) | `smallint(6)` | No | `0` |
| [`statType4`](#stattype1-10) | `tinyint(3) unsigned` | No | `0` |
| [`statValue4`](#statvalue1-10) | `smallint(6)` | No | `0` |
| [`statType5`](#stattype1-10) | `tinyint(3) unsigned` | No | `0` |
| [`statValue5`](#statvalue1-10) | `smallint(6)` | No | `0` |
| [`statType6`](#stattype1-10) | `tinyint(3) unsigned` | No | `0` |
| [`statValue6`](#statvalue1-10) | `smallint(6)` | No | `0` |
| [`statType7`](#stattype1-10) | `tinyint(3) unsigned` | No | `0` |
| [`statValue7`](#statvalue1-10) | `smallint(6)` | No | `0` |
| [`statType8`](#stattype1-10) | `tinyint(3) unsigned` | No | `0` |
| [`statValue8`](#statvalue1-10) | `smallint(6)` | No | `0` |
| [`statType9`](#stattype1-10) | `tinyint(3) unsigned` | No | `0` |
| [`statValue9`](#statvalue1-10) | `smallint(6)` | No | `0` |
| [`statType10`](#stattype1-10) | `tinyint(3) unsigned` | No | `0` |
| [`statValue10`](#statvalue1-10) | `smallint(6)` | No | `0` |
| [`scalingStatDistribution`](#scalingstatdistribution) | `smallint(6)` | No | `0` |
| [`scalingStatValue`](#scalingstatvalue) | `int(10) unsigned` | No | `0` |
| [`dmgMin1`](#dmgmin1-2) | `float` | No | `0` |
| [`dmgMax1`](#dmgmax1-2) | `float` | No | `0` |
| [`dmgType1`](#dmgtype1-2) | `tinyint(3) unsigned` | No | `0` |
| [`dmgMin2`](#dmgmin1-2) | `float` | No | `0` |
| [`dmgMax2`](#dmgmax1-2) | `float` | No | `0` |
| [`dmgType2`](#dmgtype1-2) | `tinyint(3) unsigned` | No | `0` |
| [`delay`](#delay) | `smallint(5) unsigned` | No | `1000` |
| [`armor`](#armor) | `smallint(5) unsigned` | No | `0` |
| [`armorDamageModifier`](#armordamagemodifier) | `float` | No | `0` |
| [`block`](#block) | `mediumint(8) unsigned` | No | `0` |
| [`resHoly`](#resholy) | `tinyint(3) unsigned` | No | `0` |
| [`resFire`](#resfire) | `tinyint(3) unsigned` | No | `0` |
| [`resNature`](#resnature) | `tinyint(3) unsigned` | No | `0` |
| [`resFrost`](#resfrost) | `tinyint(3) unsigned` | No | `0` |
| [`resShadow`](#resshadow) | `tinyint(3) unsigned` | No | `0` |
| [`resArcane`](#resarcane) | `tinyint(3) unsigned` | No | `0` |
| [`ammoType`](#ammotype) | `tinyint(3) unsigned` | No | `0` |
| [`rangedModRange`](#rangedmodrange) | `float` | No | `0` |
| [`spellId1`](#spellid1-5) | `mediumint(9)` | No | `0` |
| [`spellTrigger1`](#spelltrigger1-5) | `tinyint(3) unsigned` | No | `0` |
| [`spellCharges1`](#spellcharges1-5) | `smallint(6)` | Yes | `NULL` |
| [`spellppmRate1`](#spellppmrate1-5) | `float` | No | `0` |
| [`spellCooldown1`](#spellcooldown1-5) | `int(11)` | No | `-1` |
| [`spellCategory1`](#spellcategory1-5) | `smallint(5) unsigned` | No | `0` |
| [`spellCategoryCooldown1`](#spellcategorycooldown1-5) | `int(11)` | No | `-1` |
| [`spellId2`](#spellid1-5) | `mediumint(9)` | No | `0` |
| [`spellTrigger2`](#spelltrigger1-5) | `tinyint(3) unsigned` | No | `0` |
| [`spellCharges2`](#spellcharges1-5) | `smallint(6)` | Yes | `NULL` |
| [`spellppmRate2`](#spellppmrate1-5) | `float` | No | `0` |
| [`spellCooldown2`](#spellcooldown1-5) | `int(11)` | No | `-1` |
| [`spellCategory2`](#spellcategory1-5) | `smallint(5) unsigned` | No | `0` |
| [`spellCategoryCooldown2`](#spellcategorycooldown1-5) | `int(11)` | No | `-1` |
| [`spellId3`](#spellid1-5) | `mediumint(9)` | No | `0` |
| [`spellTrigger3`](#spelltrigger1-5) | `tinyint(3) unsigned` | No | `0` |
| [`spellCharges3`](#spellcharges1-5) | `smallint(6)` | Yes | `NULL` |
| [`spellppmRate3`](#spellppmrate1-5) | `float` | No | `0` |
| [`spellCooldown3`](#spellcooldown1-5) | `int(11)` | No | `-1` |
| [`spellCategory3`](#spellcategory1-5) | `smallint(5) unsigned` | No | `0` |
| [`spellCategoryCooldown3`](#spellcategorycooldown1-5) | `int(11)` | No | `-1` |
| [`spellId4`](#spellid1-5) | `mediumint(9)` | No | `0` |
| [`spellTrigger4`](#spelltrigger1-5) | `tinyint(3) unsigned` | No | `0` |
| [`spellCharges4`](#spellcharges1-5) | `smallint(6)` | Yes | `NULL` |
| [`spellppmRate4`](#spellppmrate1-5) | `float` | No | `0` |
| [`spellCooldown4`](#spellcooldown1-5) | `int(11)` | No | `-1` |
| [`spellCategory4`](#spellcategory1-5) | `smallint(5) unsigned` | No | `0` |
| [`spellCategoryCooldown4`](#spellcategorycooldown1-5) | `int(11)` | No | `-1` |
| [`spellId5`](#spellid1-5) | `mediumint(9)` | No | `0` |
| [`spellTrigger5`](#spelltrigger1-5) | `tinyint(3) unsigned` | No | `0` |
| [`spellCharges5`](#spellcharges1-5) | `smallint(6)` | Yes | `NULL` |
| [`spellppmRate5`](#spellppmrate1-5) | `float` | No | `0` |
| [`spellCooldown5`](#spellcooldown1-5) | `int(11)` | No | `-1` |
| [`spellCategory5`](#spellcategory1-5) | `smallint(5) unsigned` | No | `0` |
| [`spellCategoryCooldown5`](#spellcategorycooldown1-5) | `int(11)` | No | `-1` |
| [`bonding`](#bonding) | `tinyint(3) unsigned` | No | `0` |
| [`description_loc0`](#description_locn) | `varchar(255)` | Yes | `NULL` |
| [`description_loc2`](#description_locn) | `varchar(255)` | Yes | `NULL` |
| [`description_loc3`](#description_locn) | `varchar(255)` | Yes | `NULL` |
| [`description_loc4`](#description_locn) | `varchar(255)` | Yes | `NULL` |
| [`description_loc6`](#description_locn) | `varchar(255)` | Yes | `NULL` |
| [`description_loc8`](#description_locn) | `varchar(255)` | Yes | `NULL` |
| [`pageTextId`](#pagetextid) | `mediumint(8) unsigned` | No | `0` |
| [`languageId`](#languageid) | `tinyint(3) unsigned` | No | `0` |
| [`startQuest`](#startquest) | `mediumint(8) unsigned` | No | `0` |
| [`lockId`](#lockid) | `mediumint(8) unsigned` | No | `0` |
| [`material`](#material) | `tinyint(4)` | No | `0` |
| [`randomEnchant`](#randomenchant) | `mediumint(9)` | No | `0` |
| [`itemset`](#itemset) | `mediumint(8) unsigned` | No | `0` |
| [`durability`](#durability) | `smallint(5) unsigned` | No | `0` |
| [`area`](#area) | `mediumint(8) unsigned` | No | `0` |
| [`map`](#map) | `smallint(6)` | No | `0` |
| [`bagFamily`](#bagfamily) | `mediumint(9)` | No | `0` |
| [`totemCategory`](#totemcategory) | `mediumint(9)` | No | `0` |
| [`socketColor1`](#socketcolor1-3) | `tinyint(4)` | No | `0` |
| [`socketContent1`](#socketcontent1-3) | `mediumint(9)` | No | `0` |
| [`socketColor2`](#socketcolor1-3) | `tinyint(4)` | No | `0` |
| [`socketContent2`](#socketcontent1-3) | `mediumint(9)` | No | `0` |
| [`socketColor3`](#socketcolor1-3) | `tinyint(4)` | No | `0` |
| [`socketContent3`](#socketcontent1-3) | `mediumint(9)` | No | `0` |
| [`socketBonus`](#socketbonus) | `mediumint(9)` | No | `0` |
| [`gemColorMask`](#gemcolormask) | `mediumint(9)` | No | `0` |
| [`requiredDisenchantSkill`](#requireddisenchantskill) | `smallint(6)` | No | `-1` |
| [`disenchantId`](#disenchantid) | `mediumint(8) unsigned` | No | `0` |
| [`duration`](#duration) | `int(10) unsigned` | No | `0` |
| [`itemLimitCategory`](#itemlimitcategory) | `smallint(6)` | No | `0` |
| [`eventId`](#eventid) | `smallint(5) unsigned` | No | `—` |
| [`scriptName`](#scriptname) | `varchar(64)` | No | `''` |
| [`foodType`](#foodtype) | `tinyint(3) unsigned` | No | `0` |
| [`gemEnchantmentId`](#gemenchantmentid) | `mediumint(9)` | No | `—` |
| [`minMoneyLoot`](#minmoneyloot) | `int(10) unsigned` | No | `0` |
| [`maxMoneyLoot`](#maxmoneyloot) | `int(10) unsigned` | No | `0` |
| [`pickUpSoundId`](#pickupsoundid) | `smallint(5) unsigned` | No | `0` |
| [`dropDownSoundId`](#dropdownsoundid) | `smallint(5) unsigned` | No | `0` |
| [`sheatheSoundId`](#sheathesoundid) | `smallint(5) unsigned` | No | `0` |
| [`unsheatheSoundId`](#unsheathesoundid) | `smallint(5) unsigned` | No | `0` |
| [`flagsCustom`](#flagscustom) | `int(10) unsigned` | No | `0` |

## Description

### id

The row identifier for this record.

<br>

### class

The class identifier for this record. References [classes.id](db-classes#id).

<br>

### classBak

The class bak value stored for this record.

<br>

### subClass

The sub class value stored for this record.

<br>

### subClassBak

The sub class bak value stored for this record.

<br>

### soundOverrideSubclass

The sound override subclass value stored for this record.

<br>

### subSubClass

The sub sub class value stored for this record.

<br>

### name_locN
<br>

### description_locN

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

### iconId

The icon identifier for this record. References [icons.id](db-icons#id).

<br>

### displayId

Identifier for the associated display record.

<br>

### spellVisualId

Identifier for the associated spell visual record.

<br>

### itemVisualId

Identifier for the associated item visual record.

<br>

### quality

The quality value for this record.

<br>

### flags

The bit flags for this record.

<br>

### flagsExtra

Bit flags controlling extra; interpretation depends on the consuming game-data field.

<br>

### buyCount

The buy count value stored for this record.

<br>

### buyPrice

The buy price value stored for this record.

<br>

### sellPrice

The sell price value stored for this record.

<br>

### repairPrice

The repair price value stored for this record.

<br>

### slot

The slot number for this record.

<br>

### slotBak

The slot bak value stored for this record.

<br>

### requiredClass

The required class value stored for this record.

<br>

### requiredRace

The required race value stored for this record.

<br>

### itemLevel

The item level value stored for this record.

<br>

### requiredLevel

The required level value stored for this record.

<br>

### requiredSkill

The required skill value stored for this record.

<br>

### requiredSkillRank

The required skill rank value stored for this record.

<br>

### requiredSpell

The required spell value stored for this record.

<br>

### requiredHonorRank

The required honor rank value stored for this record.

<br>

### requiredCityRank

The required city rank value stored for this record.

<br>

### requiredFaction

The required faction value stored for this record.

<br>

### requiredFactionRank

The required faction rank value stored for this record.

<br>

### maxCount

The maximum count allowed for this record.

<br>

### cuFlags

see defines.php for flags

<br>

### model

The model value stored for this record.

<br>

### stackable

The stackable value stored for this record.

<br>

### slots

The slots value stored for this record.

<br>

### statType[1-10]

These fields store the indexed stat type values for indices 1 through 10.

<br>

### statValue[1-10]

These fields store the indexed stat value values for indices 1 through 10.

<br>

### scalingStatDistribution

The scaling stat distribution value stored for this record.

<br>

### scalingStatValue

The scaling stat value value stored for this record.

<br>

### dmgMin[1-2]

These fields store the indexed dmg min values for indices 1 through 2.

<br>

### dmgMax[1-2]

These fields store the indexed dmg max values for indices 1 through 2.

<br>

### dmgType[1-2]

These fields store the indexed dmg type values for indices 1 through 2.

<br>

### delay

The delay value stored for this record.

<br>

### armor

The armor value stored for this record.

<br>

### armorDamageModifier

The armor damage modifier value stored for this record.

<br>

### block

The block value stored for this record.

<br>

### resHoly
<br>

### resFire
<br>

### resNature
<br>

### resFrost
<br>

### resShadow
<br>

### resArcane

The magic school resistance value stored for this record.

<br>

### ammoType

The ammo type value stored for this record.

<br>

### rangedModRange

The ranged mod range value stored for this record.

<br>

### spellId[1-5]

These fields store the indexed spell id values for indices 1 through 5. References [spell.id](db-spell#id).

<br>

### spellTrigger[1-5]

These fields store the indexed spell trigger values for indices 1 through 5.

<br>

### spellCharges[1-5]

These fields store the indexed spell charges values for indices 1 through 5.

<br>

### spellppmRate[1-5]

These fields store the indexed spellppm rate values for indices 1 through 5.

<br>

### spellCooldown[1-5]

These fields store the indexed spell cooldown values for indices 1 through 5.

<br>

### spellCategory[1-5]

These fields store the indexed spell category values for indices 1 through 5.

<br>

### spellCategoryCooldown[1-5]

These fields store the indexed spell category cooldown values for indices 1 through 5.

<br>

### bonding

The bonding value stored for this record.

<br>

### pageTextId

Identifier for the associated page text record.

<br>

### languageId

Identifier for the associated language record.

<br>

### startQuest

The start quest value stored for this record.

<br>

### lockId

Identifier for the associated lock record.

<br>

### material

The material value stored for this record.

<br>

### randomEnchant

The random enchant value stored for this record.

<br>

### itemset

The itemset value stored for this record.

<br>

### durability

The durability value stored for this record.

<br>

### area

The area value stored for this record.

<br>

### map

The map identifier for this record.

<br>

### bagFamily

The bag family value stored for this record.

<br>

### totemCategory

The totem category value stored for this record.

<br>

### socketColor[1-3]

These fields store the indexed socket color values for indices 1 through 3.

<br>

### socketContent[1-3]

These fields store the indexed socket content values for indices 1 through 3.

<br>

### socketBonus

The socket bonus value stored for this record.

<br>

### gemColorMask

Bit flags controlling gem color; interpretation depends on the consuming game-data field.

<br>

### requiredDisenchantSkill

The required disenchant skill value stored for this record.

<br>

### disenchantId

Identifier for the associated disenchant record.

<br>

### duration

The duration for this record.

<br>

### itemLimitCategory

The item limit category value stored for this record.

<br>

### eventId

Identifier for the associated event record.

<br>

### scriptName

The script name value stored for this record.

<br>

### foodType

The food type value stored for this record.

<br>

### gemEnchantmentId

Identifier for the associated gem enchantment record.

<br>

### minMoneyLoot

The minimum money loot allowed for this record.

<br>

### maxMoneyLoot

The maximum money loot allowed for this record.

<br>

### pickUpSoundId

Identifier for the associated pick up sound record. References [sounds.id](db-sounds#id).

<br>

### dropDownSoundId

Identifier for the associated drop down sound record. References [sounds.id](db-sounds#id).

<br>

### sheatheSoundId

Identifier for the associated sheathe sound record. References [sounds.id](db-sounds#id).

<br>

### unsheatheSoundId

Identifier for the associated unsheathe sound record. References [sounds.id](db-sounds#id).

<br>

### flagsCustom

Bit flags controlling custom; interpretation depends on the consuming game-data field.

## Indexes

- **PRIMARY KEY:** `id`
- **idx_model (KEY):** `displayId`
- **idx_faction (KEY):** `requiredFaction`
- **idx_spell1 (KEY):** `spellId1`
- **idx_spell2 (KEY):** `spellId2`
- **idx_spell3 (KEY):** `spellId3`
- **idx_spell4 (KEY):** `spellId4`
- **idx_spell5 (KEY):** `spellId5`
- **idx_trigger1 (KEY):** `spellTrigger1`
- **idx_trigger2 (KEY):** `spellTrigger2`
- **idx_trigger3 (KEY):** `spellTrigger3`
- **idx_trigger4 (KEY):** `spellTrigger4`
- **idx_trigger5 (KEY):** `spellTrigger5`
- **idx_reqskill (KEY):** `requiredSkill`
- **idx_name0 (KEY):** `name_loc0`
- **idx_name2 (KEY):** `name_loc2`
- **idx_name3 (KEY):** `name_loc3`
- **idx_name4 (KEY):** `name_loc4`
- **idx_name6 (KEY):** `name_loc6`
- **idx_name8 (KEY):** `name_loc8`
- **idx_itemset (KEY):** `itemset`
- **idx_icon (KEY):** `iconId`
- **idx_class (KEY):** `class`
- **idx_subclass (KEY):** `subClass`

---

[Database table index](database)

# creature

**Table purpose:** Creature game-data records and display properties.

## Rebuild

- **Setup script:** [creature.ss.php](https://github.com/Sarjuuk/aowow/blob/master/setup/tools/sqlgen/creature.ss.php). **Command:** `php aowow --sql=creature`.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `mediumint(8) unsigned` | No | `0` |
| [`cuFlags`](#cuflags) | `int(10) unsigned` | No | `0` |
| [`difficultyEntry1`](#difficultyentry1-3) | `mediumint(8) unsigned` | No | `0` |
| [`difficultyEntry2`](#difficultyentry1-3) | `mediumint(8) unsigned` | No | `0` |
| [`difficultyEntry3`](#difficultyentry1-3) | `mediumint(8) unsigned` | No | `0` |
| [`KillCredit1`](#killcredit1-2) | `int(10) unsigned` | No | `0` |
| [`KillCredit2`](#killcredit1-2) | `int(10) unsigned` | No | `0` |
| [`displayId1`](#displayid1-4) | `mediumint(8) unsigned` | No | `0` |
| [`displayId2`](#displayid1-4) | `mediumint(8) unsigned` | No | `0` |
| [`displayId3`](#displayid1-4) | `mediumint(8) unsigned` | No | `0` |
| [`displayId4`](#displayid1-4) | `mediumint(8) unsigned` | No | `0` |
| [`textureString`](#texturestring) | `varchar(50)` | Yes | `NULL` |
| [`modelId`](#modelid) | `mediumint(9)` | No | `0` |
| [`humanoid`](#humanoid) | `tinyint(3) unsigned` | No | `0` |
| [`iconString`](#iconstring) | `varchar(50)` | Yes | `NULL` |
| [`name_loc0`](#name_locn) | `varchar(100)` | Yes | `NULL` |
| [`name_loc2`](#name_locn) | `varchar(100)` | Yes | `NULL` |
| [`name_loc3`](#name_locn) | `varchar(100)` | Yes | `NULL` |
| [`name_loc4`](#name_locn) | `varchar(100)` | Yes | `NULL` |
| [`name_loc6`](#name_locn) | `varchar(100)` | Yes | `NULL` |
| [`name_loc8`](#name_locn) | `varchar(100)` | Yes | `NULL` |
| [`subname_loc0`](#subname_locn) | `varchar(100)` | Yes | `NULL` |
| [`subname_loc2`](#subname_locn) | `varchar(100)` | Yes | `NULL` |
| [`subname_loc3`](#subname_locn) | `varchar(100)` | Yes | `NULL` |
| [`subname_loc4`](#subname_locn) | `varchar(100)` | Yes | `NULL` |
| [`subname_loc6`](#subname_locn) | `varchar(100)` | Yes | `NULL` |
| [`subname_loc8`](#subname_locn) | `varchar(100)` | Yes | `NULL` |
| [`minLevel`](#minlevel) | `tinyint(3) unsigned` | No | `1` |
| [`maxLevel`](#maxlevel) | `tinyint(3) unsigned` | No | `1` |
| [`exp`](#exp) | `smallint(6)` | No | `0` |
| [`faction`](#faction) | `smallint(5) unsigned` | No | `0` |
| [`npcflag`](#npcflag) | `int(10) unsigned` | No | `0` |
| [`rank`](#rank) | `tinyint(3) unsigned` | No | `0` |
| [`dmgSchool`](#dmgschool) | `tinyint(4)` | No | `0` |
| [`dmgMultiplier`](#dmgmultiplier) | `float` | No | `1` |
| [`atkSpeed`](#atkspeed) | `int(10) unsigned` | No | `0` |
| [`rngAtkSpeed`](#rngatkspeed) | `int(10) unsigned` | No | `0` |
| [`mleVariance`](#mlevariance) | `float` | No | `1` |
| [`rngVariance`](#rngvariance) | `float` | No | `1` |
| [`unitClass`](#unitclass) | `tinyint(3) unsigned` | No | `0` |
| [`unitFlags`](#unitflags) | `int(10) unsigned` | No | `0` |
| [`unitFlags2`](#unitflags2) | `int(10) unsigned` | No | `0` |
| [`dynamicFlags`](#dynamicflags) | `int(10) unsigned` | No | `0` |
| [`pvpFlags`](#pvpflags) | `int(10) unsigned` | No | `0` |
| [`family`](#family) | `tinyint(4)` | No | `0` |
| [`trainerType`](#trainertype) | `tinyint(4)` | No | `0` |
| [`trainerRequirement`](#trainerrequirement) | `smallint(5) unsigned` | No | `0` |
| [`dmgMin`](#dmgmin) | `float unsigned` | No | `0` |
| [`dmgMax`](#dmgmax) | `float unsigned` | No | `0` |
| [`mleAtkPwrMin`](#mleatkpwrmin) | `smallint(5) unsigned` | No | `0` |
| [`mleAtkPwrMax`](#mleatkpwrmax) | `smallint(5) unsigned` | No | `0` |
| [`rngAtkPwrMin`](#rngatkpwrmin) | `smallint(5) unsigned` | No | `0` |
| [`rngAtkPwrMax`](#rngatkpwrmax) | `smallint(5) unsigned` | No | `0` |
| [`type`](#type) | `tinyint(3) unsigned` | No | `0` |
| [`typeFlags`](#typeflags) | `int(10) unsigned` | No | `0` |
| [`lootId`](#lootid) | `mediumint(8) unsigned` | No | `0` |
| [`pickpocketLootId`](#pickpocketlootid) | `mediumint(8) unsigned` | No | `0` |
| [`skinLootId`](#skinlootid) | `mediumint(8) unsigned` | No | `0` |
| [`spell1`](#spell1-8) | `mediumint(8) unsigned` | No | `0` |
| [`spell2`](#spell1-8) | `mediumint(8) unsigned` | No | `0` |
| [`spell3`](#spell1-8) | `mediumint(8) unsigned` | No | `0` |
| [`spell4`](#spell1-8) | `mediumint(8) unsigned` | No | `0` |
| [`spell5`](#spell1-8) | `mediumint(8) unsigned` | No | `0` |
| [`spell6`](#spell1-8) | `mediumint(8) unsigned` | No | `0` |
| [`spell7`](#spell1-8) | `mediumint(8) unsigned` | No | `0` |
| [`spell8`](#spell1-8) | `mediumint(8) unsigned` | No | `0` |
| [`petSpellDataId`](#petspelldataid) | `mediumint(8) unsigned` | No | `0` |
| [`vehicleId`](#vehicleid) | `mediumint(8) unsigned` | No | `0` |
| [`minGold`](#mingold) | `mediumint(8) unsigned` | No | `0` |
| [`maxGold`](#maxgold) | `mediumint(8) unsigned` | No | `0` |
| [`healthMin`](#healthmin) | `int(10) unsigned` | No | `1` |
| [`healthMax`](#healthmax) | `int(10) unsigned` | No | `1` |
| [`manaMin`](#manamin) | `int(10) unsigned` | No | `1` |
| [`manaMax`](#manamax) | `int(10) unsigned` | No | `1` |
| [`armorMin`](#armormin) | `mediumint(8) unsigned` | No | `1` |
| [`armorMax`](#armormax) | `mediumint(8) unsigned` | No | `1` |
| [`resistance1`](#resistance1-6) | `smallint(6)` | No | `0` |
| [`resistance2`](#resistance1-6) | `smallint(6)` | No | `0` |
| [`resistance3`](#resistance1-6) | `smallint(6)` | No | `0` |
| [`resistance4`](#resistance1-6) | `smallint(6)` | No | `0` |
| [`resistance5`](#resistance1-6) | `smallint(6)` | No | `0` |
| [`resistance6`](#resistance1-6) | `smallint(6)` | No | `0` |
| [`racialLeader`](#racialleader) | `tinyint(3) unsigned` | No | `0` |
| [`mechanicImmuneMask`](#mechanicimmunemask) | `int(10) unsigned` | No | `0` |
| [`schoolImmuneMask`](#schoolimmunemask) | `int(10) unsigned` | No | `0` |
| [`flagsExtra`](#flagsextra) | `int(10) unsigned` | No | `0` |
| [`ScriptOrAI`](#scriptorai) | `varchar(64)` | Yes | `NULL` |
| [`StringId`](#stringid) | `varchar(64)` | Yes | `NULL` |

## Description

### id

The row identifier for this record.

<br>

### cuFlags

see defines.php for flags

<br>

### difficultyEntry[1-3]

These fields store the indexed difficulty entry values for indices 1 through 3.

<br>

### KillCredit[1-2]

These fields store the indexed kill credit values for indices 1 through 2.

<br>

### displayId[1-4]

These fields store the indexed display id values for indices 1 through 4.

<br>

### textureString

The texture string value stored for this record.

<br>

### modelId

Identifier for the associated model record.

<br>

### humanoid

The humanoid value stored for this record.

<br>

### iconString

first texture of first model for search (up to 11 other skins omitted..)

<br>

### name_locN
<br>

### subname_locN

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

### minLevel

The minimum level allowed for this record.

<br>

### maxLevel

The maximum level allowed for this record.

<br>

### exp

The exp value stored for this record.

<br>

### faction

The faction identifier for this record.

<br>

### npcflag

Bit flags controlling npc; interpretation depends on the consuming game-data field.

<br>

### rank

The rank or ordering value for this record.

<br>

### dmgSchool

The dmg school value stored for this record.

<br>

### dmgMultiplier

The dmg multiplier value stored for this record.

<br>

### atkSpeed

The atk speed value stored for this record.

<br>

### rngAtkSpeed

The rng atk speed value stored for this record.

<br>

### mleVariance

The mle variance value stored for this record.

<br>

### rngVariance

The rng variance value stored for this record.

<br>

### unitClass

The unit class value stored for this record.

<br>

### unitFlags

Bit flags controlling unit; interpretation depends on the consuming game-data field.

<br>

### unitFlags2

Bit flags controlling unit 2; interpretation depends on the consuming game-data field.

<br>

### dynamicFlags

Bit flags controlling dynamic; interpretation depends on the consuming game-data field.

<br>

### pvpFlags

Bit flags controlling pvp; interpretation depends on the consuming game-data field.

<br>

### family

The family value stored for this record.

<br>

### trainerType

The trainer type value stored for this record.

<br>

### trainerRequirement

The trainer requirement value stored for this record.

<br>

### dmgMin

The dmg min value stored for this record.

<br>

### dmgMax

The dmg max value stored for this record.

<br>

### mleAtkPwrMin

The mle atk pwr min value stored for this record.

<br>

### mleAtkPwrMax

The mle atk pwr max value stored for this record.

<br>

### rngAtkPwrMin

The rng atk pwr min value stored for this record.

<br>

### rngAtkPwrMax

The rng atk pwr max value stored for this record.

<br>

### type

The entity type or category for this record.

<br>

### typeFlags

Bit flags controlling type; interpretation depends on the consuming game-data field.

<br>

### lootId

Identifier for the associated loot record.

<br>

### pickpocketLootId

Identifier for the associated pickpocket loot record.

<br>

### skinLootId

Identifier for the associated skin loot record.

<br>

### spell[1-8]

These fields store the indexed spell values for indices 1 through 8.

<br>

### petSpellDataId

Identifier for the associated pet spell data record.

<br>

### vehicleId

Identifier for the associated vehicle record.

<br>

### minGold

The minimum gold allowed for this record.

<br>

### maxGold

The maximum gold allowed for this record.

<br>

### healthMin

The health min value stored for this record.

<br>

### healthMax

The health max value stored for this record.

<br>

### manaMin

The mana min value stored for this record.

<br>

### manaMax

The mana max value stored for this record.

<br>

### armorMin

The armor min value stored for this record.

<br>

### armorMax

The armor max value stored for this record.

<br>

### resistance[1-6]

These fields store the indexed resistance values for indices 1 through 6.

<br>

### racialLeader

The racial leader value stored for this record.

<br>

### mechanicImmuneMask

Bit flags controlling mechanic immune; interpretation depends on the consuming game-data field.

<br>

### schoolImmuneMask

Bit flags controlling school immune; interpretation depends on the consuming game-data field.

<br>

### flagsExtra

Bit flags controlling extra; interpretation depends on the consuming game-data field.

<br>

### ScriptOrAI

The script or ai value stored for this record.

<br>

### StringId

Identifier for the associated string record.

## Indexes

- **PRIMARY KEY:** `id`
- **difficultyEntry1 (KEY):** `difficultyEntry1`
- **difficultyEntry2 (KEY):** `difficultyEntry2`
- **difficultyEntry3 (KEY):** `difficultyEntry3`
- **idx_loot (KEY):** `lootId`
- **idx_pickpocketloot (KEY):** `pickpocketLootId`
- **idx_skinloot (KEY):** `skinLootId`
- **idx_trainer (KEY):** `trainerType`
- **idx_trainerrequirement (KEY):** `trainerRequirement`
- **idx_name0 (KEY):** `name_loc0`
- **idx_name2 (KEY):** `name_loc2`
- **idx_name3 (KEY):** `name_loc3`
- **idx_name4 (KEY):** `name_loc4`
- **idx_name6 (KEY):** `name_loc6`
- **idx_name8 (KEY):** `name_loc8`
- **idx_spell1 (KEY):** `spell1`
- **idx_spell2 (KEY):** `spell2`
- **idx_spell3 (KEY):** `spell3`
- **idx_spell4 (KEY):** `spell4`
- **idx_spell5 (KEY):** `spell5`
- **idx_spell6 (KEY):** `spell6`
- **idx_spell7 (KEY):** `spell7`
- **idx_spell8 (KEY):** `spell8`

---

[Database table index](database)

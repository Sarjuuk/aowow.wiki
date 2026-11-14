# objects

**Table purpose:** Stores objects data used by Aowow.

## Rebuild

- **Setup script:** [objects.ss.php](https://github.com/Sarjuuk/aowow/blob/master/setup/tools/sqlgen/objects.ss.php). **Command:** `php aowow --sql=objects`.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `mediumint(8) unsigned` | No | `0` |
| [`type`](#type) | `tinyint(3) unsigned` | No | `0` |
| [`typeCat`](#typecat) | `tinyint(4)` | No | `0` |
| [`event`](#event) | `smallint(5) unsigned` | No | `0` |
| [`displayId`](#displayid) | `mediumint(8) unsigned` | No | `0` |
| [`name_loc0`](#name_locn) | `varchar(100)` | Yes | `NULL` |
| [`name_loc2`](#name_locn) | `varchar(100)` | Yes | `NULL` |
| [`name_loc3`](#name_locn) | `varchar(100)` | Yes | `NULL` |
| [`name_loc4`](#name_locn) | `varchar(100)` | Yes | `NULL` |
| [`name_loc6`](#name_locn) | `varchar(100)` | Yes | `NULL` |
| [`name_loc8`](#name_locn) | `varchar(100)` | Yes | `NULL` |
| [`faction`](#faction) | `smallint(5) unsigned` | No | `0` |
| [`flags`](#flags) | `int(10) unsigned` | No | `0` |
| [`cuFlags`](#cuflags) | `int(10) unsigned` | No | `0` |
| [`lootId`](#lootid) | `mediumint(8) unsigned` | No | `0` |
| [`lockId`](#lockid) | `smallint(5) unsigned` | No | `0` |
| [`reqSkill`](#reqskill) | `smallint(5) unsigned` | No | `0` |
| [`pageTextId`](#pagetextid) | `smallint(5) unsigned` | No | `0` |
| [`linkedTrap`](#linkedtrap) | `mediumint(8) unsigned` | No | `0` |
| [`reqQuest`](#reqquest) | `mediumint(9)` | No | `0` |
| [`spellFocusId`](#spellfocusid) | `smallint(5) unsigned` | No | `0` |
| [`onUseSpell`](#onusespell) | `mediumint(8) unsigned` | No | `0` |
| [`onSuccessSpell`](#onsuccessspell) | `mediumint(8) unsigned` | No | `0` |
| [`auraSpell`](#auraspell) | `mediumint(8) unsigned` | No | `0` |
| [`triggeredSpell`](#triggeredspell) | `mediumint(8) unsigned` | No | `0` |
| [`miscInfo`](#miscinfo) | `varchar(128)` | No | `—` |
| [`ScriptOrAI`](#scriptorai) | `varchar(64)` | Yes | `NULL` |
| [`StringId`](#stringid) | `varchar(64)` | Yes | `NULL` |

## Description

### id

The row identifier for this record.

### type

The entity type or category for this record.

### typeCat

The type cat value stored for this record.

### event

The event value stored for this record.

### displayId

Identifier for the associated display record.

### name_locN

Fields store localized values for their corresponding base fields. The numeric suffix identifies the locale:

| Locale ID | Locale code |
|:-:|:-:|
| 0 | `enUS` |
| 2 | `frFR` |
| 3 | `deDE` |
| 4 | `zhCN` |
| 6 | `esES` |
| 8 | `ruRU` |

### faction

The faction identifier for this record.

### flags

The bit flags for this record.

### cuFlags

see defines.php for flags

### lootId

Identifier for the associated loot record.

### lockId

Identifier for the associated lock record.

### reqSkill

The req skill value stored for this record.

### pageTextId

Identifier for the associated page text record.

### linkedTrap

The linked trap value stored for this record.

### reqQuest

The req quest value stored for this record.

### spellFocusId

Identifier for the associated spell focus record.

### onUseSpell

The on use spell value stored for this record.

### onSuccessSpell

The on success spell value stored for this record.

### auraSpell

The aura spell value stored for this record.

### triggeredSpell

The triggered spell value stored for this record.

### miscInfo

The misc info value stored for this record.

### ScriptOrAI

The script or ai value stored for this record.

### StringId

Identifier for the associated string record.

## Indexes

- **PRIMARY KEY:** `id`
- **idx_onusespell (KEY):** `onUseSpell`
- **idx_onsuccessspell (KEY):** `onSuccessSpell`
- **idx_auraspell (KEY):** `auraSpell`
- **idx_triggeredspell (KEY):** `triggeredSpell`
- **idx_name0 (KEY):** `name_loc0`
- **idx_name2 (KEY):** `name_loc2`
- **idx_name3 (KEY):** `name_loc3`
- **idx_name4 (KEY):** `name_loc4`
- **idx_name6 (KEY):** `name_loc6`
- **idx_name8 (KEY):** `name_loc8`

---

[Database table index](../database.md)

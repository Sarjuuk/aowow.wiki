# pet

**Table purpose:** Stores pet data used by Aowow.

## Rebuild

- **Setup script:** [pet.ss.php](https://github.com/Sarjuuk/aowow/blob/master/setup/tools/sqlgen/pet.ss.php). **Command:** `php aowow --sql=pet`.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `int(11)` | No | `—` |
| [`category`](#category) | `mediumint(9)` | No | `—` |
| [`cuFlags`](#cuflags) | `int(10) unsigned` | No | `0` |
| [`minLevel`](#minlevel) | `smallint(6)` | No | `—` |
| [`maxLevel`](#maxlevel) | `smallint(6)` | No | `—` |
| [`foodMask`](#foodmask) | `int(11)` | No | `—` |
| [`type`](#type) | `tinyint(4)` | No | `—` |
| [`exotic`](#exotic) | `tinyint(4)` | No | `—` |
| [`expansion`](#expansion) | `tinyint(4)` | No | `—` |
| [`name_loc0`](#name_locn) | `varchar(64)` | Yes | `NULL` |
| [`name_loc2`](#name_locn) | `varchar(64)` | Yes | `NULL` |
| [`name_loc3`](#name_locn) | `varchar(64)` | Yes | `NULL` |
| [`name_loc4`](#name_locn) | `varchar(64)` | Yes | `NULL` |
| [`name_loc6`](#name_locn) | `varchar(64)` | Yes | `NULL` |
| [`name_loc8`](#name_locn) | `varchar(64)` | Yes | `NULL` |
| [`iconId`](#iconid) | `smallint(5) unsigned` | No | `0` |
| [`skillLineId`](#skilllineid) | `mediumint(9)` | No | `—` |
| [`spellId1`](#spellid1-4) | `mediumint(9)` | No | `—` |
| [`spellId2`](#spellid1-4) | `mediumint(9)` | No | `—` |
| [`spellId3`](#spellid1-4) | `mediumint(9)` | No | `—` |
| [`spellId4`](#spellid1-4) | `mediumint(9)` | No | `—` |
| [`armor`](#armor) | `mediumint(9)` | No | `—` |
| [`damage`](#damage) | `mediumint(9)` | No | `—` |
| [`health`](#health) | `mediumint(9)` | No | `—` |

## Description

### id

The row identifier for this record.

### category

The category identifier for this record.

### cuFlags

see defines.php for flags

### minLevel

The minimum level allowed for this record.

### maxLevel

The maximum level allowed for this record.

### foodMask

Bit flags controlling food; interpretation depends on the consuming game-data field.

### type

The entity type or category for this record.

### exotic

The exotic value stored for this record.

### expansion

The expansion value stored for this record.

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

### iconId

The icon identifier for this record. References [icons.id](icons.md#id).

### skillLineId

Identifier for the associated skill line record. References [skillline.id](skillline.md#id).

### `spellId[1-4]`

These fields store the indexed spell id values for indices 1 through 4. References [spell.id](spell.md#id).

### armor

The armor value stored for this record.

### damage

The damage value for this record.

### health

The health value for this record.

## Indexes

- **PRIMARY KEY:** `id`
- **iconId (KEY):** `iconId`

---

[Database table index](../database.md)

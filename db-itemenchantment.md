# itemenchantment

**Table purpose:** Stores itemenchantment data used by Aowow.

## Rebuild

- **Setup script:** [itemenchantment.ss.php](https://github.com/Sarjuuk/aowow/blob/master/setup/tools/sqlgen/itemenchantment.ss.php). **Command:** `php aowow --sql=itemenchantment`.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `smallint(5) unsigned` | No | `—` |
| [`charges`](#charges) | `tinyint(3) unsigned` | No | `—` |
| [`cuFlags`](#cuflags) | `int(10) unsigned` | No | `0` |
| [`procChance`](#procchance) | `tinyint(3) unsigned` | No | `—` |
| [`ppmRate`](#ppmrate) | `float` | No | `—` |
| [`type1`](#type1-3) | `tinyint(3) unsigned` | No | `—` |
| [`type2`](#type1-3) | `tinyint(3) unsigned` | No | `—` |
| [`type3`](#type1-3) | `tinyint(3) unsigned` | No | `—` |
| [`amount1`](#amount1-3) | `smallint(6)` | No | `—` |
| [`amount2`](#amount1-3) | `smallint(6)` | No | `—` |
| [`amount3`](#amount1-3) | `smallint(6)` | No | `—` |
| [`object1`](#object1-3) | `mediumint(8) unsigned` | No | `—` |
| [`object2`](#object1-3) | `mediumint(8) unsigned` | No | `—` |
| [`object3`](#object1-3) | `smallint(5) unsigned` | No | `—` |
| [`name_loc0`](#name_locn) | `varchar(65)` | Yes | `NULL` |
| [`name_loc2`](#name_locn) | `varchar(91)` | Yes | `NULL` |
| [`name_loc3`](#name_locn) | `varchar(84)` | Yes | `NULL` |
| [`name_loc4`](#name_locn) | `varchar(84)` | Yes | `NULL` |
| [`name_loc6`](#name_locn) | `varchar(89)` | Yes | `NULL` |
| [`name_loc8`](#name_locn) | `varchar(96)` | Yes | `NULL` |
| [`itemVisualId`](#itemvisualid) | `smallint(5) unsigned` | No | `—` |
| [`conditionId`](#conditionid) | `tinyint(3) unsigned` | No | `—` |
| [`skillLine`](#skillline) | `smallint(5) unsigned` | No | `—` |
| [`skillLevel`](#skilllevel) | `smallint(5) unsigned` | No | `—` |
| [`requiredLevel`](#requiredlevel) | `tinyint(3) unsigned` | No | `—` |

## Description

### id

The row identifier for this record.

<br>

### charges

The charges value stored for this record.

<br>

### cuFlags

see defines.php for flags

<br>

### procChance

The proc chance value stored for this record.

<br>

### ppmRate

The ppm rate value stored for this record.

<br>

### type[1-3]

These fields store the indexed type values for indices 1 through 3.

<br>

### amount[1-3]

These fields store the indexed amount values for indices 1 through 3.

<br>

### object[1-3]

These fields store the indexed object values for indices 1 through 3.

<br>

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

<br>

### itemVisualId

Identifier for the associated item visual record.

<br>

### conditionId

Identifier for the associated condition record.

<br>

### skillLine

The skill line value stored for this record. References [skillline.id](db-skillline#id).

<br>

### skillLevel

The skill level value stored for this record.

<br>

### requiredLevel

The required level value stored for this record.

## Indexes

- **PRIMARY KEY:** `id`

---

[Database table index](database)

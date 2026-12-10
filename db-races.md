# races

**Table purpose:** Stores races data used by Aowow.

## Rebuild

- **Setup script:** [races.ss.php](https://github.com/Sarjuuk/aowow/blob/master/setup/tools/sqlgen/races.ss.php). **Command:** `php aowow --sql=races`.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `int(10) unsigned` | No | `—` |
| [`classMask`](#classmask) | `smallint(5) unsigned` | No | `—` |
| [`flags`](#flags) | `tinyint(3) unsigned` | No | `—` |
| [`cuFlags`](#cuflags) | `int(10) unsigned` | No | `0` |
| [`factionId`](#factionid) | `smallint(6)` | No | `—` |
| [`startAreaId`](#startareaid) | `smallint(6)` | No | `—` |
| [`leader`](#leader) | `mediumint(8) unsigned` | No | `—` |
| [`baseLanguage`](#baselanguage) | `tinyint(3) unsigned` | No | `—` |
| [`side`](#side) | `tinyint(3) unsigned` | No | `—` |
| [`fileString`](#filestring) | `varchar(64)` | Yes | `NULL` |
| [`iconId0`](#iconid0-1) | `smallint(5) unsigned` | No | `0` |
| [`iconId1`](#iconid0-1) | `smallint(5) unsigned` | No | `0` |
| [`name_loc0`](#name_locn) | `varchar(64)` | Yes | `NULL` |
| [`name_loc2`](#name_locn) | `varchar(64)` | Yes | `NULL` |
| [`name_loc3`](#name_locn) | `varchar(64)` | Yes | `NULL` |
| [`name_loc4`](#name_locn) | `varchar(64)` | Yes | `NULL` |
| [`name_loc6`](#name_locn) | `varchar(64)` | Yes | `NULL` |
| [`name_loc8`](#name_locn) | `varchar(64)` | Yes | `NULL` |
| [`expansion`](#expansion) | `int(11)` | No | `—` |

## Description

### id

The row identifier for this record.

<br>

### classMask

Bit flags controlling class; interpretation depends on the consuming game-data field.

<br>

### flags

The bit flags for this record.

<br>

### cuFlags

see defines.php for flags

<br>

### factionId

Identifier for the associated faction record. References [factions.id](db-factions#id).

<br>

### startAreaId

Identifier for the associated start area record. References [zones.id](db-zones#id).

<br>

### leader

The leader value stored for this record.

<br>

### baseLanguage

The base language value stored for this record.

<br>

### side

The side value stored for this record.

<br>

### fileString

The file string value stored for this record.

<br>

### iconId[0-1]

Index-specific meanings: 0: male icon; 1: female icon.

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

### expansion

The expansion value stored for this record.

## Indexes

- **PRIMARY KEY:** `id`

---

[Database table index](database)

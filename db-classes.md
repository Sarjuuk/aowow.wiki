# classes

**Table purpose:** Stores classes data used by Aowow.

## Rebuild

- **Setup script:** [classes.ss.php](https://github.com/Sarjuuk/aowow/blob/master/setup/tools/sqlgen/classes.ss.php). **Command:** `php aowow --sql=classes`.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `int(11)` | No | `—` |
| [`fileString`](#filestring) | `varchar(128)` | Yes | `NULL` |
| [`iconId`](#iconid) | `smallint(5) unsigned` | No | `0` |
| [`name_loc0`](#name_locn) | `varchar(128)` | Yes | `NULL` |
| [`name_loc2`](#name_locn) | `varchar(128)` | Yes | `NULL` |
| [`name_loc3`](#name_locn) | `varchar(128)` | Yes | `NULL` |
| [`name_loc4`](#name_locn) | `varchar(128)` | Yes | `NULL` |
| [`name_loc6`](#name_locn) | `varchar(128)` | Yes | `NULL` |
| [`name_loc8`](#name_locn) | `varchar(128)` | Yes | `NULL` |
| [`powerType`](#powertype) | `tinyint(4)` | No | `0` |
| [`raceMask`](#racemask) | `int(11)` | No | `0` |
| [`roles`](#roles) | `int(11)` | No | `0` |
| [`skills`](#skills) | `varchar(32)` | No | `''` |
| [`flags`](#flags) | `mediumint(9)` | No | `0` |
| [`cuFlags`](#cuflags) | `int(10) unsigned` | No | `0` |
| [`weaponTypeMask`](#weapontypemask) | `int(11)` | No | `0` |
| [`armorTypeMask`](#armortypemask) | `int(11)` | No | `0` |
| [`expansion`](#expansion) | `tinyint(4)` | No | `0` |

## Description

### id

The row identifier for this record.

<br>

### fileString

The file string value stored for this record.

<br>

### iconId

The icon identifier for this record. References [icons.id](db-icons#id).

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

### powerType

The power type value stored for this record.

<br>

### raceMask

Bit flags controlling race; interpretation depends on the consuming game-data field.

<br>

### roles

The roles value stored for this record.

<br>

### skills

The skills value stored for this record.

<br>

### flags

The bit flags for this record.

<br>

### cuFlags

see defines.php for flags

<br>

### weaponTypeMask

Bit flags controlling weapon type; interpretation depends on the consuming game-data field.

<br>

### armorTypeMask

Bit flags controlling armor type; interpretation depends on the consuming game-data field.

<br>

### expansion

The expansion value stored for this record.

## Indexes

- **PRIMARY KEY:** `id`

---

[Database table index](database)

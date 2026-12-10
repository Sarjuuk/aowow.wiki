# holidays

**Table purpose:** Stores holidays data used by Aowow.

## Rebuild

- **Setup script:** [holidays.ss.php](https://github.com/Sarjuuk/aowow/blob/master/setup/tools/sqlgen/holidays.ss.php). **Command:** `php aowow --sql=holidays`.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `smallint(5) unsigned` | No | `—` |
| [`bossCreature`](#bosscreature) | `mediumint(8) unsigned` | No | `0` |
| [`achievementCatOrId`](#achievementcatorid) | `mediumint(9)` | No | `0` |
| [`name_loc0`](#name_locn) | `varchar(36)` | Yes | `NULL` |
| [`name_loc2`](#name_locn) | `varchar(42)` | Yes | `NULL` |
| [`name_loc3`](#name_locn) | `varchar(36)` | Yes | `NULL` |
| [`name_loc4`](#name_locn) | `varchar(36)` | Yes | `NULL` |
| [`name_loc6`](#name_locn) | `varchar(49)` | Yes | `NULL` |
| [`name_loc8`](#name_locn) | `varchar(29)` | Yes | `NULL` |
| [`description_loc0`](#description_locn) | `text` | Yes | `NULL` |
| [`description_loc2`](#description_locn) | `text` | Yes | `NULL` |
| [`description_loc3`](#description_locn) | `text` | Yes | `NULL` |
| [`description_loc4`](#description_locn) | `text` | Yes | `NULL` |
| [`description_loc6`](#description_locn) | `text` | Yes | `NULL` |
| [`description_loc8`](#description_locn) | `text` | Yes | `NULL` |
| [`looping`](#looping) | `tinyint(4)` | No | `—` |
| [`scheduleType`](#scheduletype) | `tinyint(4)` | No | `—` |
| [`textureString`](#texturestring) | `varchar(30)` | No | `''` |
| [`iconId`](#iconid) | `smallint(5) unsigned` | No | `0` |

## Description

### id

The row identifier for this record.

<br>

### bossCreature

The boss creature value stored for this record.

<br>

### achievementCatOrId

Identifier for the associated achievement cat or record.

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

### looping

The looping value stored for this record.

<br>

### scheduleType

The schedule type value stored for this record.

<br>

### textureString

The texture string value stored for this record.

<br>

### iconId

The icon identifier for this record. References [icons.id](db-icons#id).

## Indexes

- **PRIMARY KEY:** `id`

---

[Database table index](database)

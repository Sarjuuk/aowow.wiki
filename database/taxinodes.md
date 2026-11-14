# taxinodes

**Table purpose:** Stores taxinodes data used by Aowow.

## Rebuild

- **Setup script:** [taxi.ss.php](https://github.com/Sarjuuk/aowow/blob/master/setup/tools/sqlgen/taxi.ss.php). **Command:** `php aowow --sql=taxi`.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `smallint(5) unsigned` | No | `—` |
| [`mapId`](#mapid) | `smallint(5) unsigned` | No | `—` |
| [`mapX`](#mapx) | `float unsigned` | No | `—` |
| [`mapY`](#mapy) | `float unsigned` | No | `—` |
| [`areaId`](#areaid) | `smallint(5) unsigned` | No | `—` |
| [`areaX`](#areax) | `float unsigned` | No | `—` |
| [`areaY`](#areay) | `float unsigned` | No | `—` |
| [`type`](#type) | `enum('NPC','GOBJECT')` | No | `—` |
| [`typeId`](#typeid) | `mediumint(8) unsigned` | No | `—` |
| [`reactA`](#reacta) | `tinyint(4)` | No | `—` |
| [`reactH`](#reacth) | `tinyint(4)` | No | `—` |
| [`name_loc0`](#name_locn) | `varchar(59)` | Yes | `NULL` |
| [`name_loc2`](#name_locn) | `varchar(84)` | Yes | `NULL` |
| [`name_loc3`](#name_locn) | `varchar(61)` | Yes | `NULL` |
| [`name_loc4`](#name_locn) | `varchar(59)` | Yes | `NULL` |
| [`name_loc6`](#name_locn) | `varchar(89)` | Yes | `NULL` |
| [`name_loc8`](#name_locn) | `varchar(142)` | Yes | `NULL` |

## Description

### id

The row identifier for this record.

### mapId

The map identifier for this record.

### mapX

The map x value stored for this record.

### mapY

The map y value stored for this record.

### areaId

The area identifier for this record. References [zones.id](zones.md#id).

### areaX

The area x value stored for this record.

### areaY

The area y value stored for this record.

### type

The entity type or category for this record.

### typeId

The identifier of the entity selected by type for this record.

### reactA

The react a value stored for this record.

### reactH

The react h value stored for this record.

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

## Indexes

- **PRIMARY KEY:** `id`

---

[Database table index](../database.md)

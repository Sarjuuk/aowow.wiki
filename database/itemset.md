# itemset

**Table purpose:** Stores itemset data used by Aowow.

## Rebuild

- **Setup script:** [itemset.ss.php](https://github.com/Sarjuuk/aowow/blob/master/setup/tools/sqlgen/itemset.ss.php). **Command:** `php aowow --sql=itemset`.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `int(11)` | No | `—` |
| [`refSetId`](#refsetid) | `int(11)` | No | `—` |
| [`cuFlags`](#cuflags) | `int(10) unsigned` | No | `0` |
| [`name_loc0`](#name_locn) | `varchar(255)` | Yes | `NULL` |
| [`name_loc2`](#name_locn) | `varchar(255)` | Yes | `NULL` |
| [`name_loc3`](#name_locn) | `varchar(255)` | Yes | `NULL` |
| [`name_loc4`](#name_locn) | `varchar(255)` | Yes | `NULL` |
| [`name_loc6`](#name_locn) | `varchar(255)` | Yes | `NULL` |
| [`name_loc8`](#name_locn) | `varchar(255)` | Yes | `NULL` |
| [`item1`](#item1-10) | `mediumint(8) unsigned` | No | `0` |
| [`item2`](#item1-10) | `mediumint(8) unsigned` | No | `0` |
| [`item3`](#item1-10) | `mediumint(8) unsigned` | No | `0` |
| [`item4`](#item1-10) | `mediumint(8) unsigned` | No | `0` |
| [`item5`](#item1-10) | `mediumint(8) unsigned` | No | `0` |
| [`item6`](#item1-10) | `mediumint(8) unsigned` | No | `0` |
| [`item7`](#item1-10) | `mediumint(8) unsigned` | No | `0` |
| [`item8`](#item1-10) | `mediumint(8) unsigned` | No | `0` |
| [`item9`](#item1-10) | `mediumint(8) unsigned` | No | `0` |
| [`item10`](#item1-10) | `mediumint(8) unsigned` | No | `0` |
| [`spell1`](#spell1-8) | `mediumint(8) unsigned` | No | `0` |
| [`spell2`](#spell1-8) | `mediumint(8) unsigned` | No | `0` |
| [`spell3`](#spell1-8) | `mediumint(8) unsigned` | No | `0` |
| [`spell4`](#spell1-8) | `mediumint(8) unsigned` | No | `0` |
| [`spell5`](#spell1-8) | `mediumint(8) unsigned` | No | `0` |
| [`spell6`](#spell1-8) | `mediumint(8) unsigned` | No | `0` |
| [`spell7`](#spell1-8) | `mediumint(8) unsigned` | No | `0` |
| [`spell8`](#spell1-8) | `mediumint(8) unsigned` | No | `0` |
| [`bonus1`](#bonus1-8) | `tinyint(3) unsigned` | No | `0` |
| [`bonus2`](#bonus1-8) | `tinyint(3) unsigned` | No | `0` |
| [`bonus3`](#bonus1-8) | `tinyint(3) unsigned` | No | `0` |
| [`bonus4`](#bonus1-8) | `tinyint(3) unsigned` | No | `0` |
| [`bonus5`](#bonus1-8) | `tinyint(3) unsigned` | No | `0` |
| [`bonus6`](#bonus1-8) | `tinyint(3) unsigned` | No | `0` |
| [`bonus7`](#bonus1-8) | `tinyint(3) unsigned` | No | `0` |
| [`bonus8`](#bonus1-8) | `tinyint(3) unsigned` | No | `0` |
| [`bonusText_loc0`](#bonustext_locn) | `text` | Yes | `NULL` |
| [`bonusText_loc2`](#bonustext_locn) | `text` | Yes | `NULL` |
| [`bonusText_loc3`](#bonustext_locn) | `text` | Yes | `NULL` |
| [`bonusText_loc4`](#bonustext_locn) | `text` | Yes | `NULL` |
| [`bonusText_loc6`](#bonustext_locn) | `text` | Yes | `NULL` |
| [`bonusText_loc8`](#bonustext_locn) | `text` | Yes | `NULL` |
| [`npieces`](#npieces) | `tinyint(4)` | No | `0` |
| [`minLevel`](#minlevel) | `smallint(6)` | No | `0` |
| [`maxLevel`](#maxlevel) | `smallint(6)` | No | `0` |
| [`minReqLevel`](#minreqlevel) | `tinyint(3)` | No | `0` |
| [`maxReqLevel`](#maxreqlevel) | `tinyint(3)` | No | `0` |
| [`expansion`](#expansion) | `tinyint(3)` | No | `0` |
| [`side`](#side) | `tinyint(3)` | No | `0` |
| [`classMask`](#classmask) | `mediumint(9)` | No | `0` |
| [`heroic`](#heroic) | `tinyint(4)` | No | `0` |
| [`quality`](#quality) | `tinyint(4)` | No | `0` |
| [`type`](#type) | `smallint(6)` | No | `0` |
| [`contentGroup`](#contentgroup) | `smallint(6)` | No | `0` |
| [`eventId`](#eventid) | `smallint(5) unsigned` | No | `0` |
| [`skillId`](#skillid) | `smallint(5) unsigned` | No | `0` |
| [`skillLevel`](#skilllevel) | `smallint(5) unsigned` | No | `0` |

## Description

### id

The row identifier for this record.

### refSetId

Identifier for the associated ref set record.

### cuFlags

see defines.php for flags

### name_locN
### bonusText_locN

Fields  store localized values for their corresponding base fields. The numeric suffix identifies the locale:

| Locale ID | Locale code |
|:-:|:-:|
| 0 | `enUS` |
| 2 | `frFR` |
| 3 | `deDE` |
| 4 | `zhCN` |
| 6 | `esES` |
| 8 | `ruRU` |

### item[1-10]

These fields store the indexed item values for indices 1 through 10. References [items.id](items.md#id).

### spell[1-8]

These fields store the indexed spell values for indices 1 through 8.

### bonus[1-8]

These fields store the indexed bonus values for indices 1 through 8.

### npieces

The npieces value stored for this record.

### minLevel

The minimum level allowed for this record.

### maxLevel

The maximum level allowed for this record.

### minReqLevel

The minimum req level allowed for this record.

### maxReqLevel

The maximum req level allowed for this record.

### expansion

The expansion value stored for this record.

### side

The side value stored for this record.

### classMask

Bit flags controlling class; interpretation depends on the consuming game-data field.

### heroic

bool

### quality

The quality value for this record.

### type

g_itemset_types

### contentGroup

g_itemset_notes

### eventId

Identifier for the associated event record.

### skillId

Identifier for the associated skill record.

### skillLevel

The skill level value stored for this record.

## Indexes

- **PRIMARY KEY:** `id`

---

[Database table index](../database.md)

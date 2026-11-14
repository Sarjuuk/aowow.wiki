# zones

**Table purpose:** Zone and instance definitions and map metadata.

## Rebuild

- **Setup script:** [zones.ss.php](https://github.com/Sarjuuk/aowow/blob/master/setup/tools/sqlgen/zones.ss.php). **Command:** `php aowow --sql=zones`.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `smallint(5) unsigned` | No | `—` |
| [`mapId`](#mapid) | `smallint(5) unsigned` | No | `—` |
| [`mapIdBak`](#mapidbak) | `smallint(5) unsigned` | No | `—` |
| [`parentArea`](#parentarea) | `smallint(5) unsigned` | No | `—` |
| [`category`](#category) | `smallint(5) unsigned` | No | `—` |
| [`flags`](#flags) | `int(10) unsigned` | No | `—` |
| [`cuFlags`](#cuflags) | `int(10) unsigned` | No | `0` |
| [`faction`](#faction) | `tinyint(3) unsigned` | No | `—` |
| [`expansion`](#expansion) | `tinyint(3) unsigned` | No | `—` |
| [`type`](#type) | `tinyint(3) unsigned` | No | `—` |
| [`maxPlayer`](#maxplayer) | `tinyint(4)` | No | `—` |
| [`itemLevelReqN`](#itemlevelreqn) | `smallint(5) unsigned` | No | `—` |
| [`itemLevelReqH`](#itemlevelreqh) | `smallint(5) unsigned` | No | `—` |
| [`levelReq`](#levelreq) | `tinyint(3) unsigned` | No | `—` |
| [`levelReqLFG`](#levelreqlfg) | `tinyint(3) unsigned` | No | `—` |
| [`levelHeroic`](#levelheroic) | `tinyint(3) unsigned` | No | `—` |
| [`levelMin`](#levelmin) | `tinyint(3) unsigned` | No | `—` |
| [`levelMax`](#levelmax) | `tinyint(3) unsigned` | No | `—` |
| [`attunementsN`](#attunementsn) | `text` | No | `—` |
| [`attunementsH`](#attunementsh) | `text` | No | `—` |
| [`parentMapId`](#parentmapid) | `smallint(5) unsigned` | No | `—` |
| [`parentX`](#parentx) | `float` | No | `—` |
| [`parentY`](#parenty) | `float` | No | `—` |
| [`name_loc0`](#name_locn) | `varchar(120)` | Yes | `NULL` |
| [`name_loc2`](#name_locn) | `varchar(120)` | Yes | `NULL` |
| [`name_loc3`](#name_locn) | `varchar(120)` | Yes | `NULL` |
| [`name_loc4`](#name_locn) | `varchar(120)` | Yes | `NULL` |
| [`name_loc6`](#name_locn) | `varchar(120)` | Yes | `NULL` |
| [`name_loc8`](#name_locn) | `varchar(120)` | Yes | `NULL` |

## Description

### id

Zone Id

### mapId

Map Identifier

### mapIdBak

The map id bak value stored for this record.

### parentArea

The parent area value stored for this record.

### category

The category identifier for this record.

### flags

The bit flags for this record.

### cuFlags

see defines.php for flags

### faction

The faction identifier for this record.

### expansion

The expansion value stored for this record.

### type

The entity type or category for this record.

### maxPlayer

The maximum player allowed for this record.

### itemLevelReqN

The item level req n value stored for this record.

### itemLevelReqH

The item level req h value stored for this record.

### levelReq

The level req value stored for this record.

### levelReqLFG

The level req lfg value stored for this record.

### levelHeroic

The level heroic value stored for this record.

### levelMin

The level min value stored for this record.

### levelMax

The level max value stored for this record.

### attunementsN

space separated; type:typeId

### attunementsH

space separated; type:typeId

### parentMapId

Identifier for the associated parent map record.

### parentX

The parent x value stored for this record.

### parentY

The parent y value stored for this record.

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

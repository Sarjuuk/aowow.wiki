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
| [`name_loc0`](#name_locn) | `varchar(120)` | Yes | `NULL` |
| [`name_loc2`](#name_locn) | `varchar(120)` | Yes | `NULL` |
| [`name_loc3`](#name_locn) | `varchar(120)` | Yes | `NULL` |
| [`name_loc4`](#name_locn) | `varchar(120)` | Yes | `NULL` |
| [`name_loc6`](#name_locn) | `varchar(120)` | Yes | `NULL` |
| [`name_loc8`](#name_locn) | `varchar(120)` | Yes | `NULL` |

## Description

### id

Zone Id

<br>

### mapId

Map Identifier

<br>

### mapIdBak

The map id bak value stored for this record.

<br>

### parentArea

The parent area value stored for this record.

<br>

### category

The category identifier for this record.

<br>

### flags

The bit flags for this record.

<br>

### cuFlags

see defines.php for flags

<br>

### faction

The faction identifier for this record.

<br>

### expansion

The expansion value stored for this record.

<br>

### type

The entity type or category for this record.

<br>

### maxPlayer

The maximum player allowed for this record.

<br>

### itemLevelReqN

The item level req n value stored for this record.

<br>

### itemLevelReqH

The item level req h value stored for this record.

<br>

### levelReq

The level req value stored for this record.

<br>

### levelReqLFG

The level req lfg value stored for this record.

<br>

### levelHeroic

The level heroic value stored for this record.

<br>

### levelMin

The level min value stored for this record.

<br>

### levelMax

The level max value stored for this record.

<br>

### attunementsN

space separated; type:typeId

<br>

### attunementsH

space separated; type:typeId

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

## Indexes

- **PRIMARY KEY:** `id`

---

[Database table index](database)

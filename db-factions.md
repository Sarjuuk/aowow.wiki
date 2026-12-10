# factions

**Table purpose:** Stores factions data used by Aowow.

## Rebuild

- **Setup script:** [factions.ss.php](https://github.com/Sarjuuk/aowow/blob/master/setup/tools/sqlgen/factions.ss.php). **Command:** `php aowow --sql=factions`.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `smallint(5) unsigned` | No | `—` |
| [`repIdx`](#repidx) | `smallint(6)` | No | `—` |
| [`baseRepRaceMask1`](#baserepracemask1-4) | `mediumint(8) unsigned` | No | `—` |
| [`baseRepRaceMask2`](#baserepracemask1-4) | `mediumint(8) unsigned` | No | `—` |
| [`baseRepRaceMask3`](#baserepracemask1-4) | `mediumint(8) unsigned` | No | `—` |
| [`baseRepRaceMask4`](#baserepracemask1-4) | `mediumint(8) unsigned` | No | `—` |
| [`baseRepClassMask1`](#baserepclassmask1-4) | `mediumint(8) unsigned` | No | `—` |
| [`baseRepClassMask2`](#baserepclassmask1-4) | `mediumint(8) unsigned` | No | `—` |
| [`baseRepClassMask3`](#baserepclassmask1-4) | `mediumint(8) unsigned` | No | `—` |
| [`baseRepClassMask4`](#baserepclassmask1-4) | `mediumint(8) unsigned` | No | `—` |
| [`baseRepValue1`](#baserepvalue1-4) | `mediumint(9)` | No | `—` |
| [`baseRepValue2`](#baserepvalue1-4) | `mediumint(9)` | No | `—` |
| [`baseRepValue3`](#baserepvalue1-4) | `mediumint(9)` | No | `—` |
| [`baseRepValue4`](#baserepvalue1-4) | `mediumint(9)` | No | `—` |
| [`side`](#side) | `tinyint(3) unsigned` | No | `—` |
| [`expansion`](#expansion) | `tinyint(3) unsigned` | No | `—` |
| [`qmNpcIds`](#qmnpcids) | `varchar(12)` | No | `—` |
| [`templateIds`](#templateids) | `text` | No | `—` |
| [`cuFlags`](#cuflags) | `int(10) unsigned` | No | `0` |
| [`parentFactionId`](#parentfactionid) | `smallint(5) unsigned` | No | `—` |
| [`spilloverRateIn`](#spilloverratein) | `float(8,2)` | No | `—` |
| [`spilloverRateOut`](#spilloverrateout) | `float(8,2)` | No | `—` |
| [`spilloverMaxRank`](#spillovermaxrank) | `tinyint(3) unsigned` | No | `—` |
| [`name_loc0`](#name_locn) | `varchar(35)` | Yes | `NULL` |
| [`name_loc2`](#name_locn) | `varchar(49)` | Yes | `NULL` |
| [`name_loc3`](#name_locn) | `varchar(40)` | Yes | `NULL` |
| [`name_loc4`](#name_locn) | `varchar(40)` | Yes | `NULL` |
| [`name_loc6`](#name_locn) | `varchar(50)` | Yes | `NULL` |
| [`name_loc8`](#name_locn) | `varchar(47)` | Yes | `NULL` |

## Description

### id

The row identifier for this record.

<br>

### repIdx

The rep idx value stored for this record.

<br>

### baseRepRaceMask[1-4]

Bit flags controlling base rep race; interpretation depends on the consuming game-data field. This meaning applies to indices 1 through 4.

<br>

### baseRepClassMask[1-4]

Bit flags controlling base rep class; interpretation depends on the consuming game-data field. This meaning applies to indices 1 through 4.

<br>

### baseRepValue[1-4]

These fields store the indexed base rep value values for indices 1 through 4.

<br>

### side

The side value stored for this record.

<br>

### expansion

The expansion value stored for this record.

<br>

### qmNpcIds

space separated References [creature.id](db-creature#id).

<br>

### templateIds

space separated

<br>

### cuFlags

see defines.php for flags

<br>

### parentFactionId

Identifier for the associated parent faction record. References [factions.id](db-factions#id).

<br>

### spilloverRateIn

The spillover rate in value stored for this record.

<br>

### spilloverRateOut

The spillover rate out value stored for this record.

<br>

### spilloverMaxRank

The spillover max rank value stored for this record.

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

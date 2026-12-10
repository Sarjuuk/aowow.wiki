# achievement

**Table purpose:** Achievement game-data records.

## Rebuild

- **Setup script:** [achievement.ss.php](https://github.com/Sarjuuk/aowow/blob/master/setup/tools/sqlgen/achievement.ss.php). **Command:** `php aowow --sql=achievement`.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `smallint(5) unsigned` | No | `—` |
| [`faction`](#faction) | `tinyint(3) unsigned` | No | `—` |
| [`map`](#map) | `smallint(6)` | No | `—` |
| [`chainId`](#chainid) | `tinyint(3) unsigned` | No | `0` |
| [`chainPos`](#chainpos) | `tinyint(3) unsigned` | No | `0` |
| [`category`](#category) | `smallint(5) unsigned` | No | `0` |
| [`parentCat`](#parentcat) | `smallint(6)` | No | `0` |
| [`points`](#points) | `tinyint(3) unsigned` | No | `0` |
| [`orderInGroup`](#orderingroup) | `tinyint(3) unsigned` | No | `0` |
| [`iconId`](#iconid) | `smallint(5) unsigned` | No | `0` |
| [`iconIdBak`](#iconidbak) | `mediumint(8) unsigned` | No | `0` |
| [`flags`](#flags) | `smallint(5) unsigned` | No | `0` |
| [`reqCriteriaCount`](#reqcriteriacount) | `tinyint(3) unsigned` | No | `0` |
| [`refAchievement`](#refachievement) | `smallint(5) unsigned` | No | `0` |
| [`itemExtra`](#itemextra) | `mediumint(8) unsigned` | Yes | `NULL` |
| [`cuFlags`](#cuflags) | `int(10) unsigned` | No | `0` |
| [`name_loc0`](#name_locn) | `varchar(78)` | Yes | `NULL` |
| [`name_loc2`](#name_locn) | `varchar(79)` | Yes | `NULL` |
| [`name_loc3`](#name_locn) | `varchar(86)` | Yes | `NULL` |
| [`name_loc4`](#name_locn) | `varchar(86)` | Yes | `NULL` |
| [`name_loc6`](#name_locn) | `varchar(78)` | Yes | `NULL` |
| [`name_loc8`](#name_locn) | `varchar(76)` | Yes | `NULL` |
| [`description_loc0`](#description_locn) | `text` | Yes | `NULL` |
| [`description_loc2`](#description_locn) | `text` | Yes | `NULL` |
| [`description_loc3`](#description_locn) | `text` | Yes | `NULL` |
| [`description_loc4`](#description_locn) | `text` | Yes | `NULL` |
| [`description_loc6`](#description_locn) | `text` | Yes | `NULL` |
| [`description_loc8`](#description_locn) | `text` | Yes | `NULL` |
| [`reward_loc0`](#reward_locn) | `varchar(74)` | Yes | `NULL` |
| [`reward_loc2`](#reward_locn) | `varchar(88)` | Yes | `NULL` |
| [`reward_loc3`](#reward_locn) | `varchar(92)` | Yes | `NULL` |
| [`reward_loc4`](#reward_locn) | `varchar(92)` | Yes | `NULL` |
| [`reward_loc6`](#reward_locn) | `varchar(83)` | Yes | `NULL` |
| [`reward_loc8`](#reward_locn) | `varchar(95)` | Yes | `NULL` |

## Description

### id

The row identifier for this record.

<br>

### faction

The faction identifier for this record.

<br>

### map

The map identifier for this record.

<br>

### chainId

Identifier for the associated chain record.

<br>

### chainPos

The chain pos value stored for this record.

<br>

### category

The category identifier for this record.

<br>

### parentCat

The parent cat value stored for this record.

<br>

### points

The points value stored for this record.

<br>

### orderInGroup

The order in group value stored for this record.

<br>

### iconId

The icon identifier for this record. References [icons.id](db-icons#id).

<br>

### iconIdBak

The icon id bak value stored for this record.

<br>

### flags

The bit flags for this record.

<br>

### reqCriteriaCount

The req criteria count value stored for this record.

<br>

### refAchievement

The ref achievement value stored for this record.

<br>

### itemExtra

The item extra value stored for this record.

<br>

### cuFlags

see defines.php for flags

<br>

### description_locN
<br>

### name_locN
<br>

### reward_locN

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
- **iconId (KEY):** `iconId`

---

[Database table index](database)

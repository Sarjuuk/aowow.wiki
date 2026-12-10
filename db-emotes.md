# emotes

**Table purpose:** Stores emotes data used by Aowow.

## Rebuild

- **Setup script:** [emotes.ss.php](https://github.com/Sarjuuk/aowow/blob/master/setup/tools/sqlgen/emotes.ss.php). **Command:** `php aowow --sql=emotes`.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `smallint(6)` | No | `—` |
| [`cmd`](#cmd) | `varchar(35)` | No | `—` |
| [`isAnimated`](#isanimated) | `tinyint(3) unsigned` | No | `0` |
| [`flags`](#flags) | `smallint(5) unsigned` | No | `0` |
| [`parentEmote`](#parentemote) | `smallint(6)` | No | `0` |
| [`soundId`](#soundid) | `smallint(6)` | No | `0` |
| [`state`](#state) | `tinyint(3) unsigned` | No | `0` |
| [`stateParam`](#stateparam) | `tinyint(3) unsigned` | No | `0` |
| [`cuFlags`](#cuflags) | `int(10) unsigned` | No | `0` |
| [`extToExt_loc0`](#exttoext_locn) | `varchar(150)` | Yes | `NULL` |
| [`extToExt_loc2`](#exttoext_locn) | `varchar(150)` | Yes | `NULL` |
| [`extToExt_loc3`](#exttoext_locn) | `varchar(150)` | Yes | `NULL` |
| [`extToExt_loc4`](#exttoext_locn) | `varchar(150)` | Yes | `NULL` |
| [`extToExt_loc6`](#exttoext_locn) | `varchar(150)` | Yes | `NULL` |
| [`extToExt_loc8`](#exttoext_locn) | `varchar(150)` | Yes | `NULL` |
| [`extToMe_loc0`](#exttome_locn) | `varchar(150)` | Yes | `NULL` |
| [`extToMe_loc2`](#exttome_locn) | `varchar(150)` | Yes | `NULL` |
| [`extToMe_loc3`](#exttome_locn) | `varchar(150)` | Yes | `NULL` |
| [`extToMe_loc4`](#exttome_locn) | `varchar(150)` | Yes | `NULL` |
| [`extToMe_loc6`](#exttome_locn) | `varchar(150)` | Yes | `NULL` |
| [`extToMe_loc8`](#exttome_locn) | `varchar(150)` | Yes | `NULL` |
| [`meToExt_loc0`](#metoext_locn) | `varchar(150)` | Yes | `NULL` |
| [`meToExt_loc2`](#metoext_locn) | `varchar(150)` | Yes | `NULL` |
| [`meToExt_loc3`](#metoext_locn) | `varchar(150)` | Yes | `NULL` |
| [`meToExt_loc4`](#metoext_locn) | `varchar(150)` | Yes | `NULL` |
| [`meToExt_loc6`](#metoext_locn) | `varchar(150)` | Yes | `NULL` |
| [`meToExt_loc8`](#metoext_locn) | `varchar(150)` | Yes | `NULL` |
| [`extToNone_loc0`](#exttonone_locn) | `varchar(150)` | Yes | `NULL` |
| [`extToNone_loc2`](#exttonone_locn) | `varchar(150)` | Yes | `NULL` |
| [`extToNone_loc3`](#exttonone_locn) | `varchar(150)` | Yes | `NULL` |
| [`extToNone_loc4`](#exttonone_locn) | `varchar(150)` | Yes | `NULL` |
| [`extToNone_loc6`](#exttonone_locn) | `varchar(150)` | Yes | `NULL` |
| [`extToNone_loc8`](#exttonone_locn) | `varchar(150)` | Yes | `NULL` |
| [`meToNone_loc0`](#metonone_locn) | `varchar(150)` | Yes | `NULL` |
| [`meToNone_loc2`](#metonone_locn) | `varchar(150)` | Yes | `NULL` |
| [`meToNone_loc3`](#metonone_locn) | `varchar(150)` | Yes | `NULL` |
| [`meToNone_loc4`](#metonone_locn) | `varchar(150)` | Yes | `NULL` |
| [`meToNone_loc6`](#metonone_locn) | `varchar(150)` | Yes | `NULL` |
| [`meToNone_loc8`](#metonone_locn) | `varchar(150)` | Yes | `NULL` |

## Description

### id

The row identifier for this record.

<br>

### cmd

The cmd value stored for this record.

<br>

### isAnimated

The is animated value stored for this record.

<br>

### flags

The bit flags for this record.

<br>

### parentEmote

The parent emote value stored for this record. References [emotes.id](db-emotes#id).

<br>

### soundId

The sound identifier for this record. References [sounds.id](db-sounds#id).

<br>

### state

The state for this record.

<br>

### stateParam

The state param value stored for this record.

<br>

### cuFlags

see defines.php for flags

<br>

### extToExt_locN
<br>

### extToMe_locN
<br>

### extToNone_locN
<br>

### meToExt_locN
<br>

### meToNone_locN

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

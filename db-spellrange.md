# spellrange

**Table purpose:** Minimum and maximum range values for spells.

## DBC copy

- Created directly from `SpellRange.dbc` by `DBCReader`.

## Rebuild

- **Setup script:** [spell.ss.php](https://github.com/Sarjuuk/aowow/blob/master/setup/tools/sqlgen/spell.ss.php). **Command:** `php aowow --sql=spell`.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `int signed` | No | `—` |
| [`rangeMinHostile`](#rangeminhostile) | `float` | No | `—` |
| [`rangeMinFriend`](#rangeminfriend) | `float` | No | `—` |
| [`rangeMaxHostile`](#rangemaxhostile) | `float` | No | `—` |
| [`rangeMaxFriend`](#rangemaxfriend) | `float` | No | `—` |
| [`rangeType`](#rangetype) | `int signed` | No | `—` |
| [`name_loc0`](#name_locn) | `text` | Yes | `NULL` |
| [`name_loc2`](#name_locn) | `text` | Yes | `NULL` |
| [`name_loc3`](#name_locn) | `text` | Yes | `NULL` |
| [`name_loc4`](#name_locn) | `text` | Yes | `NULL` |
| [`name_loc6`](#name_locn) | `text` | Yes | `NULL` |
| [`name_loc8`](#name_locn) | `text` | Yes | `NULL` |

## Description

### id

The record identifier for this spellrange record.

<br>

### rangeMinHostile

The source DBC's range min hostile value for this spellrange record.

<br>

### rangeMinFriend

The source DBC's range min friend value for this spellrange record.

<br>

### rangeMaxHostile

The source DBC's range max hostile value for this spellrange record.

<br>

### rangeMaxFriend

The source DBC's range max friend value for this spellrange record.

<br>

### rangeType

The source DBC's range type value for this spellrange record.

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

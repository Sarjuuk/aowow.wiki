# spellfocusobject

**Table purpose:** Object types that can serve as spell-casting foci.

## DBC copy

- Created directly from `SpellFocusObject.dbc` by `DBCReader`.

## Rebuild

- **Setup script:** [spellfocusobject.ss.php](https://github.com/Sarjuuk/aowow/blob/master/setup/tools/sqlgen/spellfocusobject.ss.php). **Command:** `php aowow --sql=spellfocusobject`.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `int signed` | No | `—` |
| [`name_loc0`](#name_locn) | `text` | Yes | `NULL` |
| [`name_loc2`](#name_locn) | `text` | Yes | `NULL` |
| [`name_loc3`](#name_locn) | `text` | Yes | `NULL` |
| [`name_loc4`](#name_locn) | `text` | Yes | `NULL` |
| [`name_loc6`](#name_locn) | `text` | Yes | `NULL` |
| [`name_loc8`](#name_locn) | `text` | Yes | `NULL` |

## Description

### id

The record identifier for this spellfocusobject record.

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

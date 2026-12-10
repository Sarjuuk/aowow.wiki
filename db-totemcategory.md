# totemcategory

**Table purpose:** Totem categories and the skills required to use them.

## DBC copy

- Created directly from `TotemCategory.dbc` by `DBCReader`.

## Rebuild

- **Setup script:** [totemcategory.ss.php](https://github.com/Sarjuuk/aowow/blob/master/setup/tools/sqlgen/totemcategory.ss.php). **Command:** `php aowow --sql=totemcategory`.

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
| [`category`](#category) | `int signed` | No | `—` |
| [`categoryMask`](#categorymask) | `int unsigned` | No | `—` |

## Description

### id

The record identifier for this totemcategory record.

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

<br>

### category

The category identifier for this totemcategory record.

<br>

### categoryMask

The source DBC's category mask value for this totemcategory record.

## Indexes

- **PRIMARY KEY:** `id`

---

[Database table index](database)

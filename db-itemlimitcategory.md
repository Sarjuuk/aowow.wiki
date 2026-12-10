# itemlimitcategory

**Table purpose:** Item limit-category definitions and their equipped or owned item limits.

## DBC copy

- Created directly from `ItemLimitCategory.dbc` by `DBCReader`.

## Rebuild

- **Setup script:** [itemlimitcategory.ss.php](https://github.com/Sarjuuk/aowow/blob/master/setup/tools/sqlgen/itemlimitcategory.ss.php). **Command:** `php aowow --sql=itemlimitcategory`.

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
| [`count`](#count) | `int signed` | No | `—` |
| [`isGem`](#isgem) | `int signed` | No | `—` |

## Description

### id

The record identifier for this itemlimitcategory record.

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

### count

The source DBC's count value for this itemlimitcategory record.

<br>

### isGem

The source DBC's is gem value for this itemlimitcategory record.

## Indexes

- **PRIMARY KEY:** `id`

---

[Database table index](database)

# currencies

**Table purpose:** Stores currencies data used by Aowow.

## Rebuild

- **Setup script:** [currencies.ss.php](https://github.com/Sarjuuk/aowow/blob/master/setup/tools/sqlgen/currencies.ss.php). **Command:** `php aowow --sql=currencies`.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `int(11)` | No | `—` |
| [`category`](#category) | `mediumint(9)` | No | `—` |
| [`cuFlags`](#cuflags) | `int(10) unsigned` | No | `0` |
| [`iconId`](#iconid) | `smallint(5) unsigned` | No | `0` |
| [`itemId`](#itemid) | `int(11)` | No | `0` |
| [`cap`](#cap) | `int(10) unsigned` | No | `0` |
| [`name_loc0`](#name_locn) | `varchar(64)` | Yes | `NULL` |
| [`name_loc2`](#name_locn) | `varchar(64)` | Yes | `NULL` |
| [`name_loc3`](#name_locn) | `varchar(64)` | Yes | `NULL` |
| [`name_loc4`](#name_locn) | `varchar(64)` | Yes | `NULL` |
| [`name_loc6`](#name_locn) | `varchar(64)` | Yes | `NULL` |
| [`name_loc8`](#name_locn) | `varchar(64)` | Yes | `NULL` |
| [`description_loc0`](#description_locn) | `varchar(256)` | Yes | `NULL` |
| [`description_loc2`](#description_locn) | `varchar(256)` | Yes | `NULL` |
| [`description_loc3`](#description_locn) | `varchar(256)` | Yes | `NULL` |
| [`description_loc4`](#description_locn) | `varchar(256)` | Yes | `NULL` |
| [`description_loc6`](#description_locn) | `varchar(256)` | Yes | `NULL` |
| [`description_loc8`](#description_locn) | `varchar(256)` | Yes | `NULL` |

## Description

### id

The row identifier for this record.

<br>

### category

The category identifier for this record.

<br>

### cuFlags

see defines.php for flags

<br>

### iconId

The icon identifier for this record. References [icons.id](db-icons#id).

<br>

### itemId

The item identifier for this record. References [items.id](db-items#id).

<br>

### cap

The cap value stored for this record.

<br>

### name_locN
<br>

### description_locN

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

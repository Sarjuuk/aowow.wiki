# itemrandomenchant

**Table purpose:** Stores itemrandomenchant data used by Aowow.

## Rebuild

- **Setup script:** [itemrandomenchant.ss.php](https://github.com/Sarjuuk/aowow/blob/master/setup/tools/sqlgen/itemrandomenchant.ss.php). **Command:** `php aowow --sql=itemrandomenchant`.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `smallint(6)` | No | `—` |
| [`name_loc0`](#name_locn) | `varchar(250)` | Yes | `NULL` |
| [`name_loc2`](#name_locn) | `varchar(250)` | Yes | `NULL` |
| [`name_loc3`](#name_locn) | `varchar(250)` | Yes | `NULL` |
| [`name_loc4`](#name_locn) | `varchar(250)` | Yes | `NULL` |
| [`name_loc6`](#name_locn) | `varchar(250)` | Yes | `NULL` |
| [`name_loc8`](#name_locn) | `varchar(250)` | Yes | `NULL` |
| [`nameINT`](#nameint) | `char(250)` | No | `—` |
| [`enchantId1`](#enchantid1-5) | `smallint(5) unsigned` | No | `—` |
| [`enchantId2`](#enchantid1-5) | `smallint(5) unsigned` | No | `—` |
| [`enchantId3`](#enchantid1-5) | `smallint(5) unsigned` | No | `—` |
| [`enchantId4`](#enchantid1-5) | `smallint(5) unsigned` | No | `—` |
| [`enchantId5`](#enchantid1-5) | `smallint(5) unsigned` | No | `—` |
| [`allocationPct1`](#allocationpct1-5) | `smallint(5) unsigned` | No | `—` |
| [`allocationPct2`](#allocationpct1-5) | `smallint(5) unsigned` | No | `—` |
| [`allocationPct3`](#allocationpct1-5) | `smallint(5) unsigned` | No | `—` |
| [`allocationPct4`](#allocationpct1-5) | `smallint(5) unsigned` | No | `—` |
| [`allocationPct5`](#allocationpct1-5) | `smallint(5) unsigned` | No | `—` |

## Description

### id

The row identifier for this record.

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

### nameINT

The name int value stored for this record.

<br>

### `enchantId[1-5]`

These fields store the indexed enchant id values for indices 1 through 5.

<br>

### `allocationPct[1-5]`

These fields store the indexed allocation pct values for indices 1 through 5.

## Indexes

- **PRIMARY KEY:** `id`

---

[Database table index](database)

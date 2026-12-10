# titles

**Table purpose:** Stores titles data used by Aowow.

## Rebuild

- **Setup script:** [titles.ss.php](https://github.com/Sarjuuk/aowow/blob/master/setup/tools/sqlgen/titles.ss.php). **Command:** `php aowow --sql=titles`.
- **Setup script:** [source.ss.php](https://github.com/Sarjuuk/aowow/blob/master/setup/tools/sqlgen/source.ss.php). **Command:** `php aowow --sql=source`.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `tinyint(3) unsigned` | No | `—` |
| [`category`](#category) | `tinyint(3) unsigned` | No | `—` |
| [`cuFlags`](#cuflags) | `int(10) unsigned` | No | `0` |
| [`gender`](#gender) | `tinyint(3) unsigned` | No | `—` |
| [`side`](#side) | `tinyint(3) unsigned` | No | `—` |
| [`expansion`](#expansion) | `tinyint(3) unsigned` | No | `—` |
| [`src12Ext`](#src12ext) | `mediumint(8) unsigned` | No | `—` |
| [`eventId`](#eventid) | `smallint(5) unsigned` | No | `—` |
| [`bitIdx`](#bitidx) | `tinyint(3) unsigned` | No | `—` |
| [`male_loc0`](#male_locn) | `varchar(33)` | Yes | `NULL` |
| [`male_loc2`](#male_locn) | `varchar(35)` | Yes | `NULL` |
| [`male_loc3`](#male_locn) | `varchar(37)` | Yes | `NULL` |
| [`male_loc4`](#male_locn) | `varchar(37)` | Yes | `NULL` |
| [`male_loc6`](#male_locn) | `varchar(34)` | Yes | `NULL` |
| [`male_loc8`](#male_locn) | `varchar(37)` | Yes | `NULL` |
| [`female_loc0`](#female_locn) | `varchar(33)` | Yes | `NULL` |
| [`female_loc2`](#female_locn) | `varchar(35)` | Yes | `NULL` |
| [`female_loc3`](#female_locn) | `varchar(39)` | Yes | `NULL` |
| [`female_loc4`](#female_locn) | `varchar(39)` | Yes | `NULL` |
| [`female_loc6`](#female_locn) | `varchar(35)` | Yes | `NULL` |
| [`female_loc8`](#female_locn) | `varchar(41)` | Yes | `NULL` |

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

### gender

The gender value for this record.

<br>

### side

The side value stored for this record.

<br>

### expansion

The expansion value stored for this record.

<br>

### src12Ext

The src12 ext value stored for this record.

<br>

### eventId

Identifier for the associated event record.

<br>

### bitIdx

The bit idx value stored for this record.

<br>

### male_locN
<br>

### female_locN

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
- **bitIdx (KEY):** `bitIdx`

---

[Database table index](database)

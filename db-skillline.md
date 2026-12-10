# skillline

**Table purpose:** Stores skillline data used by Aowow.

## Rebuild

- **Setup script:** [skillline.ss.php](https://github.com/Sarjuuk/aowow/blob/master/setup/tools/sqlgen/skillline.ss.php). **Command:** `php aowow --sql=skillline`.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `smallint(5) unsigned` | No | `—` |
| [`typeCat`](#typecat) | `tinyint(4)` | No | `—` |
| [`cuFlags`](#cuflags) | `int(10) unsigned` | No | `0` |
| [`categoryId`](#categoryid) | `tinyint(4)` | No | `—` |
| [`name_loc0`](#name_locn) | `varchar(64)` | Yes | `NULL` |
| [`name_loc2`](#name_locn) | `varchar(64)` | Yes | `NULL` |
| [`name_loc3`](#name_locn) | `varchar(64)` | Yes | `NULL` |
| [`name_loc4`](#name_locn) | `varchar(64)` | Yes | `NULL` |
| [`name_loc6`](#name_locn) | `varchar(64)` | Yes | `NULL` |
| [`name_loc8`](#name_locn) | `varchar(64)` | Yes | `NULL` |
| [`description_loc0`](#description_locn) | `text` | Yes | `NULL` |
| [`description_loc2`](#description_locn) | `text` | Yes | `NULL` |
| [`description_loc3`](#description_locn) | `text` | Yes | `NULL` |
| [`description_loc4`](#description_locn) | `text` | Yes | `NULL` |
| [`description_loc6`](#description_locn) | `text` | Yes | `NULL` |
| [`description_loc8`](#description_locn) | `text` | Yes | `NULL` |
| [`iconId`](#iconid) | `smallint(5) unsigned` | No | `0` |
| [`iconIdBak`](#iconidbak) | `smallint(5) unsigned` | No | `0` |
| [`professionMask`](#professionmask) | `smallint(5) unsigned` | No | `—` |
| [`recipeSubClass`](#recipesubclass) | `tinyint(3) unsigned` | No | `—` |
| [`specializations`](#specializations) | `varchar(30)` | No | `—` |

## Description

### id

The row identifier for this record.

<br>

### typeCat

The type cat value stored for this record.

<br>

### cuFlags

see defines.php for flags

<br>

### categoryId

Identifier for the associated category record.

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

<br>

### iconId

The icon identifier for this record. References [icons.id](db-icons#id).

<br>

### iconIdBak

The icon id bak value stored for this record.

<br>

### professionMask

Bit flags controlling profession; interpretation depends on the consuming game-data field.

<br>

### recipeSubClass

The recipe sub class value stored for this record.

<br>

### specializations

space-separated spellIds

## Indexes

- **PRIMARY KEY:** `id`

---

[Database table index](database)

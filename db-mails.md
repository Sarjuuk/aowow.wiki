# mails

**Table purpose:** Stores mails data used by Aowow.

## Rebuild

- **Setup script:** [mailtemplate.ss.php](https://github.com/Sarjuuk/aowow/blob/master/setup/tools/sqlgen/mailtemplate.ss.php). **Command:** `php aowow --sql=mails`.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `smallint(6)` | No | `—` |
| [`cuFlags`](#cuflags) | `int(10) unsigned` | No | `0` |
| [`subject_loc0`](#subject_locn) | `varchar(128)` | Yes | `NULL` |
| [`subject_loc2`](#subject_locn) | `varchar(128)` | Yes | `NULL` |
| [`subject_loc3`](#subject_locn) | `varchar(128)` | Yes | `NULL` |
| [`subject_loc4`](#subject_locn) | `varchar(128)` | Yes | `NULL` |
| [`subject_loc6`](#subject_locn) | `varchar(128)` | Yes | `NULL` |
| [`subject_loc8`](#subject_locn) | `varchar(128)` | Yes | `NULL` |
| [`text_loc0`](#text_locn) | `text` | Yes | `NULL` |
| [`text_loc2`](#text_locn) | `text` | Yes | `NULL` |
| [`text_loc3`](#text_locn) | `text` | Yes | `NULL` |
| [`text_loc4`](#text_locn) | `text` | Yes | `NULL` |
| [`text_loc6`](#text_locn) | `text` | Yes | `NULL` |
| [`text_loc8`](#text_locn) | `text` | Yes | `NULL` |
| [`attachment`](#attachment) | `smallint(5) unsigned` | No | `0` |

## Description

### id

The row identifier for this record.

<br>

### cuFlags

see defines.php for flags

<br>

### subject_locN
<br>

### text_locN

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

### attachment

The attachment value stored for this record.

## Indexes

- **PRIMARY KEY:** `id`

---

[Database table index](database)

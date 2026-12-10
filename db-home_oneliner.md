# home_oneliner

**Table purpose:** Short rotating lines of home-page text.

## Manually collected data

- Contains short home-page messages maintained by site staff.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `smallint(5) unsigned` | No | `—` |
| [`editorId`](#editorid) | `int(10) unsigned` | Yes | `NULL` |
| [`editDate`](#editdate) | `int(10) unsigned` | No | `—` |
| [`active`](#active) | `tinyint(3) unsigned` | No | `—` |
| [`text_loc0`](#text_locn) | `varchar(200)` | Yes | `NULL` |
| [`text_loc2`](#text_locn) | `varchar(200)` | Yes | `NULL` |
| [`text_loc3`](#text_locn) | `varchar(200)` | Yes | `NULL` |
| [`text_loc4`](#text_locn) | `varchar(200)` | Yes | `NULL` |
| [`text_loc6`](#text_locn) | `varchar(200)` | Yes | `NULL` |
| [`text_loc8`](#text_locn) | `varchar(200)` | Yes | `NULL` |

## Description

### id

The row identifier for this record.

<br>

### editorId

Identifier for the associated editor record. References [account.id](db-account#id).

<br>

### editDate

The edit date value stored for this record.

<br>

### active

The active value stored for this record.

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

## Indexes

- **PRIMARY KEY:** `id`
- **FK_acc_hOneliner (KEY):** `editorId`

## Foreign keys

- `editorId` references [`account`](db-account#id) (`id`); ON DELETE SET NULL ON UPDATE CASCADE.

---

[Database table index](database)

# announcements

**Table purpose:** Community announcements displayed by the site.

## Manually collected data

- Contains announcements written and maintained by site staff.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `int(11)` | No | `AUTO_INCREMENT` |
| [`page`](#page) | `varchar(256)` | No | `—` |
| [`name`](#name) | `varchar(256)` | No | `—` |
| [`groupMask`](#groupmask) | `smallint(5) unsigned` | No | `—` |
| [`style`](#style) | `varchar(256)` | No | `—` |
| [`mode`](#mode) | `tinyint(3) unsigned` | No | `—` |
| [`status`](#status) | `tinyint(3) unsigned` | No | `—` |
| [`text_loc0`](#text_locn) | `text` | Yes | `NULL` |
| [`text_loc2`](#text_locn) | `text` | Yes | `NULL` |
| [`text_loc3`](#text_locn) | `text` | Yes | `NULL` |
| [`text_loc4`](#text_locn) | `text` | Yes | `NULL` |
| [`text_loc6`](#text_locn) | `text` | Yes | `NULL` |
| [`text_loc8`](#text_locn) | `text` | Yes | `NULL` |

## Description

### id

iirc negative Ids cant be deleted

<br>

### page

The page value stored for this record.

<br>

### name

The name for this record.

<br>

### groupMask

Bit flags controlling group; interpretation depends on the consuming game-data field.

<br>

### style

The style value stored for this record.

<br>

### mode

0:pageTop; 1:contentTop

<br>

### status

0:disabled; 1:enabled; 2:deleted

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

---

[Database table index](database)

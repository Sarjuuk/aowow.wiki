# home_featuredbox

**Table purpose:** Featured content configured for the home page.

## Manually collected data

- Contains administrator-curated home-page featured content.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `smallint(5) unsigned` | No | `—` |
| [`editorId`](#editorid) | `int(10) unsigned` | Yes | `NULL` |
| [`editDate`](#editdate) | `int(10) unsigned` | No | `—` |
| [`startDate`](#startdate) | `int(10) unsigned` | No | `0` |
| [`endDate`](#enddate) | `int(10) unsigned` | No | `0` |
| [`extraWide`](#extrawide) | `tinyint(3) unsigned` | No | `0` |
| [`boxBG`](#boxbg) | `varchar(150)` | Yes | `NULL` |
| [`altHomeLogo`](#althomelogo) | `varchar(150)` | Yes | `NULL` |
| [`altHeaderLogo`](#altheaderlogo) | `varchar(150)` | Yes | `NULL` |
| [`text_loc0`](#text_locn) | `text` | Yes | `NULL` |
| [`text_loc2`](#text_locn) | `text` | Yes | `NULL` |
| [`text_loc3`](#text_locn) | `text` | Yes | `NULL` |
| [`text_loc4`](#text_locn) | `text` | Yes | `NULL` |
| [`text_loc6`](#text_locn) | `text` | Yes | `NULL` |
| [`text_loc8`](#text_locn) | `text` | Yes | `NULL` |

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

### startDate

The start date value stored for this record.

<br>

### endDate

The end date value stored for this record.

<br>

### extraWide

The extra wide value stored for this record.

<br>

### boxBG

The box bg value stored for this record.

<br>

### altHomeLogo

The alt home logo value stored for this record.

<br>

### altHeaderLogo

The alt header logo value stored for this record.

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
- **FK_acc_hFBox (KEY):** `editorId`

## Foreign keys

- `editorId` references [`account`](db-account#id) (`id`); ON DELETE SET NULL ON UPDATE CASCADE.

---

[Database table index](database)

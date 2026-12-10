# home_titles

**Table purpose:** Home-page headings and title content.

## Manually collected data

- Contains home-page title and subtitle text maintained by site staff.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `smallint(5) unsigned` | No | `AUTO_INCREMENT` |
| [`editorId`](#editorid) | `int(10) unsigned` | Yes | `NULL` |
| [`editDate`](#editdate) | `int(10) unsigned` | No | `—` |
| [`active`](#active) | `tinyint(3) unsigned` | No | `—` |
| [`locale`](#locale) | `tinyint(3) unsigned` | No | `—` |
| [`title`](#title) | `varchar(100)` | No | `—` |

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

### locale

The locale identifier for this record.

<br>

### title

The title text for this record.

## Indexes

- **PRIMARY KEY:** `id`
- **locale_title (UNIQUE KEY):** `locale,title`
- **FK_acc_hTitles (KEY):** `editorId`

## Foreign keys

- `editorId` references [`account`](db-account#id) (`id`); ON DELETE SET NULL ON UPDATE CASCADE.

---

[Database table index](database)

# profiler_arena_team

**Table purpose:** Profiler arena-team records.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `int(10) unsigned` | No | `AUTO_INCREMENT` |
| [`realm`](#realm) | `tinyint(3) unsigned` | No | `—` |
| [`realmGUID`](#realmguid) | `int(10) unsigned` | No | `—` |
| [`name`](#name) | `varchar(24)` | No | `—` |
| [`nameUrl`](#nameurl) | `varchar(24)` | No | `—` |
| [`type`](#type) | `tinyint(3) unsigned` | No | `0` |
| [`cuFlags`](#cuflags) | `int(10) unsigned` | No | `0` |
| [`stub`](#stub) | `tinyint(1)` | Yes | `0` |
| [`rating`](#rating) | `smallint(5) unsigned` | No | `0` |
| [`seasonGames`](#seasongames) | `smallint(5) unsigned` | No | `0` |
| [`seasonWins`](#seasonwins) | `smallint(5) unsigned` | No | `0` |
| [`weekGames`](#weekgames) | `smallint(5) unsigned` | No | `0` |
| [`weekWins`](#weekwins) | `smallint(5) unsigned` | No | `0` |
| [`rank`](#rank) | `int(10) unsigned` | No | `0` |
| [`backgroundColor`](#backgroundcolor) | `int(10) unsigned` | No | `0` |
| [`emblemStyle`](#emblemstyle) | `tinyint(3) unsigned` | No | `0` |
| [`emblemColor`](#emblemcolor) | `int(10) unsigned` | No | `0` |
| [`borderStyle`](#borderstyle) | `tinyint(3) unsigned` | No | `0` |
| [`borderColor`](#bordercolor) | `int(10) unsigned` | No | `0` |

## Description

### id

The row identifier for this record.

### realm

The realm value stored for this record.

### realmGUID

The realm guid value stored for this record.

### name

The name for this record.

### nameUrl

The name url value stored for this record.

### type

The entity type or category for this record.

### cuFlags

see defines.php for flags

### stub

arena team stub needs resync

### rating

The rating value stored for this record.

### seasonGames

The season games value stored for this record.

### seasonWins

The season wins value stored for this record.

### weekGames

The week games value stored for this record.

### weekWins

The week wins value stored for this record.

### rank

The rank or ordering value for this record.

### backgroundColor

The background color value stored for this record.

### emblemStyle

The emblem style value stored for this record.

### emblemColor

The emblem color value stored for this record.

### borderStyle

The border style value stored for this record.

### borderColor

The border color value stored for this record.

## Indexes

- **PRIMARY KEY:** `id`
- **realm_realmGUID (UNIQUE KEY):** `realm,realmGUID`
- **name (KEY):** `name`
- **idx_stub (KEY):** `stub`
- **idx_type (KEY):** `type`
- **idx_rating (KEY):** `rating`

---

[Database table index](../database.md)

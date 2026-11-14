# profiler_guild

**Table purpose:** Profiler guild records.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `int(10) unsigned` | No | `AUTO_INCREMENT` |
| [`realm`](#realm) | `int(10) unsigned` | No | `—` |
| [`realmGUID`](#realmguid) | `int(10) unsigned` | No | `—` |
| [`cuFlags`](#cuflags) | `int(10) unsigned` | No | `0` |
| [`stub`](#stub) | `tinyint(1)` | Yes | `0` |
| [`name`](#name) | `varchar(26)` | No | `—` |
| [`nameUrl`](#nameurl) | `varchar(26)` | No | `—` |
| [`emblemStyle`](#emblemstyle) | `tinyint(3) unsigned` | No | `0` |
| [`emblemColor`](#emblemcolor) | `tinyint(3) unsigned` | No | `0` |
| [`borderStyle`](#borderstyle) | `tinyint(3) unsigned` | No | `0` |
| [`borderColor`](#bordercolor) | `tinyint(3) unsigned` | No | `0` |
| [`backgroundColor`](#backgroundcolor) | `tinyint(3) unsigned` | No | `0` |
| [`info`](#info) | `varchar(500)` | No | `''` |
| [`createDate`](#createdate) | `int(10) unsigned` | No | `0` |

## Description

### id

The row identifier for this record.

### realm

The realm value stored for this record.

### realmGUID

The realm guid value stored for this record.

### cuFlags

see defines.php for flags

### stub

guild stub needs resync

### name

The name for this record.

### nameUrl

The name url value stored for this record.

### emblemStyle

The emblem style value stored for this record.

### emblemColor

The emblem color value stored for this record.

### borderStyle

The border style value stored for this record.

### borderColor

The border color value stored for this record.

### backgroundColor

The background color value stored for this record.

### info

The info value stored for this record.

### createDate

The create date value stored for this record.

## Indexes

- **PRIMARY KEY:** `id`
- **realm_realmGUID (UNIQUE KEY):** `realm,realmGUID`
- **name (KEY):** `name`
- **idx_stub (KEY):** `stub`

---

[Database table index](../database.md)

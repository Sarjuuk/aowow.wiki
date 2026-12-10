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

<br>

### realm

The realm value stored for this record.

<br>

### realmGUID

The realm guid value stored for this record.

<br>

### cuFlags

see defines.php for flags

<br>

### stub

guild stub needs resync

<br>

### name

The name for this record.

<br>

### nameUrl

The name url value stored for this record.

<br>

### emblemStyle

The emblem style value stored for this record.

<br>

### emblemColor

The emblem color value stored for this record.

<br>

### borderStyle

The border style value stored for this record.

<br>

### borderColor

The border color value stored for this record.

<br>

### backgroundColor

The background color value stored for this record.

<br>

### info

The info value stored for this record.

<br>

### createDate

The create date value stored for this record.

## Indexes

- **PRIMARY KEY:** `id`
- **realm_realmGUID (UNIQUE KEY):** `realm,realmGUID`
- **name (KEY):** `name`
- **idx_stub (KEY):** `stub`

---

[Database table index](database)

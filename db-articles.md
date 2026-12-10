# articles

**Table purpose:** Article content and publication metadata.

## Manually collected data

- Contains editorial and user-authored article content.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`type`](#type) | `smallint(6)` | Yes | `NULL` |
| [`typeId`](#typeid) | `mediumint(9)` | Yes | `NULL` |
| [`locale`](#locale) | `tinyint(3) unsigned` | No | `—` |
| [`url`](#url) | `varchar(50)` | Yes | `NULL` |
| [`rev`](#rev) | `tinyint(3) unsigned` | No | `0` |
| [`editAccess`](#editaccess) | `smallint(5) unsigned` | No | `2` |
| [`article`](#article) | `mediumtext` | Yes | `NULL` |

## Description

### type

The entity type or category for this record.

<br>

### typeId

The identifier of the entity selected by type for this record.

<br>

### locale

The locale identifier for this record.

<br>

### url

The URL for this record.

<br>

### rev

The rev value stored for this record.

<br>

### editAccess

The edit access value stored for this record.

<br>

### article

Markdown formated

## Indexes

- **type (UNIQUE KEY):** `type,typeId,locale,rev`
- **url (UNIQUE KEY):** `url,locale,rev`

---

[Database table index](database)

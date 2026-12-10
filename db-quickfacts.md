# quickfacts

**Table purpose:** Compact fact snippets attached to supported entities.

## Manually collected data

- Contains manually authored quick facts for site entities.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`type`](#type) | `smallint(5) unsigned` | No | `—` |
| [`typeId`](#typeid) | `mediumint(9)` | No | `—` |
| [`orderIdx`](#orderidx) | `tinyint(4)` | No | `—` |
| [`row`](#row) | `varchar(200)` | No | `—` |

## Description

### type

The entity type or category for this record.

<br>

### typeId

The identifier of the entity selected by type for this record.

<br>

### orderIdx

<0: prepend to generic list; >0: append to generic list

<br>

### row

Markdown formated

## Indexes

- **row (UNIQUE KEY):** `type,typeId,orderIdx`

---

[Database table index](database)

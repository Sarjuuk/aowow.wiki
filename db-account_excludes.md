# account_excludes

**Table purpose:** Account-specific inclusion and exclusion filters for typed entities.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`userId`](#userid) | `int(10) unsigned` | No | `—` |
| [`type`](#type) | `smallint(5) unsigned` | No | `—` |
| [`typeId`](#typeid) | `mediumint(8) unsigned` | No | `—` |
| [`mode`](#mode) | `enum('EXCLUDE','INCLUDE')` | No | `—` |

## Description

### userId

The owning account identifier for this record. References [account.id](db-account#id).

<br>

### type

Entity type for the profiler entry identified by `typeId`.

<br>

### typeId

ID of the entity selected by `type`.

<br>

### mode

Whether the entity is omitted from or explicitly included in profiler completion:

| Value | Meaning |
|---|---|
| `EXCLUDE` | Omit this entity. |
| `INCLUDE` | Include this entity. |

## Indexes

- **userId_type_typeId (UNIQUE KEY):** `userId,type,typeId`
- **userId (KEY):** `userId`

## Foreign keys

- `userId` references [`account`](db-account#id) (`id`); ON DELETE CASCADE ON UPDATE CASCADE.

---

[Database table index](database)

# account_favorites

**Table purpose:** Entities favorited by each account.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`userId`](#userid) | `int(10) unsigned` | No | `—` |
| [`type`](#type) | `smallint(5) unsigned` | No | `—` |
| [`typeId`](#typeid) | `mediumint(8) unsigned` | No | `—` |

## Description

### userId

The owning account identifier for this record. References [account.id](account.md#id).

### type

The entity type or category for this record.

### typeId

The identifier of the entity selected by type for this record.

## Indexes

- **userId_type_typeId (UNIQUE KEY):** `userId,type,typeId`
- **userId (KEY):** `userId`

## Foreign keys

- `userId` references [`account`](account.md#id) (`id`); ON DELETE CASCADE ON UPDATE CASCADE.

---

[Database table index](../database.md)

# account_avatars

**Table purpose:** Account-related avatars data.

## Manually collected data

- Stores metadata for user-uploaded avatars.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `mediumint(8) unsigned` | No | `—` |
| [`userId`](#userid) | `int(10) unsigned` | No | `—` |
| [`name`](#name) | `varchar(20)` | No | `—` |
| [`size`](#size) | `mediumint(8) unsigned` | No | `—` |
| [`when`](#when) | `int(10) unsigned` | No | `—` |
| [`current`](#current) | `tinyint(3) unsigned` | No | `0` |
| [`status`](#status) | `tinyint(3) unsigned` | No | `0` |

## Description

### id

The row identifier for this record.

### userId

The owning account identifier for this record. References [account.id](account.md#id).

### name

The name for this record.

### size

The size value stored for this record.

### when

The when value stored for this record.

### current

The current value stored for this record.

### status

The status for this record.

## Indexes

- **id (UNIQUE KEY):** `id`
- **userId (KEY):** `userId`

## Foreign keys

- `userId` references [`account`](account.md#id) (`id`); ON DELETE CASCADE ON UPDATE CASCADE.

---

[Database table index](../database.md)

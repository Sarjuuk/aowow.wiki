# account_weightscales

**Table purpose:** Account-related weightscales data.

## Manually collected data

- Stores user-defined weight scales, including shipped preset scales.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `int(11)` | No | `AUTO_INCREMENT` |
| [`userId`](#userid) | `int(10) unsigned` | No | `—` |
| [`name`](#name) | `varchar(32)` | No | `—` |
| [`class`](#class) | `tinyint(3) unsigned` | No | `0` |
| [`orderIdx`](#orderidx) | `tinyint(3) unsigned` | No | `0` |
| [`icon`](#icon) | `varchar(51)` | No | `''` |

## Description

### id

The row identifier for this record.

### userId

The owning account identifier for this record. References [account.id](account.md#id).

### name

The name for this record.

### class

The class identifier for this record. References [classes.id](classes.md#id).

### orderIdx

check how Profiler handles classes with more than 3 specs before modifying

### icon

The icon name or identifier for this record.

## Indexes

- **PRIMARY KEY:** `id`
- **FK_acc_weights (KEY):** `userId`

## Foreign keys

- `userId` references [`account`](account.md#id) (`id`); ON DELETE CASCADE ON UPDATE CASCADE.

---

[Database table index](../database.md)

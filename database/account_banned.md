# account_banned

**Table purpose:** Account-ban records, including issuer, duration, and reason.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `int(10) unsigned` | No | `—` |
| [`userId`](#userid) | `int(10) unsigned` | No | `—` |
| [`staffId`](#staffid) | `int(10) unsigned` | No | `—` |
| [`typeMask`](#typemask) | `tinyint(3) unsigned` | No | `—` |
| [`start`](#start) | `int(10) unsigned` | No | `—` |
| [`end`](#end) | `int(10) unsigned` | No | `—` |
| [`reason`](#reason) | `varchar(255)` | No | `—` |

## Description

### id

The row identifier for this record.

### userId

affected accountId References [account.id](account.md#id).

### staffId

executive accountId References [account.id](account.md#id).

### typeMask

ACC_BAN_*

### start

unixtime

### end

automatic unban @ unixtime

### reason

The reason text for this record.

## Indexes

- **PRIMARY KEY:** `id`
- **FK_acc_banned (KEY):** `userId`

## Foreign keys

- `userId` references [`account`](account.md#id) (`id`); ON DELETE CASCADE ON UPDATE CASCADE.

---

[Database table index](../database.md)

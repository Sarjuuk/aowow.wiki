# user_ratings

**Table purpose:** User-submitted ratings for supported entities.

## Manually collected data

- Contains user-submitted ratings.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`type`](#type) | `enum('COMMENT','GUIDE')` | No | `—` |
| [`entry`](#entry) | `int(11)` | No | `0` |
| [`userId`](#userid) | `int(10) unsigned` | Yes | `NULL` |
| [`value`](#value) | `tinyint(4)` | No | `0` |

## Description

### type

The entity type or category for this record.

### entry

The game-data record identifier for this record.

### userId

The owning account identifier for this record. References [account.id](account.md#id).

### value

Rating Set

## Indexes

- **type (UNIQUE KEY):** `type,entry,userId`
- **FK_acc_co_rate_user (KEY):** `userId`

## Foreign keys

- `userId` references [`account`](account.md#id) (`id`); ON DELETE SET NULL ON UPDATE CASCADE.

---

[Database table index](../database.md)

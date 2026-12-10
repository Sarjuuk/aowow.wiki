# account_cookies

**Table purpose:** Account-related cookies data.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`userId`](#userid) | `int(10) unsigned` | No | `—` |
| [`name`](#name) | `varchar(127)` | No | `—` |
| [`data`](#data) | `text` | No | `—` |

## Description

### userId

The owning account identifier for this record. References [account.id](db-account#id).

<br>

### name

The name for this record.

<br>

### data

The stored data payload for this record.

## Indexes

- **userId_name (UNIQUE KEY):** `userId,name`
- **userId (KEY):** `userId`

## Foreign keys

- `userId` references [`account`](db-account#id) (`id`); ON DELETE CASCADE ON UPDATE CASCADE.

---

[Database table index](database)

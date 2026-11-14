# account_sessions

**Table purpose:** Authenticated account sessions and lifecycle state.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`userId`](#userid) | `int(10) unsigned` | No | `—` |
| [`sessionId`](#sessionid) | `varchar(190)` | No | `—` |
| [`created`](#created) | `int(10) unsigned` | No | `—` |
| [`expires`](#expires) | `int(10) unsigned` | No | `—` |
| [`touched`](#touched) | `int(10) unsigned` | No | `—` |
| [`deviceInfo`](#deviceinfo) | `varchar(256)` | No | `—` |
| [`ip`](#ip) | `varchar(45)` | No | `—` |
| [`status`](#status) | `enum('ACTIVE','LOGOUT','FORCEDLOGOUT','EXPIRED')` | No | `—` |

## Description

### userId

The owning account identifier for this record. References [account.id](account.md#id).

### sessionId

PHPSESSID

### created

The creation time for this record.

### expires

timestamp or 0 (never expires)

### touched

timestamp - last used

### deviceInfo

The device info value stored for this record.

### ip

can change; just last used ip

### status

The status for this record.

## Indexes

- **sessionId (UNIQUE KEY):** `sessionId`
- **userId (KEY):** `userId`

## Foreign keys

- `userId` references [`account`](account.md#id) (`id`); ON DELETE CASCADE ON UPDATE CASCADE.

---

[Database table index](../database.md)

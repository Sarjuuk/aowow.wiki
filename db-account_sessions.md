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

The owning account identifier for this record. References [account.id](db-account#id).

<br>

### sessionId

PHPSESSID

<br>

### created

Unix timestamp when the session was created.

<br>

### expires

Unix timestamp when the session expires; `0` means it does not expire.

<br>

### touched

Unix timestamp of the session's most recent activity.

<br>

### deviceInfo

HTTP User-Agent string sent by the client.

<br>

### ip

Most recently observed client IP address.

<br>

### status

Session lifecycle state:

| Value | Meaning |
|---|---|
| `ACTIVE` | Session can be used. |
| `LOGOUT` | User signed out of this session. |
| `FORCEDLOGOUT` | Session was ended by a forced or global sign-out. |
| `EXPIRED` | Session passed its expiry time. |

## Indexes

- **sessionId (UNIQUE KEY):** `sessionId`
- **userId (KEY):** `userId`

## Foreign keys

- `userId` references [`account`](db-account#id) (`id`); ON DELETE CASCADE ON UPDATE CASCADE.

---

[Database table index](database)

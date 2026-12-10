# account_avatars

**Table purpose:** Metadata for custom avatars uploaded by accounts; image files are stored separately.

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

Unique avatar ID, also used in the generated image filename.

<br>

### userId

ID of the account that uploaded the avatar. References [account.id](db-account#id).

<br>

### name

Avatar's display name.

<br>

### size

Size of the generated avatar file, in bytes.

<br>

### when

Upload time as a Unix timestamp in seconds.

<br>

### current

Whether the avatar is selected for the account:

| Value | Meaning |
|---:|---|
| 0 | Not selected |
| 1 | Selected |

<br>

### status

Avatar moderation state. The pending and approved labels are marked as tentative in the application:

| Value | State |
|---:|---|
| 0 | Pending (tentative) |
| 1 | Approved (tentative) |
| 2 | Rejected |

## Indexes

- **id (UNIQUE KEY):** `id`
- **userId (KEY):** `userId`

## Foreign keys

- `userId` references [`account`](db-account#id) (`id`); ON DELETE CASCADE ON UPDATE CASCADE.

---

[Database table index](database)

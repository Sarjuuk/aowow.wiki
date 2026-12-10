# account_profiles

**Table purpose:** Links between user accounts and profiler character profiles.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`accountId`](#accountid) | `int(10) unsigned` | No | `—` |
| [`profileId`](#profileid) | `int(10) unsigned` | No | `—` |
| [`extraFlags`](#extraflags) | `int(10) unsigned` | No | `0` |

## Description

### accountId

The account identifier for this record. References [account.id](db-account#id).

<br>

### profileId

The character profile identifier for this record. References [profiler_profiles.id](db-profiler_profiles#id).

<br>

### extraFlags

Bit flags controlling extra; interpretation depends on the consuming game-data field.

## Indexes

- **accountId_profileId (UNIQUE KEY):** `accountId,profileId`
- **accountId (KEY):** `accountId`
- **profileId (KEY):** `profileId`

## Foreign keys

- `accountId` references [`account`](db-account#id) (`id`); ON DELETE CASCADE ON UPDATE CASCADE.
- `profileId` references [`profiler_profiles`](db-profiler_profiles#id) (`id`); ON DELETE CASCADE ON UPDATE CASCADE.

---

[Database table index](database)

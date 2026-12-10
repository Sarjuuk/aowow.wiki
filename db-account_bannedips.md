# account_bannedips

**Table purpose:** IP addresses temporarily blocked after repeated authentication failures.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`ip`](#ip) | `varchar(45)` | No | `—` |
| [`type`](#type) | `tinyint(4)` | No | `—` |
| [`count`](#count) | `smallint(6)` | No | `—` |
| [`unbanDate`](#unbandate) | `int(11)` | No | `—` |

## Description

### ip

The IP address for this record.

<br>

### type

0: onSignin; 1:onSignup

<br>

### count

nFails

<br>

### unbanDate

automatic remove @ unixtime

## Indexes

- **PRIMARY KEY:** `ip,type`

---

[Database table index](database)

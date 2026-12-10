# comments

**Table purpose:** Community comments attached to site entities.

## Manually collected data

- Contains comments and replies submitted by users.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `int(10) unsigned` | No | `AUTO_INCREMENT` |
| [`type`](#type) | `smallint(5) unsigned` | No | `0` |
| [`typeId`](#typeid) | `mediumint(9)` | No | `0` |
| [`userId`](#userid) | `int(10) unsigned` | Yes | `NULL` |
| [`roles`](#roles) | `smallint(5) unsigned` | No | `—` |
| [`body`](#body) | `text` | No | `—` |
| [`date`](#date) | `int(11)` | No | `—` |
| [`flags`](#flags) | `smallint(6)` | No | `0` |
| [`replyTo`](#replyto) | `int(10) unsigned` | No | `0` |
| [`editUserId`](#edituserid) | `int(10) unsigned` | No | `0` |
| [`editDate`](#editdate) | `int(10) unsigned` | No | `0` |
| [`editCount`](#editcount) | `tinyint(3) unsigned` | No | `0` |
| [`deleteUserId`](#deleteuserid) | `int(10) unsigned` | No | `0` |
| [`deleteDate`](#deletedate) | `int(10) unsigned` | No | `0` |
| [`responseUserId`](#responseuserid) | `int(10) unsigned` | No | `0` |
| [`responseBody`](#responsebody) | `text` | Yes | `NULL` |
| [`responseRoles`](#responseroles) | `smallint(5) unsigned` | No | `0` |

## Description

### id

Comment ID

<br>

### type

Type of Page

<br>

### typeId

ID Of Page

<br>

### userId

User ID References [account.id](db-account#id).

<br>

### roles

The roles value stored for this record.

<br>

### body

Comment text

<br>

### date

Comment timestap

<br>

### flags

deleted, outofdate, sticky

<br>

### replyTo

Reply To, comment ID

<br>

### editUserId

Last Edit User ID References [account.id](db-account#id).

<br>

### editDate

Last Edit Time

<br>

### editCount

Count Of Edits

<br>

### deleteUserId

Identifier for the associated delete user record. References [account.id](db-account#id).

<br>

### deleteDate

The delete date value stored for this record.

<br>

### responseUserId

Identifier for the associated response user record. References [account.id](db-account#id).

<br>

### responseBody

The response body value stored for this record.

<br>

### responseRoles

The response roles value stored for this record.

## Indexes

- **PRIMARY KEY:** `id`
- **type_typeId (KEY):** `type,typeId`
- **FK_acc_co (KEY):** `userId`

## Foreign keys

- `userId` references [`account`](db-account#id) (`id`); ON DELETE SET NULL ON UPDATE CASCADE.

---

[Database table index](database)

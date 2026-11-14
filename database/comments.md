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

### type

Type of Page

### typeId

ID Of Page

### userId

User ID References [account.id](account.md#id).

### roles

The roles value stored for this record.

### body

Comment text

### date

Comment timestap

### flags

deleted, outofdate, sticky

### replyTo

Reply To, comment ID

### editUserId

Last Edit User ID References [account.id](account.md#id).

### editDate

Last Edit Time

### editCount

Count Of Edits

### deleteUserId

Identifier for the associated delete user record. References [account.id](account.md#id).

### deleteDate

The delete date value stored for this record.

### responseUserId

Identifier for the associated response user record. References [account.id](account.md#id).

### responseBody

The response body value stored for this record.

### responseRoles

The response roles value stored for this record.

## Indexes

- **PRIMARY KEY:** `id`
- **type_typeId (KEY):** `type,typeId`
- **FK_acc_co (KEY):** `userId`

## Foreign keys

- `userId` references [`account`](account.md#id) (`id`); ON DELETE SET NULL ON UPDATE CASCADE.

---

[Database table index](../database.md)

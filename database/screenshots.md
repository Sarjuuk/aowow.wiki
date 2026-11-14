# screenshots

**Table purpose:** User-submitted screenshots and moderation metadata.

## Manually collected data

- Contains metadata for user-submitted screenshots and captions.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `int(10) unsigned` | No | `AUTO_INCREMENT` |
| [`type`](#type) | `smallint(5) unsigned` | No | `—` |
| [`typeId`](#typeid) | `mediumint(9)` | No | `—` |
| [`userIdOwner`](#useridowner) | `int(10) unsigned` | Yes | `NULL` |
| [`date`](#date) | `int(10) unsigned` | No | `—` |
| [`width`](#width) | `smallint(5) unsigned` | No | `—` |
| [`height`](#height) | `smallint(5) unsigned` | No | `—` |
| [`caption`](#caption) | `varchar(200)` | Yes | `NULL` |
| [`status`](#status) | `tinyint(3) unsigned` | No | `—` |
| [`userIdApprove`](#useridapprove) | `int(10) unsigned` | Yes | `NULL` |
| [`userIdDelete`](#useriddelete) | `int(10) unsigned` | Yes | `NULL` |

## Description

### id

The row identifier for this record.

### type

The entity type or category for this record.

### typeId

The identifier of the entity selected by type for this record.

### userIdOwner

The user id owner value stored for this record. References [account.id](account.md#id).

### date

The date or timestamp for this record.

### width

The width value stored for this record.

### height

The height value stored for this record.

### caption

The caption value stored for this record.

### status

see defines.php - CC_FLAG_*

### userIdApprove

The user id approve value stored for this record. References [account.id](account.md#id).

### userIdDelete

The user id delete value stored for this record. References [account.id](account.md#id).

## Indexes

- **PRIMARY KEY:** `id`
- **type (KEY):** `type,typeId`
- **FK_acc_ss (KEY):** `userIdOwner`

## Foreign keys

- `userIdOwner` references [`account`](account.md#id) (`id`); ON DELETE SET NULL ON UPDATE CASCADE.

---

[Database table index](../database.md)

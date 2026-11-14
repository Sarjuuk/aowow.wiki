# videos

**Table purpose:** Video links and metadata associated with site content.

## Manually collected data

- Contains user-submitted video links and metadata.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `int(11)` | No | `AUTO_INCREMENT` |
| [`type`](#type) | `smallint(5) unsigned` | No | `—` |
| [`typeId`](#typeid) | `mediumint(9)` | No | `—` |
| [`userIdOwner`](#useridowner) | `int(10) unsigned` | Yes | `NULL` |
| [`date`](#date) | `int(11)` | No | `—` |
| [`videoId`](#videoid) | `varchar(12)` | No | `—` |
| [`pos`](#pos) | `tinyint(3) unsigned` | No | `—` |
| [`url`](#url) | `varchar(64)` | No | `—` |
| [`width`](#width) | `smallint(5) unsigned` | No | `—` |
| [`height`](#height) | `smallint(5) unsigned` | No | `—` |
| [`name`](#name) | `varchar(64)` | Yes | `NULL` |
| [`caption`](#caption) | `varchar(200)` | Yes | `NULL` |
| [`status`](#status) | `int(11)` | No | `—` |
| [`userIdApprove`](#useridapprove) | `int(10) unsigned` | Yes | `NULL` |
| [`userIdeDelete`](#useridedelete) | `int(10) unsigned` | Yes | `NULL` |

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

### videoId

Identifier for the associated video record.

### pos

The pos value stored for this record.

### url

preview thumb

### width

The width value stored for this record.

### height

The height value stored for this record.

### name

The name for this record.

### caption

The caption value stored for this record.

### status

The status for this record.

### userIdApprove

The user id approve value stored for this record. References [account.id](account.md#id).

### userIdeDelete

The user ide delete value stored for this record. References [account.id](account.md#id).

## Indexes

- **PRIMARY KEY:** `id`
- **type (KEY):** `type,typeId`
- **FK_acc_vi (KEY):** `userIdOwner`

## Foreign keys

- `userIdOwner` references [`account`](account.md#id) (`id`); ON DELETE SET NULL ON UPDATE CASCADE.

---

[Database table index](../database.md)

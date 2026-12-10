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

<br>

### type

The entity type of the linked content; `typeId` is its record ID.

<br>

### typeId

ID of the linked content record.

<br>

### userIdOwner

Account that submitted the screenshot. References [account.id](db-account#id).

<br>

### date

Unix timestamp when the screenshot was submitted.

<br>

### width

Image width in pixels.

<br>

### height

Image height in pixels.

<br>

### caption

The caption value stored for this record.

<br>

### status

Moderation flags (CC_FLAG_* define); combine the listed bits as needed:

| Bit | Meaning |
|---:|---|
| `0x1` | Sticky |
| `0x2` | Deleted |
| `0x8` | Approved |

<br>

### userIdApprove

Account that approved the screenshot. References [account.id](db-account#id).

<br>

### userIdDelete

Account that deleted the screenshot. References [account.id](db-account#id).

## Indexes

- **PRIMARY KEY:** `id`
- **type (KEY):** `type,typeId`
- **FK_acc_ss (KEY):** `userIdOwner`

## Foreign keys

- `userIdOwner` references [`account`](db-account#id) (`id`); ON DELETE SET NULL ON UPDATE CASCADE.

---

[Database table index](database)

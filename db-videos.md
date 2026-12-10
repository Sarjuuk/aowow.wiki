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

The entity type of the linked content; `typeId` is its record ID.

### typeId

ID of the linked content record.

### userIdOwner

Account that submitted the video. References [account.id](db-account#id).

### date

Unix timestamp when the video was submitted.

### videoId

YouTube video ID.

### pos

Display order among videos linked to the same content.

### url

Preview thumbnail URL.

### width

Embedded player width in pixels.

### height

Embedded player height in pixels.

### name

The name for this record.

### caption

The caption value stored for this record.

### status

Moderation flags (CC_FLAG_* defines); combine the listed bits as needed:

| Bit | Meaning |
|---:|---|
| `0x1` | Sticky |
| `0x2` | Deleted |
| `0x8` | Approved |

### userIdApprove

Account that approved the video. References [account.id](db-account#id).

### userIdeDelete

Account that deleted the video. References [account.id](db-account#id).

## Indexes

- **PRIMARY KEY:** `id`
- **type (KEY):** `type,typeId`
- **FK_acc_vi (KEY):** `userIdOwner`

## Foreign keys

- `userIdOwner` references [`account`](db-account#id) (`id`); ON DELETE SET NULL ON UPDATE CASCADE.

---

[Database table index](database)

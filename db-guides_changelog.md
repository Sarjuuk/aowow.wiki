# guides_changelog

**Table purpose:** Revision history for community guides.

## Manually collected data

- Retains revisions made to user-authored guides.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `mediumint(8) unsigned` | No | `—` |
| [`rev`](#rev) | `tinyint(3) unsigned` | Yes | `NULL` |
| [`date`](#date) | `int(10) unsigned` | No | `—` |
| [`userId`](#userid) | `mediumint(8) unsigned` | No | `—` |
| [`status`](#status) | `tinyint(3) unsigned` | No | `0` |
| [`msg`](#msg) | `varchar(200)` | Yes | `''` |

## Description

### id

The row identifier for this record.

<br>

### rev

The rev value stored for this record.

<br>

### date

The date or timestamp for this record.

<br>

### userId

The owning account identifier for this record. References [account.id](db-account#id).

<br>

### status

Guide state recorded in this revision:

| Value | State |
|---:|---|
| 0 | No status change |
| 1 | Draft |
| 2 | Awaiting review |
| 3 | Approved |
| 4 | Rejected |
| 5 | Archived |

<br>

### msg

The msg value stored for this record.

## Indexes

- **id (KEY):** `id`

---

[Database table index](database)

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

### rev

The rev value stored for this record.

### date

The date or timestamp for this record.

### userId

The owning account identifier for this record. References [account.id](account.md#id).

### status

The status for this record.

### msg

The msg value stored for this record.

## Indexes

- **id (KEY):** `id`

---

[Database table index](../database.md)

# dbversion

**Table purpose:** Database update versions applied to this database.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`date`](#date) | `int(10) unsigned` | No | `0` |
| [`part`](#part) | `tinyint(3) unsigned` | No | `0` |
| [`sql`](#sql) | `text` | Yes | `NULL` |
| [`build`](#build) | `text` | Yes | `NULL` |

## Description

### date

The date or timestamp for this record.

### part

The part value stored for this record.

### sql

The sql value stored for this record.

### build

The build value stored for this record.

---

[Database table index](../database.md)

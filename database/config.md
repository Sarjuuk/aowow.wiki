# config

**Table purpose:** Persistent site configuration values.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`key`](#key) | `varchar(50)` | No | `—` |
| [`value`](#value) | `varchar(255)` | No | `—` |
| [`default`](#default) | `varchar(255)` | Yes | `NULL` |
| [`cat`](#cat) | `tinyint(3) unsigned` | No | `0` |
| [`flags`](#flags) | `smallint(5) unsigned` | No | `0` |
| [`comment`](#comment) | `varchar(255)` | No | `''` |

## Description

### key

The key value stored for this record.

### value

The stored value for this record.

### default

The default value for this record.

### cat

The cat value stored for this record.

### flags

The bit flags for this record.

### comment

The comment text for this record.

## Indexes

- **PRIMARY KEY:** `key`

---

[Database table index](../database.md)

# profiler_excludes

**Table purpose:** Profiler excludes data for character, guild, or arena-team profiles.

## Manually collected data

- Contains manually maintained exclusions for profiler data.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`type`](#type) | `smallint(5) unsigned` | No | `—` |
| [`typeId`](#typeid) | `mediumint(8) unsigned` | No | `—` |
| [`groups`](#groups) | `smallint(5) unsigned` | No | `—` |
| [`comment`](#comment) | `varchar(50)` | No | `—` |

## Description

### type

The entity type or category for this record.

### typeId

The identifier of the entity selected by type for this record.

### groups

see exclude group defines

### comment

rebuilding profiler files will delete everything without a comment

## Indexes

- **PRIMARY KEY:** `type,typeId`

---

[Database table index](../database.md)

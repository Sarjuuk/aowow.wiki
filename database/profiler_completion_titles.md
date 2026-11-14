# profiler_completion_titles

**Table purpose:** Profiler completion titles data for character, guild, or arena-team profiles.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `int(10) unsigned` | No | `—` |
| [`titleId`](#titleid) | `tinyint(3) unsigned` | No | `—` |

## Description

### id

The row identifier for this record.

### titleId

Identifier for the associated title record. References [titles.id](titles.md#id).

## Indexes

- **id (KEY):** `id`
- **typeId (KEY):** `titleId`

## Foreign keys

- `id` references [`profiler_profiles`](profiler_profiles.md#id) (`id`); ON DELETE CASCADE ON UPDATE CASCADE.

---

[Database table index](../database.md)

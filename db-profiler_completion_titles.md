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

<br>

### titleId

Identifier for the associated title record. References [titles.id](db-titles#id).

## Indexes

- **id (KEY):** `id`
- **typeId (KEY):** `titleId`

## Foreign keys

- `id` references [`profiler_profiles`](db-profiler_profiles#id) (`id`); ON DELETE CASCADE ON UPDATE CASCADE.

---

[Database table index](database)

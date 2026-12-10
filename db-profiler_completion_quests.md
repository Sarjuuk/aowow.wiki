# profiler_completion_quests

**Table purpose:** Profiler completion quests data for character, guild, or arena-team profiles.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `int(10) unsigned` | No | `—` |
| [`questId`](#questid) | `mediumint(8) unsigned` | No | `—` |

## Description

### id

The row identifier for this record.

<br>

### questId

The quest identifier for this record. References [quests.id](db-quests#id).

## Indexes

- **id (KEY):** `id`
- **typeId (KEY):** `questId`

## Foreign keys

- `id` references [`profiler_profiles`](db-profiler_profiles#id) (`id`); ON DELETE CASCADE ON UPDATE CASCADE.

---

[Database table index](database)

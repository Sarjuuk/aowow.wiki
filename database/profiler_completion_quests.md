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

### questId

The quest identifier for this record. References [quests.id](quests.md#id).

## Indexes

- **id (KEY):** `id`
- **typeId (KEY):** `questId`

## Foreign keys

- `id` references [`profiler_profiles`](profiler_profiles.md#id) (`id`); ON DELETE CASCADE ON UPDATE CASCADE.

---

[Database table index](../database.md)

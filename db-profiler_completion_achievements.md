# profiler_completion_achievements

**Table purpose:** Profiler completion achievements data for character, guild, or arena-team profiles.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `int(10) unsigned` | No | `—` |
| [`achievementId`](#achievementid) | `smallint(5) unsigned` | No | `—` |
| [`date`](#date) | `int(10) unsigned` | Yes | `NULL` |

## Description

### id

The row identifier for this record.

<br>

### achievementId

Identifier for the associated achievement record. References [achievement.id](db-achievement#id).

<br>

### date

The date or timestamp for this record.

## Indexes

- **id (KEY):** `id`
- **typeId (KEY):** `achievementId`

## Foreign keys

- `id` references [`profiler_profiles`](db-profiler_profiles#id) (`id`); ON DELETE CASCADE ON UPDATE CASCADE.

---

[Database table index](database)

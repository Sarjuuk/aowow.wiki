# profiler_completion_statistics

**Table purpose:** Profiler completion statistics data for character, guild, or arena-team profiles.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `int(10) unsigned` | No | `—` |
| [`achievementId`](#achievementid) | `smallint(6)` | No | `—` |
| [`date`](#date) | `int(10) unsigned` | Yes | `NULL` |
| [`counter`](#counter) | `smallint(5) unsigned` | Yes | `NULL` |

## Description

### id

The row identifier for this record.

<br>

### achievementId

Identifier for the associated achievement record. References [achievement.id](db-achievement#id).

<br>

### date

The date or timestamp for this record.

<br>

### counter

The counter value stored for this record.

## Indexes

- **id (KEY):** `id`
- **typeId (KEY):** `achievementId`

## Foreign keys

- `id` references [`profiler_profiles`](db-profiler_profiles#id) (`id`); ON DELETE CASCADE ON UPDATE CASCADE.

---

[Database table index](database)

# profiler_completion_skills

**Table purpose:** Profiler completion skills data for character, guild, or arena-team profiles.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `int(10) unsigned` | No | `—` |
| [`skillId`](#skillid) | `smallint(5) unsigned` | No | `—` |
| [`value`](#value) | `smallint(5) unsigned` | Yes | `NULL` |
| [`max`](#max) | `smallint(5) unsigned` | Yes | `NULL` |

## Description

### id

The row identifier for this record.

<br>

### skillId

Identifier for the associated skill record.

<br>

### value

The stored value for this record.

<br>

### max

The maximum for this record.

## Indexes

- **id (KEY):** `id`
- **typeId (KEY):** `skillId`
- **idx_value (KEY):** `value`

## Foreign keys

- `id` references [`profiler_profiles`](db-profiler_profiles#id) (`id`); ON DELETE CASCADE ON UPDATE CASCADE.

---

[Database table index](database)

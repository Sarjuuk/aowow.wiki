# profiler_completion_reputation

**Table purpose:** Profiler completion reputation data for character, guild, or arena-team profiles.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `int(10) unsigned` | No | `—` |
| [`factionId`](#factionid) | `smallint(5) unsigned` | No | `—` |
| [`standing`](#standing) | `mediumint(9)` | Yes | `NULL` |
| [`exalted`](#exalted) | ``tinyint(1) GENERATED ALWAYS AS (`standing` >= 42000) STORED`` | Yes | `—` |

## Description

### id

The row identifier for this record.

<br>

### factionId

Identifier for the associated faction record. References [factions.id](db-factions#id).

<br>

### standing

The standing value stored for this record.

<br>

### exalted

Computed from `standing`; it is true when the standing is at least 42000 and `NULL` when the standing is `NULL`.

## Indexes

- **id (KEY):** `id`
- **typeId (KEY):** `factionId`
- **idx_exalted (KEY):** `exalted`

## Foreign keys

- `id` references [`profiler_profiles`](db-profiler_profiles#id) (`id`); ON DELETE CASCADE ON UPDATE CASCADE.

---

[Database table index](database)

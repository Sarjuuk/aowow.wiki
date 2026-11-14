# profiler_completion_reputation

**Table purpose:** Profiler completion reputation data for character, guild, or arena-team profiles.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `int(10) unsigned` | No | `—` |
| [`factionId`](#factionid) | `smallint(5) unsigned` | No | `—` |
| [`standing`](#standing) | `mediumint(9)` | Yes | `NULL` |
| [`exalted`](#exalted) | `tinyint(1)` | Yes | `—` |

## Description

### id

The row identifier for this record.

### factionId

Identifier for the associated faction record. References [factions.id](factions.md#id).

### standing

The standing value stored for this record.

### exalted
 > `GENERATED ALWAYS AS (standing >= 42000) STORED`

## Indexes

- **id (KEY):** `id`
- **typeId (KEY):** `factionId`
- **idx_exalted (KEY):** `exalted`

## Foreign keys

- `id` references [`profiler_profiles`](profiler_profiles.md#id) (`id`); ON DELETE CASCADE ON UPDATE CASCADE.

---

[Database table index](../database.md)

# profiler_completion_spells

**Table purpose:** Profiler completion spells data for character, guild, or arena-team profiles.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `int(10) unsigned` | No | `—` |
| [`spellId`](#spellid) | `mediumint(8) unsigned` | No | `—` |

## Description

### id

The row identifier for this record.

### spellId

The spell identifier for this record. References [spell.id](spell.md#id).

## Indexes

- **id (KEY):** `id`
- **typeId (KEY):** `spellId`

## Foreign keys

- `id` references [`profiler_profiles`](profiler_profiles.md#id) (`id`); ON DELETE CASCADE ON UPDATE CASCADE.

---

[Database table index](../database.md)

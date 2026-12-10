# spellduration

**Table purpose:** Spell duration and per-level duration scaling values.

## DBC copy

- Created directly from `SpellDuration.dbc` by `DBCReader`.

## Rebuild

- **Setup script:** [spell.ss.php](https://github.com/Sarjuuk/aowow/blob/master/setup/tools/sqlgen/spell.ss.php). **Command:** `php aowow --sql=spell`.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `int signed` | No | `—` |
| [`duration`](#duration) | `int signed` | No | `—` |
| [`durationPerLevel`](#durationperlevel) | `int signed` | No | `—` |
| [`maxDuration`](#maxduration) | `int signed` | No | `—` |

## Description

### id

The record identifier for this spellduration record.

<br>

### duration

The duration for this spellduration record.

<br>

### durationPerLevel

The source DBC's duration per level value for this spellduration record.

<br>

### maxDuration

The source DBC's max duration value for this spellduration record.

## Indexes

- **PRIMARY KEY:** `id`

---

[Database table index](database)

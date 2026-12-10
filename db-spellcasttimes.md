# spellcasttimes

**Table purpose:** Spell cast-time values and per-level scaling.

## DBC copy

- Created directly from `SpellCastTimes.dbc` by `DBCReader`.

## Rebuild

- **Setup script:** [spell.ss.php](https://github.com/Sarjuuk/aowow/blob/master/setup/tools/sqlgen/spell.ss.php). **Command:** `php aowow --sql=spell`.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `int signed` | No | `—` |
| [`castTime`](#casttime) | `int signed` | No | `—` |
| [`castTimePerLevel`](#casttimeperlevel) | `int signed` | No | `—` |
| [`minCastTime`](#mincasttime) | `int signed` | No | `—` |

## Description

### id

The record identifier for this spellcasttimes record.

<br>

### castTime

The source DBC's cast time value for this spellcasttimes record.

<br>

### castTimePerLevel

The source DBC's cast time per level value for this spellcasttimes record.

<br>

### minCastTime

The source DBC's min cast time value for this spellcasttimes record.

## Indexes

- **PRIMARY KEY:** `id`

---

[Database table index](database)

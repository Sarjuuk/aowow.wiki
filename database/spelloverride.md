# spelloverride

**Table purpose:** Client-defined spell-data override records.

## DBC copy

- Created directly from `OverrideSpellData.dbc` by `DBCReader`.

## Rebuild

- **Setup script:** [spelloverride.ss.php](https://github.com/Sarjuuk/aowow/blob/master/setup/tools/sqlgen/spelloverride.ss.php). **Command:** `php aowow --sql=spelloverride`.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `int signed` | No | `—` |
| [`spellId1`](#spellid1-5) | `int signed` | No | `—` |
| [`spellId2`](#spellid1-5) | `int signed` | No | `—` |
| [`spellId3`](#spellid1-5) | `int signed` | No | `—` |
| [`spellId4`](#spellid1-5) | `int signed` | No | `—` |
| [`spellId5`](#spellid1-5) | `int signed` | No | `—` |

## Description

### id

The record identifier for this spelloverride record.

### spellId[1-5]

These fields store the indexed spell id values for indices 1 through 5. References [spell.id](spell.md#id).

## Indexes

- **PRIMARY KEY:** `id`

---

[Database table index](../database.md)

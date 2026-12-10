# spellvariables

**Table purpose:** Variables referenced by spell descriptions.

## DBC copy

- Created directly from `SpellDescriptionVariables.dbc` by `DBCReader`.

## Rebuild

- **Setup script:** [spellvariables.ss.php](https://github.com/Sarjuuk/aowow/blob/master/setup/tools/sqlgen/spellvariables.ss.php). **Command:** `php aowow --sql=spellvariables`.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `int signed` | No | `—` |
| [`vars`](#vars) | `text` | Yes | `NULL` |

## Description

### id

The record identifier for this spellvariables record.

<br>

### vars

The source DBC's vars value for this spellvariables record.

## Indexes

- **PRIMARY KEY:** `id`

---

[Database table index](database)

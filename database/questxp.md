# questxp

**Table purpose:** Quest experience reward values by character level and quest difficulty.

## DBC copy

- Created directly from `QuestXP.dbc` by `DBCReader`.

## Rebuild

- **Setup script:** [quests.ss.php](https://github.com/Sarjuuk/aowow/blob/master/setup/tools/sqlgen/quests.ss.php). **Command:** `php aowow --sql=quests`.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `int signed` | No | `—` |
| [`field1`](#field1-10) | `int signed` | No | `—` |
| [`field2`](#field1-10) | `int signed` | No | `—` |
| [`field3`](#field1-10) | `int signed` | No | `—` |
| [`field4`](#field1-10) | `int signed` | No | `—` |
| [`field5`](#field1-10) | `int signed` | No | `—` |
| [`field6`](#field1-10) | `int signed` | No | `—` |
| [`field7`](#field1-10) | `int signed` | No | `—` |
| [`field8`](#field1-10) | `int signed` | No | `—` |
| [`field9`](#field1-10) | `int signed` | No | `—` |
| [`field10`](#field1-10) | `int signed` | No | `—` |

## Description

### id

The record identifier for this questxp record.

### field[1-10]

These fields store the indexed field values for indices 1 through 10.

## Indexes

- **PRIMARY KEY:** `id`

---

[Database table index](../database.md)

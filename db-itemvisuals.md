# itemvisuals

**Table purpose:** Visual model and effect references used by items.

## DBC copy

- Created directly from `ItemVisuals.dbc` by `DBCReader`.

## Rebuild

- **Setup script:** [itemvisuals.ss.php](https://github.com/Sarjuuk/aowow/blob/master/setup/tools/sqlgen/itemvisuals.ss.php). **Command:** `php aowow --sql=itemvisuals`.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `int signed` | No | `—` |
| [`visualEffectId1`](#visualeffectid1-5) | `int signed` | No | `—` |
| [`visualEffectId2`](#visualeffectid1-5) | `int signed` | No | `—` |
| [`visualEffectId3`](#visualeffectid1-5) | `int signed` | No | `—` |
| [`visualEffectId4`](#visualeffectid1-5) | `int signed` | No | `—` |
| [`visualEffectId5`](#visualeffectid1-5) | `int signed` | No | `—` |

## Description

### id

The record identifier for this itemvisuals record.

<br>

### visualEffectId[1-5]

These fields store the indexed visual effect id values for indices 1 through 5.

## Indexes

- **PRIMARY KEY:** `id`

---

[Database table index](database)

# scalingstatdistribution

**Table purpose:** Stat distributions used when scaling item statistics by level.

## DBC copy

- Created directly from `ScalingStatDistribution.dbc` by `DBCReader`.

## Rebuild

- **Setup script:** [scalingstatdistribution.ss.php](https://github.com/Sarjuuk/aowow/blob/master/setup/tools/sqlgen/scalingstatdistribution.ss.php). **Command:** `php aowow --sql=scalingstatdistribution`.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `int signed` | No | `—` |
| [`statMod1`](#statmod1-10) | `int signed` | No | `—` |
| [`statMod2`](#statmod1-10) | `int signed` | No | `—` |
| [`statMod3`](#statmod1-10) | `int signed` | No | `—` |
| [`statMod4`](#statmod1-10) | `int signed` | No | `—` |
| [`statMod5`](#statmod1-10) | `int signed` | No | `—` |
| [`statMod6`](#statmod1-10) | `int signed` | No | `—` |
| [`statMod7`](#statmod1-10) | `int signed` | No | `—` |
| [`statMod8`](#statmod1-10) | `int signed` | No | `—` |
| [`statMod9`](#statmod1-10) | `int signed` | No | `—` |
| [`statMod10`](#statmod1-10) | `int signed` | No | `—` |
| [`modifier1`](#modifier1-10) | `int signed` | No | `—` |
| [`modifier2`](#modifier1-10) | `int signed` | No | `—` |
| [`modifier3`](#modifier1-10) | `int signed` | No | `—` |
| [`modifier4`](#modifier1-10) | `int signed` | No | `—` |
| [`modifier5`](#modifier1-10) | `int signed` | No | `—` |
| [`modifier6`](#modifier1-10) | `int signed` | No | `—` |
| [`modifier7`](#modifier1-10) | `int signed` | No | `—` |
| [`modifier8`](#modifier1-10) | `int signed` | No | `—` |
| [`modifier9`](#modifier1-10) | `int signed` | No | `—` |
| [`modifier10`](#modifier1-10) | `int signed` | No | `—` |
| [`maxLevel`](#maxlevel) | `int signed` | No | `—` |

## Description

### id

The record identifier for this scalingstatdistribution record.

<br>

### statMod[1-10]

These fields store the indexed stat mod values for indices 1 through 10.

<br>

### modifier[1-10]

These fields store the indexed modifier values for indices 1 through 10.

<br>

### maxLevel

The maximum level for this scalingstatdistribution record.

## Indexes

- **PRIMARY KEY:** `id`

---

[Database table index](database)

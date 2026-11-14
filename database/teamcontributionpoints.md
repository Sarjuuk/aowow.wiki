# teamcontributionpoints

**Table purpose:** Honor contribution-point values by character level.

## DBC copy

- Created directly from `TeamContributionPoints.dbc` by `DBCReader`.

## Rebuild

- **Setup script:** [teamcontributionpoints.ss.php](https://github.com/Sarjuuk/aowow/blob/master/setup/tools/sqlgen/teamcontributionpoints.ss.php). **Command:** `php aowow --sql=teamcontributionpoints`.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `int signed` | No | `—` |
| [`data`](#data) | `float` | No | `—` |

## Description

### id

The record identifier for this teamcontributionpoints record.

### data

The source DBC's data value for this teamcontributionpoints record.

## Indexes

- **PRIMARY KEY:** `id`

---

[Database table index](../database.md)

# taxipath

**Table purpose:** Stores taxipath data used by Aowow.

## Rebuild

- **Setup script:** [taxi.ss.php](https://github.com/Sarjuuk/aowow/blob/master/setup/tools/sqlgen/taxi.ss.php). **Command:** `php aowow --sql=taxi`.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `smallint(5) unsigned` | No | `—` |
| [`startNodeId`](#startnodeid) | `smallint(5) unsigned` | No | `—` |
| [`endNodeId`](#endnodeid) | `smallint(5) unsigned` | No | `—` |

## Description

### id

The row identifier for this record.

<br>

### startNodeId

Identifier for the associated start node record.

<br>

### endNodeId

Identifier for the associated end node record.

## Indexes

- **PRIMARY KEY:** `id`

---

[Database table index](database)

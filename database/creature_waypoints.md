# creature_waypoints

**Table purpose:** Ordered waypoint coordinates for creature paths.

## Rebuild

- **Setup script:** [spawns.ss.php](https://github.com/Sarjuuk/aowow/blob/master/setup/tools/sqlgen/spawns.ss.php). **Command:** `php aowow --sql=spawns --waypoints`.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`creatureOrPath`](#creatureorpath) | `int(11)` | No | `—` |
| [`point`](#point) | `smallint(5) unsigned` | No | `—` |
| [`areaId`](#areaid) | `smallint(5) unsigned` | No | `—` |
| [`floor`](#floor) | `tinyint(4)` | No | `-1` |
| [`posX`](#posx) | `float unsigned` | No | `—` |
| [`posY`](#posy) | `float unsigned` | No | `—` |
| [`wait`](#wait) | `int(10) unsigned` | No | `0` |

## Description

### creatureOrPath

The creature or path value stored for this record.

### point

The point value stored for this record.

### areaId

The area identifier for this record. References [zones.id](zones.md#id).

### floor

The floor value stored for this record.

### posX

The pos x value stored for this record.

### posY

The pos y value stored for this record.

### wait

The wait value stored for this record.

## Indexes

- **PRIMARY KEY:** `creatureOrPath,point,areaId,floor`

---

[Database table index](../database.md)

# creature_waypoints

**Table purpose:** Ordered waypoint coordinates for creature paths.

## Rebuild

- **Setup script:** [spawns.ss.php](https://github.com/Sarjuuk/aowow/blob/master/setup/tools/sqlgen/spawns.ss.php). **Command:** `php aowow --sql=spawns --waypoints`.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`pathId`](#pathid) | `int(10) unsigned` | No | `—` |
| [`point`](#point) | `smallint(5) unsigned` | No | `—` |
| [`areaId`](#areaid) | `smallint(5) unsigned` | No | `—` |
| [`areaX`](#areax) | `float unsigned` | No | `—` |
| [`areaY`](#areay) | `float unsigned` | No | `—` |
| [`floor`](#floor) | `tinyint(4)` | No | `-1` |
| [`mapId`](#mapid) | `smallint(5) unsigned` | No | `—` |
| [`mapX`](#mapx) | `float` | No | `—` |
| [`mapY`](#mapy) | `float` | No | `—` |
| [`wait`](#wait) | `int(10) unsigned` | No | `0` |
| [`action`](#action) | `int(10) unsigned` | No | `—` |
| [`actionChance`](#actionchance) | `smallint(5) unsigned` | No | `—` |

## Description

### pathId

Identifier of the associated creature waypoint path.

<br>

### point

The point value stored for this record.

<br>

### areaId

The area identifier for this record. References [zones.id](db-zones#id).

<br>

### floor

The floor value stored for this record.

<br>

### areaX

The X coordinate within the area.

<br>

### areaY

The Y coordinate within the area.

<br>

### mapId

The map identifier for the waypoint's world position.

<br>

### mapX

The X coordinate in map space.

<br>

### mapY

The Y coordinate in map space.

<br>

### wait

Wait time at the waypoint.

<br>

### action

Action identifier associated with the waypoint.

<br>

### actionChance

Chance, in percent, for the waypoint action to run.

## Indexes

- **PRIMARY KEY:** `pathId,point`
- **idx_map (KEY):** `mapId`

---

[Database table index](database)

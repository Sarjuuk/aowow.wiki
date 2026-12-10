# areatrigger_spawns

**Table purpose:** Area trigger spawn locations, including teleporter destinations.

## Rebuild

- **Setup script:** [spawns.ss.php](https://github.com/Sarjuuk/aowow/blob/master/setup/tools/sqlgen/spawns.ss.php). **Command:** `php aowow --sql=spawns --areatrigger`.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`guid`](#guid) | `int(11)` | No | `—` |
| [`typeId`](#typeid) | `int(10) unsigned` | No | `—` |
| [`flags`](#flags) | `int(10) unsigned` | No | `—` |
| [`areaId`](#areaid) | `smallint(5) unsigned` | No | `—` |
| [`areaX`](#areax) | `float unsigned` | No | `—` |
| [`areaY`](#areay) | `float unsigned` | No | `—` |
| [`floor`](#floor) | `tinyint(3) unsigned` | No | `—` |
| [`mapId`](#mapid) | `smallint(5) unsigned` | No | `—` |
| [`mapX`](#mapx) | `float` | No | `—` |
| [`mapY`](#mapy) | `float` | No | `—` |

## Description

### typeId

Identifier of the area trigger record.

<br>

### guid

The spawn guid. Negative values identify teleporter endpoints.

<br>

### flags

Bit flags identifying special spawn sources, including teleporter destinations and Smart AI summons.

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

The map identifier for the spawn's world position.

<br>

### mapX

The X coordinate in map space.

<br>

### mapY

The Y coordinate in map space.

## Indexes

- **PRIMARY KEY:** `guid`
- **idx_type (KEY):** `typeId`
- **idx_area (KEY):** `areaId`

---

[Database table index](database)

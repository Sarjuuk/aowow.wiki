# objects_spawns

**Table purpose:** Game object spawn locations.

## Rebuild

- **Setup script:** [spawns.ss.php](https://github.com/Sarjuuk/aowow/blob/master/setup/tools/sqlgen/spawns.ss.php). **Command:** `php aowow --sql=spawns --objects`.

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
| [`respawn`](#respawn) | `mediumint(9)` | No | `0` |
| [`spawnMask`](#spawnmask) | `tinyint(3) unsigned` | No | `0` |
| [`phaseMask`](#phasemask) | `int(10) unsigned` | No | `0` |
| [`pathId`](#pathid) | `int(10) unsigned` | No | `0` |
| [`ScriptName`](#scriptname) | `varchar(64)` | Yes | `NULL` |
| [`StringId`](#stringid) | `varchar(64)` | Yes | `NULL` |

## Description

### guid

The game object spawn guid. Negative values identify virtual spawns that are not spawned by default.

### typeId

Identifier of the game object record in [objects.id](db-objects#id).

### flags

Bit flags identifying special spawn sources, including Smart AI summons.

### areaId

The area identifier for this record. References [zones.id](db-zones#id).

### floor

The floor value stored for this record.

### areaX

The X coordinate within the area.

### areaY

The Y coordinate within the area.

### mapId

The map identifier for the spawn's world position.

### mapX

The X coordinate in map space.

### mapY

The Y coordinate in map space.

### respawn

Respawn time in seconds.

### spawnMask

Bit flags controlling spawn; interpretation depends on the consuming game-data field.

### phaseMask

Bit flags controlling phase; interpretation depends on the consuming game-data field.

### pathId

Identifier for the associated transport waypoint path, if any.

### ScriptName

The script name value stored for this record.

### StringId

Identifier for the associated string record.

## Indexes

- **PRIMARY KEY:** `guid`
- **idx_type (KEY):** `typeId`
- **idx_area (KEY):** `areaId`
- **idx_map (KEY):** `mapId`

---

[Database table index](database)

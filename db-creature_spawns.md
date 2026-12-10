# creature_spawns

**Table purpose:** Creature and vehicle spawn locations.

## Rebuild

- **Setup script:** [spawns.ss.php](https://github.com/Sarjuuk/aowow/blob/master/setup/tools/sqlgen/spawns.ss.php). **Command:** `php aowow --sql=spawns --creatures`.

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

The creature spawn guid. Negative values identify virtual spawns that are not spawned by default.

<br>

### typeId

Identifier of the creature record in [creature.id](db-creature#id).

<br>

### flags

Bit flags identifying special spawn sources. Values include teleporter destinations, Smart AI summons, vehicle accessories, and creature summon groups.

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

<br>

### respawn

Respawn time in seconds.

<br>

### spawnMask

Bit flags controlling spawn; interpretation depends on the consuming game-data field.

<br>

### phaseMask

Bit flags controlling phase; interpretation depends on the consuming game-data field.

<br>

### pathId

Identifier for the associated creature waypoint path.

<br>

### ScriptName

The script name value stored for this record.

<br>

### StringId

Identifier for the associated string record.

## Indexes

- **PRIMARY KEY:** `guid`
- **idx_type (KEY):** `typeId`
- **idx_area (KEY):** `areaId`
- **idx_map (KEY):** `mapId`

---

[Database table index](database)

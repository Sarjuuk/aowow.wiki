# spawns

**Table purpose:** World spawn locations for creatures and game objects.

## Rebuild

- **Setup script:** [spawns.ss.php](https://github.com/Sarjuuk/aowow/blob/master/setup/tools/sqlgen/spawns.ss.php). **Command:** `php aowow --sql=spawns`.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`guid`](#guid) | `int(11)` | No | `—` |
| [`type`](#type) | `smallint(5) unsigned` | No | `—` |
| [`typeId`](#typeid) | `int(10) unsigned` | No | `—` |
| [`respawn`](#respawn) | `int(11)` | No | `0` |
| [`spawnMask`](#spawnmask) | `tinyint(3) unsigned` | No | `0` |
| [`phaseMask`](#phasemask) | `smallint(5) unsigned` | No | `0` |
| [`areaId`](#areaid) | `smallint(5) unsigned` | No | `0` |
| [`floor`](#floor) | `tinyint(3) unsigned` | No | `0` |
| [`posX`](#posx) | `float unsigned` | No | `—` |
| [`posY`](#posy) | `float unsigned` | No | `—` |
| [`pathId`](#pathid) | `int(10) unsigned` | No | `0` |
| [`ScriptName`](#scriptname) | `varchar(64)` | Yes | `NULL` |
| [`StringId`](#stringid) | `varchar(64)` | Yes | `NULL` |

## Description

### guid

< 0: vehicle accessory

### type

The entity type or category for this record.

### typeId

The identifier of the entity selected by type for this record.

### respawn

in seconds

### spawnMask

Bit flags controlling spawn; interpretation depends on the consuming game-data field.

### phaseMask

Bit flags controlling phase; interpretation depends on the consuming game-data field.

### areaId

The area identifier for this record. References [zones.id](zones.md#id).

### floor

The floor value stored for this record.

### posX

The pos x value stored for this record.

### posY

The pos y value stored for this record.

### pathId

Identifier for the associated path record.

### ScriptName

The script name value stored for this record.

### StringId

Identifier for the associated string record.

## Indexes

- **PRIMARY KEY:** `guid,type,floor`
- **type_idx (KEY):** `typeId,type`
- **zone_idx (KEY):** `areaId`
- **guid (KEY):** `guid`

---

[Database table index](../database.md)

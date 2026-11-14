# dungeonmap

**Table purpose:** Dungeon-map floor, area, and coordinate metadata.

## DBC copy

- Created directly from `DungeonMap.dbc` by `DBCReader`.

## Rebuild

- **Setup script:** [dungeonmap.ss.php](https://github.com/Sarjuuk/aowow/blob/master/setup/tools/sqlgen/dungeonmap.ss.php). **Command:** `php aowow --sql=dungeonmap`.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `int signed` | No | `—` |
| [`mapId`](#mapid) | `int signed` | No | `—` |
| [`floor`](#floor) | `int signed` | No | `—` |
| [`minY`](#miny) | `float` | No | `—` |
| [`maxY`](#maxy) | `float` | No | `—` |
| [`minX`](#minx) | `float` | No | `—` |
| [`maxX`](#maxx) | `float` | No | `—` |
| [`worldMapAreaId`](#worldmapareaid) | `int signed` | No | `—` |

## Description

### id

The record identifier for this dungeonmap record.

### mapId

The map identifier for this dungeonmap record.

### floor

The source DBC's floor value for this dungeonmap record.

### minY

The source DBC's min y value for this dungeonmap record.

### maxY

The source DBC's max y value for this dungeonmap record.

### minX

The source DBC's min x value for this dungeonmap record.

### maxX

The source DBC's max x value for this dungeonmap record.

### worldMapAreaId

The source DBC's world map area id value for this dungeonmap record. References [zones.id](zones.md#id).

## Indexes

- **PRIMARY KEY:** `id`

---

[Database table index](../database.md)

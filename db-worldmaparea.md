# worldmaparea

**Table purpose:** World-map area identifiers and coordinate bounds.

## DBC copy

- Created directly from `WorldMapArea.dbc` by `DBCReader`.

## Rebuild

- **Setup script:** [worldmaparea.ss.php](https://github.com/Sarjuuk/aowow/blob/master/setup/tools/sqlgen/worldmaparea.ss.php). **Command:** `php aowow --sql=worldmaparea`.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `int signed` | No | `—` |
| [`mapId`](#mapid) | `int signed` | No | `—` |
| [`areaId`](#areaid) | `int signed` | No | `—` |
| [`nameINT`](#nameint) | `text` | Yes | `NULL` |
| [`left`](#left) | `float` | No | `—` |
| [`right`](#right) | `float` | No | `—` |
| [`top`](#top) | `float` | No | `—` |
| [`bottom`](#bottom) | `float` | No | `—` |
| [`defaultDungeonMapId`](#defaultdungeonmapid) | `int signed` | No | `—` |

## Description

### id

The record identifier for this worldmaparea record.

<br>

### mapId

The map identifier for this worldmaparea record.

<br>

### areaId

The area identifier for this worldmaparea record. References [zones.id](db-zones#id).

<br>

### nameINT

The source DBC's name int value for this worldmaparea record.

<br>

### left

The source DBC's left value for this worldmaparea record.

<br>

### right

The source DBC's right value for this worldmaparea record.

<br>

### top

The source DBC's top value for this worldmaparea record.

<br>

### bottom

The source DBC's bottom value for this worldmaparea record.

<br>

### defaultDungeonMapId

The source DBC's default dungeon map id value for this worldmaparea record.

## Indexes

- **PRIMARY KEY:** `id`

---

[Database table index](database)

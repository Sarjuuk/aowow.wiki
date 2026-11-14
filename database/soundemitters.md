# soundemitters

**Table purpose:** World sound-emitter identifiers, positions, and sound references.

## DBC copy

- Created directly from `SoundEmitters.dbc` by `DBCReader`.

## Rebuild

- **Setup script:** [soundemitter.ss.php](https://github.com/Sarjuuk/aowow/blob/master/setup/tools/sqlgen/soundemitter.ss.php). **Command:** `php aowow --sql=soundemitters`.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `int signed` | No | `—` |
| [`posX`](#posx) | `float` | No | `—` |
| [`posY`](#posy) | `float` | No | `—` |
| [`soundId`](#soundid) | `int signed` | No | `—` |
| [`mapId`](#mapid) | `int signed` | No | `—` |

## Description

### id

The record identifier for this soundemitters record.

### posX

The X coordinate for this soundemitters record.

### posY

The Y coordinate for this soundemitters record.

### soundId

The source DBC's sound id value for this soundemitters record. References [sounds.id](sounds.md#id).

### mapId

The map identifier for this soundemitters record.

## Indexes

- **PRIMARY KEY:** `id`

---

[Database table index](../database.md)

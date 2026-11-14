# areatrigger

**Table purpose:** Stores areatrigger data used by Aowow.

## Rebuild

- **Setup script:** [areatrigger.ss.php](https://github.com/Sarjuuk/aowow/blob/master/setup/tools/sqlgen/areatrigger.ss.php). **Command:** `php aowow --sql=areatrigger`.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `int(10) unsigned` | No | `—` |
| [`cuFlags`](#cuflags) | `int(10) unsigned` | No | `0` |
| [`type`](#type) | `smallint(5) unsigned` | No | `—` |
| [`mapId`](#mapid) | `smallint(5) unsigned` | No | `—` |
| [`posX`](#posx) | `float` | No | `—` |
| [`posY`](#posy) | `float` | No | `—` |
| [`orientation`](#orientation) | `float` | No | `—` |
| [`name`](#name) | `varchar(100)` | Yes | `NULL` |
| [`quest`](#quest) | `mediumint(8) unsigned` | Yes | `NULL` |

## Description

### id

The row identifier for this record.

### cuFlags

see defines.php for flags

### type

The entity type or category for this record.

### mapId

world pos. from dbc

### posX

world pos. from dbc

### posY

world pos. from dbc

### orientation

The orientation value stored for this record.

### name

The name for this record.

### quest

The quest identifier for this record. References [quests.id](quests.md#id).

## Indexes

- **PRIMARY KEY:** `id`
- **quest (KEY):** `quest`
- **type (KEY):** `type`

---

[Database table index](../database.md)

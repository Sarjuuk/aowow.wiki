# items_sounds

**Table purpose:** Sound references associated with items records.

## Rebuild

- **Setup script:** [sounds.ss.php](https://github.com/Sarjuuk/aowow/blob/master/setup/tools/sqlgen/sounds.ss.php). **Command:** `php aowow --sql=sounds`.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`soundId`](#soundid) | `smallint(5) unsigned` | No | `—` |
| [`subClassMask`](#subclassmask) | `mediumint(8) unsigned` | No | `—` |

## Description

### soundId

The sound identifier for this record. References [sounds.id](sounds.md#id).

### subClassMask

Bit flags controlling sub class; interpretation depends on the consuming game-data field.

## Indexes

- **PRIMARY KEY:** `soundId`

---

[Database table index](../database.md)

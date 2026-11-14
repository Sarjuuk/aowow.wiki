# sounds_files

**Table purpose:** Stores sounds files data used by Aowow.

## Rebuild

- **Setup script:** [sounds.ss.php](https://github.com/Sarjuuk/aowow/blob/master/setup/tools/sqlgen/sounds.ss.php). **Command:** `php aowow --sql=sounds`.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `smallint(6)` | No | `—` |
| [`file`](#file) | `varchar(75)` | No | `—` |
| [`path`](#path) | `varchar(75)` | No | `—` |
| [`type`](#type) | `enum('OGG','MP3')` | No | `—` |

## Description

### id

<0 not found in client files

### file

The file name or path for this record.

### path

in client

### type

The entity type or category for this record.

## Indexes

- **PRIMARY KEY:** `id`

---

[Database table index](../database.md)

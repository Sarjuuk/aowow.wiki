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
| [`orientation`](#orientation) | `float` | No | `—` |
| [`name`](#name) | `varchar(100)` | Yes | `NULL` |
| [`quest`](#quest) | `mediumint(8) unsigned` | Yes | `NULL` |

## Description

### id

The row identifier for this record.

<br>

### cuFlags

see defines.php for flags

<br>

### type

The entity type or category for this record.

<br>

### orientation

The orientation value stored for this record.

<br>

### name

The name for this record.

<br>

### quest

The quest identifier for this record. References [quests.id](db-quests#id).

## Indexes

- **PRIMARY KEY:** `id`
- **quest (KEY):** `quest`
- **type (KEY):** `type`

---

[Database table index](database)

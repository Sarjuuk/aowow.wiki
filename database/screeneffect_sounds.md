# screeneffect_sounds

**Table purpose:** Sound references associated with screeneffect records.

## Rebuild

- **Setup script:** [sounds.ss.php](https://github.com/Sarjuuk/aowow/blob/master/setup/tools/sqlgen/sounds.ss.php). **Command:** `php aowow --sql=sounds`.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `smallint(5) unsigned` | No | `—` |
| [`name`](#name) | `varchar(40)` | No | `—` |
| [`ambienceDay`](#ambienceday) | `smallint(5) unsigned` | No | `—` |
| [`ambienceNight`](#ambiencenight) | `smallint(5) unsigned` | No | `—` |
| [`musicDay`](#musicday) | `smallint(5) unsigned` | No | `—` |
| [`musicNight`](#musicnight) | `smallint(5) unsigned` | No | `—` |

## Description

### id

The row identifier for this record.

### name

The name for this record.

### ambienceDay

The ambience day value stored for this record.

### ambienceNight

The ambience night value stored for this record.

### musicDay

The music day value stored for this record.

### musicNight

The music night value stored for this record.

## Indexes

- **id (KEY):** `id`

---

[Database table index](../database.md)

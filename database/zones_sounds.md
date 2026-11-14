# zones_sounds

**Table purpose:** Sound references associated with zones records.

## Rebuild

- **Setup script:** [sounds.ss.php](https://github.com/Sarjuuk/aowow/blob/master/setup/tools/sqlgen/sounds.ss.php). **Command:** `php aowow --sql=sounds`.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `smallint(5) unsigned` | No | `—` |
| [`ambienceDay`](#ambienceday) | `smallint(5) unsigned` | No | `—` |
| [`ambienceNight`](#ambiencenight) | `smallint(5) unsigned` | No | `—` |
| [`musicDay`](#musicday) | `smallint(5) unsigned` | No | `—` |
| [`musicNight`](#musicnight) | `smallint(5) unsigned` | No | `—` |
| [`intro`](#intro) | `smallint(5) unsigned` | No | `—` |
| [`worldStateId`](#worldstateid) | `smallint(5) unsigned` | No | `—` |
| [`worldStateValue`](#worldstatevalue) | `smallint(6)` | No | `—` |

## Description

### id

The row identifier for this record.

### ambienceDay

The ambience day value stored for this record.

### ambienceNight

The ambience night value stored for this record.

### musicDay

The music day value stored for this record.

### musicNight

The music night value stored for this record.

### intro

The intro value stored for this record.

### worldStateId

Identifier for the associated world state record.

### worldStateValue

The world state value value stored for this record.

## Indexes

- **id (KEY):** `id`

---

[Database table index](../database.md)

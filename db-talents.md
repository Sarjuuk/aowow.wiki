# talents

**Table purpose:** Stores talents data used by Aowow.

## Rebuild

- **Setup script:** [talents.ss.php](https://github.com/Sarjuuk/aowow/blob/master/setup/tools/sqlgen/talents.ss.php). **Command:** `php aowow --sql=talents`.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `smallint(5) unsigned` | No | `—` |
| [`class`](#class) | `tinyint(3) unsigned` | No | `—` |
| [`petTypeMask`](#pettypemask) | `tinyint(3) unsigned` | No | `—` |
| [`tab`](#tab) | `tinyint(3) unsigned` | No | `—` |
| [`row`](#row) | `tinyint(3) unsigned` | No | `—` |
| [`col`](#col) | `tinyint(3) unsigned` | No | `—` |
| [`spell`](#spell) | `mediumint(8) unsigned` | No | `—` |
| [`rank`](#rank) | `tinyint(3) unsigned` | No | `—` |

## Description

### id

The row identifier for this record.

<br>

### class

The class identifier for this record. References [classes.id](db-classes#id).

<br>

### petTypeMask

Bit flags controlling pet type; interpretation depends on the consuming game-data field.

<br>

### tab

The tab value stored for this record.

<br>

### row

The row value stored for this record.

<br>

### col

The col value stored for this record.

<br>

### spell

The spell identifier for this record. References [spell.id](db-spell#id).

<br>

### rank

The rank or ordering value for this record.

## Indexes

- **PRIMARY KEY:** `id,rank`
- **spell (KEY):** `spell`
- **class (KEY):** `class`

---

[Database table index](database)

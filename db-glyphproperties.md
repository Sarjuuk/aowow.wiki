# glyphproperties

**Table purpose:** Stores glyphproperties data used by Aowow.

## Rebuild

- **Setup script:** [glyphproperties.ss.php](https://github.com/Sarjuuk/aowow/blob/master/setup/tools/sqlgen/glyphproperties.ss.php). **Command:** `php aowow --sql=glyphproperties`.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `smallint(5) unsigned` | No | `—` |
| [`spellId`](#spellid) | `mediumint(8) unsigned` | No | `—` |
| [`typeFlags`](#typeflags) | `tinyint(3) unsigned` | No | `—` |
| [`iconId`](#iconid) | `smallint(5) unsigned` | No | `0` |
| [`iconIdBak`](#iconidbak) | `smallint(5) unsigned` | No | `0` |

## Description

### id

The row identifier for this record.

<br>

### spellId

The spell identifier for this record. References [spell.id](db-spell#id).

<br>

### typeFlags

Bit flags controlling type; interpretation depends on the consuming game-data field.

<br>

### iconId

The icon identifier for this record. References [icons.id](db-icons#id).

<br>

### iconIdBak

The icon id bak value stored for this record.

## Indexes

- **PRIMARY KEY:** `id`

---

[Database table index](database)

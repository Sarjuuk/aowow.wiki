# spelldifficulty

**Table purpose:** Stores spelldifficulty data used by Aowow.

## Rebuild

- **Setup script:** [spelldifficulty.ss.php](https://github.com/Sarjuuk/aowow/blob/master/setup/tools/sqlgen/spelldifficulty.ss.php). **Command:** `php aowow --sql=spelldifficulty`.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`normal10`](#normal10) | `mediumint(8) unsigned` | No | `—` |
| [`normal25`](#normal25) | `mediumint(8) unsigned` | No | `—` |
| [`heroic10`](#heroic10) | `mediumint(8) unsigned` | No | `—` |
| [`heroic25`](#heroic25) | `mediumint(8) unsigned` | No | `—` |
| [`mapType`](#maptype) | `tinyint(3) unsigned` | No | `—` |

## Description

### normal10

10-player normal variant spell identifier; references [spell.id](db-spell#id).

<br>

### normal25

25-player normal variant spell identifier; references [spell.id](db-spell#id).

<br>

### heroic10

10-player heroic variant spell identifier; references [spell.id](db-spell#id).

<br>

### heroic25

25-player heroic variant spell identifier; references [spell.id](db-spell#id).

<br>

### mapType

The map type value stored for this record.

## Indexes

- **normal10 (KEY):** `normal10`
- **normal25 (KEY):** `normal25`
- **heroic10 (KEY):** `heroic10`
- **heroic25 (KEY):** `heroic25`

---

[Database table index](database)

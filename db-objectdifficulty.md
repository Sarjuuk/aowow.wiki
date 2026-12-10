# objectdifficulty

**Table purpose:** Stores objectdifficulty data used by Aowow.

## Manually collected data

- Contains manually maintained mappings between normal and difficulty-specific game objects.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`normal10`](#normal10) | `mediumint(8) unsigned` | No | `—` |
| [`normal25`](#normal25) | `mediumint(8) unsigned` | No | `—` |
| [`heroic10`](#heroic10) | `mediumint(8) unsigned` | No | `—` |
| [`heroic25`](#heroic25) | `mediumint(8) unsigned` | No | `—` |
| [`mapType`](#maptype) | `tinyint(3) unsigned` | No | `—` |
| [`comment`](#comment) | `varchar(100)` | No | `—` |

## Description

### normal10

The normal10 value stored for this record.

<br>

### normal25

The normal25 value stored for this record.

<br>

### heroic10

The heroic10 value stored for this record.

<br>

### heroic25

The heroic25 value stored for this record.

<br>

### mapType

The map type value stored for this record.

<br>

### comment

The comment text for this record.

## Indexes

- **normal10 (KEY):** `normal10`
- **normal25 (KEY):** `normal25`
- **heroic10 (KEY):** `heroic10`
- **heroic25 (KEY):** `heroic25`

---

[Database table index](database)

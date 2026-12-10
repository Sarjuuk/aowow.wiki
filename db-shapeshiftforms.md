# shapeshiftforms

**Table purpose:** Stores shapeshiftforms data used by Aowow.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `tinyint(3) unsigned` | No | `—` |
| [`flags`](#flags) | `smallint(5) unsigned` | No | `—` |
| [`creatureType`](#creaturetype) | `tinyint(4)` | No | `—` |
| [`displayIdA`](#displayida) | `smallint(5) unsigned` | No | `—` |
| [`displayIdH`](#displayidh) | `smallint(5) unsigned` | No | `—` |
| [`spellId1`](#spellid1-8) | `mediumint(8) unsigned` | No | `—` |
| [`spellId2`](#spellid1-8) | `mediumint(8) unsigned` | No | `—` |
| [`spellId3`](#spellid1-8) | `mediumint(8) unsigned` | No | `—` |
| [`spellId4`](#spellid1-8) | `mediumint(8) unsigned` | No | `—` |
| [`spellId5`](#spellid1-8) | `mediumint(8) unsigned` | No | `—` |
| [`spellId6`](#spellid1-8) | `mediumint(8) unsigned` | No | `—` |
| [`spellId7`](#spellid1-8) | `mediumint(8) unsigned` | No | `—` |
| [`spellId8`](#spellid1-8) | `mediumint(8) unsigned` | No | `—` |
| [`comment`](#comment) | `varchar(30)` | Yes | `NULL` |

## Description

### id

The row identifier for this record.

<br>

### flags

The bit flags for this record.

<br>

### creatureType

The creature type value stored for this record.

<br>

### displayIdA

The display id a value stored for this record.

<br>

### displayIdH

The display id h value stored for this record.

<br>

### spellId[1-8]

These fields store the indexed spell id values for indices 1 through 8. References [spell.id](db-spell#id).

<br>

### comment

The comment text for this record.

## Indexes

- **PRIMARY KEY:** `id`

---

[Database table index](database)

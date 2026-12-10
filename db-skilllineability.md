# skilllineability

**Table purpose:** Relationships between skill lines, spells, and their learning requirements.

## DBC copy

- Created directly from `SkillLineAbility.dbc` by `DBCReader`.

## Rebuild

- **Setup script:** [skilllineability.ss.php](https://github.com/Sarjuuk/aowow/blob/master/setup/tools/sqlgen/skilllineability.ss.php). **Command:** `php aowow --sql=skilllineability`.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `int signed` | No | `—` |
| [`skillLineId`](#skilllineid) | `int signed` | No | `—` |
| [`spellId`](#spellid) | `int signed` | No | `—` |
| [`reqRaceMask`](#reqracemask) | `int signed` | No | `—` |
| [`reqClassMask`](#reqclassmask) | `int signed` | No | `—` |
| [`reqSkillLevel`](#reqskilllevel) | `int signed` | No | `—` |
| [`acquireMethod`](#acquiremethod) | `int signed` | No | `—` |
| [`skillLevelGrey`](#skilllevelgrey) | `int signed` | No | `—` |
| [`skillLevelYellow`](#skilllevelyellow) | `int signed` | No | `—` |

## Description

### id

The record identifier for this skilllineability record.

<br>

### skillLineId

The skill-line identifier for this skilllineability record. References [skillline.id](db-skillline#id).

<br>

### spellId

The spell identifier for this skilllineability record. References [spell.id](db-spell#id).

<br>

### reqRaceMask

The source DBC's req race mask value for this skilllineability record.

<br>

### reqClassMask

The source DBC's req class mask value for this skilllineability record.

<br>

### reqSkillLevel

The source DBC's req skill level value for this skilllineability record.

<br>

### acquireMethod

The source DBC's acquire method value for this skilllineability record.

<br>

### skillLevelGrey

The source DBC's skill level grey value for this skilllineability record.

<br>

### skillLevelYellow

The source DBC's skill level yellow value for this skilllineability record.

## Indexes

- **PRIMARY KEY:** `id`

---

[Database table index](database)

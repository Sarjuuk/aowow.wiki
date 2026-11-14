# emotes_sounds

**Table purpose:** Sound references associated with emotes records.

## Rebuild

- **Setup script:** [sounds.ss.php](https://github.com/Sarjuuk/aowow/blob/master/setup/tools/sqlgen/sounds.ss.php). **Command:** `php aowow --sql=sounds`.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`emoteId`](#emoteid) | `smallint(5) unsigned` | No | `—` |
| [`raceId`](#raceid) | `tinyint(3) unsigned` | No | `—` |
| [`gender`](#gender) | `tinyint(3) unsigned` | No | `—` |
| [`soundId`](#soundid) | `smallint(5) unsigned` | No | `—` |

## Description

### emoteId

Identifier for the associated emote record. References [emotes.id](emotes.md#id).

### raceId

The race identifier for this record. References [races.id](races.md#id).

### gender

The gender value for this record.

### soundId

The sound identifier for this record. References [sounds.id](sounds.md#id).

## Indexes

- **emoteId_raceId_gender_soundId (UNIQUE KEY):** `emoteId,raceId,gender,soundId`
- **emoteId (KEY):** `emoteId`
- **raceId (KEY):** `raceId`
- **soundId (KEY):** `soundId`

---

[Database table index](../database.md)

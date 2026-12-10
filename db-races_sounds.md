# races_sounds

**Table purpose:** Sound references associated with races records.

## Rebuild

- **Setup script:** [sounds.ss.php](https://github.com/Sarjuuk/aowow/blob/master/setup/tools/sqlgen/sounds.ss.php). **Command:** `php aowow --sql=sounds`.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`raceId`](#raceid) | `tinyint(3) unsigned` | No | `—` |
| [`soundId`](#soundid) | `smallint(5) unsigned` | No | `—` |
| [`gender`](#gender) | `tinyint(3) unsigned` | No | `—` |

## Description

### raceId

The race identifier for this record. References [races.id](db-races#id).

<br>

### soundId

The sound identifier for this record. References [sounds.id](db-sounds#id).

<br>

### gender

The gender value for this record.

## Indexes

- **race_soundId_gender (UNIQUE KEY):** `raceId,soundId,gender`
- **race (KEY):** `raceId`
- **soundId (KEY):** `soundId`

---

[Database table index](database)

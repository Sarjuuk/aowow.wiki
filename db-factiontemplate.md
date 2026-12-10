# factiontemplate

**Table purpose:** Stores factiontemplate data used by Aowow.

## Rebuild

- **Setup script:** [factions.ss.php](https://github.com/Sarjuuk/aowow/blob/master/setup/tools/sqlgen/factions.ss.php). **Command:** `php aowow --sql=factions`.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `smallint(5) unsigned` | No | `—` |
| [`factionId`](#factionid) | `smallint(5) unsigned` | No | `—` |
| [`flags`](#flags) | `int(10) unsigned` | No | `—` |
| [`A`](#a) | `tinyint(4)` | No | `—` |
| [`H`](#h) | `tinyint(4)` | No | `—` |

## Description

### id

The row identifier for this record.

<br>

### factionId

Identifier for the associated faction record. References [factions.id](db-factions#id).

<br>

### flags

The bit flags for this record.

<br>

### A

Aliance: -1 - hostile, 1 - friendly, 0 - neutral

<br>

### H

Horde: -1 - hostile, 1 - friendly, 0 - neutral

## Indexes

- **PRIMARY KEY:** `id`

---

[Database table index](database)

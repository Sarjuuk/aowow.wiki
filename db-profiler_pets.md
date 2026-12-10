# profiler_pets

**Table purpose:** Pets associated with profiler characters.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `mediumint(8) unsigned` | No | `AUTO_INCREMENT` |
| [`owner`](#owner) | `int(10) unsigned` | Yes | `NULL` |
| [`name`](#name) | `varchar(50)` | Yes | `NULL` |
| [`family`](#family) | `tinyint(3) unsigned` | Yes | `NULL` |
| [`npc`](#npc) | `smallint(5) unsigned` | Yes | `NULL` |
| [`displayId`](#displayid) | `smallint(5) unsigned` | Yes | `NULL` |
| [`talents`](#talents) | `varchar(22)` | Yes | `NULL` |

## Description

### id

The row identifier for this record.

<br>

### owner

The owner value stored for this record. References [profiler_profiles.id](db-profiler_profiles#id).

<br>

### name

The name for this record.

<br>

### family

The family value stored for this record.

<br>

### npc

The npc value stored for this record. References [creature.id](db-creature#id).

<br>

### displayId

Identifier for the associated display record.

<br>

### talents

The talents value stored for this record.

## Indexes

- **PRIMARY KEY:** `id`
- **owner (KEY):** `owner`

## Foreign keys

- `owner` references [`profiler_profiles`](db-profiler_profiles#id) (`id`); ON DELETE CASCADE ON UPDATE CASCADE.

---

[Database table index](database)

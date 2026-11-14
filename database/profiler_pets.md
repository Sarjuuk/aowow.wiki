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

### owner

The owner value stored for this record. References [profiler_profiles.id](profiler_profiles.md#id).

### name

The name for this record.

### family

The family value stored for this record.

### npc

The npc value stored for this record. References [creature.id](creature.md#id).

### displayId

Identifier for the associated display record.

### talents

The talents value stored for this record.

## Indexes

- **PRIMARY KEY:** `id`
- **owner (KEY):** `owner`

## Foreign keys

- `owner` references [`profiler_profiles`](profiler_profiles.md#id) (`id`); ON DELETE CASCADE ON UPDATE CASCADE.

---

[Database table index](../database.md)

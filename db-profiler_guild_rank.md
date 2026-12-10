# profiler_guild_rank

**Table purpose:** Profiler guild rank data for character, guild, or arena-team profiles.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`guildId`](#guildid) | `int(10) unsigned` | No | `0` |
| [`rank`](#rank) | `tinyint(3) unsigned` | No | `—` |
| [`name`](#name) | `varchar(20)` | No | `''` |

## Description

### guildId

The guild identifier for this record. References [profiler_guild.id](db-profiler_guild#id).

<br>

### rank

The rank or ordering value for this record.

<br>

### name

The name for this record.

## Indexes

- **PRIMARY KEY:** `guildId,rank`
- **rank (KEY):** `rank`

## Foreign keys

- `guildId` references [`profiler_guild`](db-profiler_guild#id) (`id`); ON DELETE CASCADE ON UPDATE CASCADE.

---

[Database table index](database)

# profiler_arena_team_member

**Table purpose:** Profiler arena team member data for character, guild, or arena-team profiles.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`arenaTeamId`](#arenateamid) | `int(10) unsigned` | No | `0` |
| [`profileId`](#profileid) | `int(10) unsigned` | No | `0` |
| [`captain`](#captain) | `tinyint(3) unsigned` | No | `0` |
| [`weekGames`](#weekgames) | `smallint(5) unsigned` | No | `0` |
| [`weekWins`](#weekwins) | `smallint(5) unsigned` | No | `0` |
| [`seasonGames`](#seasongames) | `smallint(5) unsigned` | No | `0` |
| [`seasonWins`](#seasonwins) | `smallint(5) unsigned` | No | `0` |
| [`personalRating`](#personalrating) | `smallint(5) unsigned` | No | `0` |

## Description

### arenaTeamId

Identifier for the associated arena team record. References [profiler_arena_team.id](profiler_arena_team.md#id).

### profileId

The character profile identifier for this record. References [profiler_profiles.id](profiler_profiles.md#id).

### captain

The captain value stored for this record.

### weekGames

The week games value stored for this record.

### weekWins

The week wins value stored for this record.

### seasonGames

The season games value stored for this record.

### seasonWins

The season wins value stored for this record.

### personalRating

The personal rating value stored for this record.

## Indexes

- **PRIMARY KEY:** `arenaTeamId,profileId`
- **guid (KEY):** `profileId`

## Foreign keys

- `arenaTeamId` references [`profiler_arena_team`](profiler_arena_team.md#id) (`id`); ON DELETE CASCADE ON UPDATE CASCADE.
- `profileId` references [`profiler_profiles`](profiler_profiles.md#id) (`id`); ON DELETE CASCADE ON UPDATE CASCADE.

---

[Database table index](../database.md)

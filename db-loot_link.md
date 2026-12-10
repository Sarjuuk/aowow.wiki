# loot_link

**Table purpose:** Stores loot link data used by Aowow.

## Manually collected data

- Contains hand-curated loot-source links used to associate loot objects with creatures.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`npcId`](#npcid) | `mediumint(8) unsigned` | No | `—` |
| [`objectId`](#objectid) | `mediumint(8) unsigned` | No | `—` |
| [`difficulty`](#difficulty) | `tinyint(3) unsigned` | No | `1` |
| [`priority`](#priority) | `tinyint(3) unsigned` | No | `—` |
| [`encounterId`](#encounterid) | `mediumint(8) unsigned` | No | `—` |

## Description

### npcId

Identifier for the associated npc record. References [creature.id](db-creature#id).

<br>

### objectId

The game-object identifier for this record. References [objects.id](db-objects#id).

<br>

### difficulty

The difficulty value stored for this record.

<br>

### priority

1: use this npc from group encounter (others 0)

<br>

### encounterId

as title reference

## Indexes

- **npcId_difficulty (UNIQUE KEY):** `npcId,difficulty`
- **objectId (KEY):** `objectId`

---

[Database table index](database)

# quests_startend

**Table purpose:** Stores quests startend data used by Aowow.

## Rebuild

- **Setup script:** [questsstartend.ss.php](https://github.com/Sarjuuk/aowow/blob/master/setup/tools/sqlgen/questsstartend.ss.php). **Command:** `php aowow --sql=quests_startend`.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`type`](#type) | `tinyint(3) unsigned` | No | `—` |
| [`typeId`](#typeid) | `mediumint(8) unsigned` | No | `—` |
| [`questId`](#questid) | `mediumint(8) unsigned` | No | `—` |
| [`method`](#method) | `tinyint(3) unsigned` | No | `—` |
| [`eventId`](#eventid) | `smallint(5) unsigned` | No | `0` |

## Description

### type

The entity type or category for this record.

<br>

### typeId

The identifier of the entity selected by type for this record.

<br>

### questId

The quest identifier for this record. References [quests.id](db-quests#id).

<br>

### method

&0x1: starts; &0x2:ends

<br>

### eventId

Identifier for the associated event record.

## Indexes

- **PRIMARY KEY:** `type,typeId,questId`

---

[Database table index](database)

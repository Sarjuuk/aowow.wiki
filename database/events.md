# events

**Table purpose:** Stores events data used by Aowow.

## Rebuild

- **Setup script:** [events.ss.php](https://github.com/Sarjuuk/aowow/blob/master/setup/tools/sqlgen/events.ss.php). **Command:** `php aowow --sql=events`.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `smallint(5) unsigned` | No | `—` |
| [`holidayId`](#holidayid) | `mediumint(8) unsigned` | No | `0` |
| [`cuFlags`](#cuflags) | `int(10) unsigned` | No | `0` |
| [`startTime`](#starttime) | `int(11)` | No | `—` |
| [`endTime`](#endtime) | `int(11)` | No | `—` |
| [`occurence`](#occurence) | `int(10) unsigned` | No | `—` |
| [`length`](#length) | `int(10) unsigned` | No | `—` |
| [`requires`](#requires) | `varchar(255)` | Yes | `NULL` |
| [`description`](#description-1) | `varchar(255)` | Yes | `NULL` |

## Description

### id

The row identifier for this record.

### holidayId

The holiday identifier for this record. References [holidays.id](holidays.md#id).

### cuFlags

see defines.php for flags

### startTime

The start time value stored for this record.

### endTime

The end time value stored for this record.

### occurence

The occurence value stored for this record.

### length

The length value stored for this record.

### requires

The requires value stored for this record.

### description

The description text for this record.

## Indexes

- **PRIMARY KEY:** `id`
- **holidayId (KEY):** `holidayId`

---

[Database table index](../database.md)

# lock

**Table purpose:** Lock definitions, including lock type and required skill data.

## DBC copy

- Created directly from `Lock.dbc` by `DBCReader`.

## Rebuild

- **Setup script:** [lock.ss.php](https://github.com/Sarjuuk/aowow/blob/master/setup/tools/sqlgen/lock.ss.php). **Command:** `php aowow --sql=lock`.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `int signed` | No | `—` |
| [`type1`](#type1-5) | `int signed` | No | `—` |
| [`type2`](#type1-5) | `int signed` | No | `—` |
| [`type3`](#type1-5) | `int signed` | No | `—` |
| [`type4`](#type1-5) | `int signed` | No | `—` |
| [`type5`](#type1-5) | `int signed` | No | `—` |
| [`properties1`](#properties1-5) | `int signed` | No | `—` |
| [`properties2`](#properties1-5) | `int signed` | No | `—` |
| [`properties3`](#properties1-5) | `int signed` | No | `—` |
| [`properties4`](#properties1-5) | `int signed` | No | `—` |
| [`properties5`](#properties1-5) | `int signed` | No | `—` |
| [`reqSkill1`](#reqskill1-5) | `int signed` | No | `—` |
| [`reqSkill2`](#reqskill1-5) | `int signed` | No | `—` |
| [`reqSkill3`](#reqskill1-5) | `int signed` | No | `—` |
| [`reqSkill4`](#reqskill1-5) | `int signed` | No | `—` |
| [`reqSkill5`](#reqskill1-5) | `int signed` | No | `—` |

## Description

### id

The record identifier for this lock record.

<br>

### type[1-5]

These fields store the indexed type values for indices 1 through 5.

<br>

### properties[1-5]

These fields store the indexed properties values for indices 1 through 5.

<br>

### reqSkill[1-5]

These fields store the indexed req skill values for indices 1 through 5.

## Indexes

- **PRIMARY KEY:** `id`

---

[Database table index](database)

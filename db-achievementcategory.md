# achievementcategory

**Table purpose:** Achievement category hierarchy.

## Rebuild

- **Setup script:** [achievement.ss.php](https://github.com/Sarjuuk/aowow/blob/master/setup/tools/sqlgen/achievement.ss.php). **Command:** `php aowow --sql=achievement`.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `smallint(5) unsigned` | No | `0` |
| [`parentCat`](#parentcat) | `smallint(6)` | No | `0` |
| [`parentCat2`](#parentcat2) | `smallint(6)` | No | `0` |

## Description

### id

The row identifier for this record.

<br>

### parentCat

The parent cat value stored for this record.

<br>

### parentCat2

The parent cat2 value stored for this record.

## Indexes

- **PRIMARY KEY:** `id`

---

[Database table index](database)

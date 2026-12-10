# achievementcriteria

**Table purpose:** Individual achievement completion criteria.

## Rebuild

- **Setup script:** [achievementcriteria.ss.php](https://github.com/Sarjuuk/aowow/blob/master/setup/tools/sqlgen/achievementcriteria.ss.php). **Command:** `php aowow --sql=achievementcriteria`.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `smallint(6)` | No | `—` |
| [`refAchievementId`](#refachievementid) | `smallint(6)` | No | `—` |
| [`type`](#type) | `tinyint(4)` | No | `—` |
| [`value1`](#value1-6) | `int(11)` | No | `—` |
| [`value2`](#value1-6) | `int(11)` | No | `—` |
| [`value3`](#value1-6) | `int(11)` | No | `—` |
| [`value4`](#value1-6) | `int(11)` | No | `—` |
| [`value5`](#value1-6) | `int(11)` | No | `—` |
| [`value6`](#value1-6) | `int(11)` | No | `—` |
| [`name_loc0`](#localized-fields) | `varchar(150)` | Yes | `NULL` |
| [`name_loc2`](#localized-fields) | `varchar(150)` | Yes | `NULL` |
| [`name_loc3`](#localized-fields) | `varchar(150)` | Yes | `NULL` |
| [`name_loc4`](#localized-fields) | `varchar(150)` | Yes | `NULL` |
| [`name_loc6`](#localized-fields) | `varchar(150)` | Yes | `NULL` |
| [`name_loc8`](#localized-fields) | `varchar(150)` | Yes | `NULL` |
| [`completionFlags`](#completionflags) | `tinyint(4)` | No | `—` |
| [`groupFlags`](#groupflags) | `tinyint(4)` | No | `—` |
| [`timeLimit`](#timelimit) | `smallint(6)` | No | `—` |
| [`order`](#order) | `smallint(6)` | No | `—` |

## Description

### id

The row identifier for this record.

<br>

### refAchievementId

Identifier for the associated ref achievement record. References [achievement.id](db-achievement#id).

<br>

### type

The entity type or category for this record.

<br>

### `value[1-6]`

These fields store the indexed value values for indices 1 through 6.

<br>

### Localized fields

Fields `name_locN` store localized values for their corresponding base fields. The numeric suffix identifies the locale:

| Locale ID | Locale code |
|:-:|:-:|
| 0 | `enUS` |
| 2 | `frFR` |
| 3 | `deDE` |
| 4 | `zhCN` |
| 6 | `esES` |
| 8 | `ruRU` |

<br>

### completionFlags

Bit flags controlling completion; interpretation depends on the consuming game-data field.

<br>

### groupFlags

Bit flags controlling group; interpretation depends on the consuming game-data field.

<br>

### timeLimit

The time limit value stored for this record.

<br>

### order

The ordering value for this record.

## Indexes

- **PRIMARY KEY:** `id`
- **idx_type (KEY):** `type`
- **idx_value1 (KEY):** `value1`

---

[Database table index](database)

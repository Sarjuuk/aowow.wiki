# sounds

**Table purpose:** Sound definitions and metadata.

## Rebuild

- **Setup script:** [sounds.ss.php](https://github.com/Sarjuuk/aowow/blob/master/setup/tools/sqlgen/sounds.ss.php). **Command:** `php aowow --sql=sounds`.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `smallint(5) unsigned` | No | `—` |
| [`cat`](#cat) | `tinyint(3) unsigned` | No | `—` |
| [`name`](#name) | `varchar(100)` | No | `—` |
| [`cuFlags`](#cuflags) | `int(10) unsigned` | No | `0` |
| [`soundFile1`](#soundfile1-10) | `smallint(5) unsigned` | Yes | `NULL` |
| [`soundFile2`](#soundfile1-10) | `smallint(5) unsigned` | Yes | `NULL` |
| [`soundFile3`](#soundfile1-10) | `smallint(5) unsigned` | Yes | `NULL` |
| [`soundFile4`](#soundfile1-10) | `smallint(5) unsigned` | Yes | `NULL` |
| [`soundFile5`](#soundfile1-10) | `smallint(5) unsigned` | Yes | `NULL` |
| [`soundFile6`](#soundfile1-10) | `smallint(5) unsigned` | Yes | `NULL` |
| [`soundFile7`](#soundfile1-10) | `smallint(5) unsigned` | Yes | `NULL` |
| [`soundFile8`](#soundfile1-10) | `smallint(5) unsigned` | Yes | `NULL` |
| [`soundFile9`](#soundfile1-10) | `smallint(5) unsigned` | Yes | `NULL` |
| [`soundFile10`](#soundfile1-10) | `smallint(5) unsigned` | Yes | `NULL` |
| [`flags`](#flags) | `mediumint(8) unsigned` | No | `—` |

## Description

### id

The row identifier for this record.

<br>

### cat

The cat value stored for this record.

<br>

### name

The name for this record.

<br>

### cuFlags

see defines.php for flags

<br>

### soundFile[1-10]

These fields store the indexed sound file values for indices 1 through 10.

<br>

### flags

The bit flags for this record.

## Indexes

- **PRIMARY KEY:** `id`
- **cat (KEY):** `cat`
- **name (KEY):** `name`

---

[Database table index](database)

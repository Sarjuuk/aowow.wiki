# icons

**Table purpose:** Icon references and metadata used by the site.

## Rebuild

- **Setup script:** [icons.ss.php](https://github.com/Sarjuuk/aowow/blob/master/setup/tools/sqlgen/icons.ss.php). **Command:** `php aowow --sql=icons`.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `smallint(5) unsigned` | No | `AUTO_INCREMENT` |
| [`cuFlags`](#cuflags) | `int(10) unsigned` | No | `0` |
| [`name`](#name) | `varchar(55)` | No | `''` |
| [`name_source`](#name_source) | `varchar(55)` | No | `''` |

## Description

### id

The row identifier for this record.

<br>

### cuFlags

see defines.php for flags

<br>

### name

The name for this record.

<br>

### name_source

The name source value stored for this record.

## Indexes

- **PRIMARY KEY:** `id`
- **name (KEY):** `name`
- **idx_sourcename (KEY):** `name_source`

---

[Database table index](database)

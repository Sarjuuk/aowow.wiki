# creature_search

**Table purpose:** Search index data associated with creature records.

## Rebuild

- **Setup script:** [search.ss.php](https://github.com/Sarjuuk/aowow/blob/master/setup/tools/sqlgen/search.ss.php). **Command:** `php aowow --sql=search --creature`.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `mediumint(8) unsigned` | No | `—` |
| [`locale`](#locale) | `tinyint(3) unsigned` | No | `—` |
| [`nName`](#nname) | `varchar(100)` | Yes | `NULL` |
| [`nSubname`](#nsubname) | `varchar(100)` | Yes | `NULL` |

## Description

### id

The row identifier for this record.

<br>

### locale

The locale identifier for this record.

<br>

### nName

The n name value stored for this record.

<br>

### nSubname

The n subname value stored for this record.

## Indexes

- **PRIMARY KEY:** `id,locale`
- **idx_ft_na (FULLTEXT KEY):** `nName`
- **idx_ft_na_ex (FULLTEXT KEY):** `nName,nSubname`

---

[Database table index](database)

# items_search

**Table purpose:** Search index data associated with items records.

## Rebuild

- **Setup script:** [search.ss.php](https://github.com/Sarjuuk/aowow/blob/master/setup/tools/sqlgen/search.ss.php). **Command:** `php aowow --sql=search --item`.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `mediumint(8) unsigned` | No | `—` |
| [`locale`](#locale) | `tinyint(3) unsigned` | No | `—` |
| [`nName`](#nname) | `varchar(127)` | Yes | `NULL` |
| [`nDescription`](#ndescription) | `varchar(255)` | Yes | `NULL` |
| [`nEffects`](#neffects) | `text` | Yes | `NULL` |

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

### nDescription

The n description value stored for this record.

<br>

### nEffects

The n effects value stored for this record.

## Indexes

- **PRIMARY KEY:** `id,locale`
- **idx_ft_na (FULLTEXT KEY):** `nName`
- **idx_ft_description (FULLTEXT KEY):** `nDescription`
- **idx_ft_effects (FULLTEXT KEY):** `nEffects`

---

[Database table index](database)

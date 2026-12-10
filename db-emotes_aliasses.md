# emotes_aliasses

**Table purpose:** Stores emotes aliasses data used by Aowow.

## Rebuild

- **Setup script:** [emotes.ss.php](https://github.com/Sarjuuk/aowow/blob/master/setup/tools/sqlgen/emotes.ss.php). **Command:** `php aowow --sql=emotes`.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `smallint(5) unsigned` | No | `—` |
| [`locales`](#locales) | `smallint(5) unsigned` | No | `—` |
| [`command`](#command) | `varchar(20)` | No | `—` |

## Description

### id

The row identifier for this record.

<br>

### locales

The locales value stored for this record.

<br>

### command

The command value stored for this record.

## Indexes

- **id_command (UNIQUE KEY):** `id,command`
- **id (KEY):** `id`

---

[Database table index](database)

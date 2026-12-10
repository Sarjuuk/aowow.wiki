# declinedword

**Table purpose:** Stores declinedword data used by Aowow.

## DBC copy

- This table is populated from `DeclinedWord.dbc`.

## Rebuild

- **Setup script:** [declinedword.ss.php](https://github.com/Sarjuuk/aowow/blob/master/setup/tools/sqlgen/declinedword.ss.php). **Command:** `php aowow --sql=declinedwords`.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `smallint(5) unsigned` | No | `—` |
| [`word`](#word) | `varchar(127)` | No | `—` |

## Description

### id

The row identifier for this record.

<br>

### word

The word value stored for this record.

## Indexes

- **PRIMARY KEY:** `id`

---

[Database table index](database)

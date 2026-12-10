# declinedwordcases

**Table purpose:** Stores declinedwordcases data used by Aowow.

## DBC copy

- This table is populated from `DeclinedWordCases.dbc`.

## Rebuild

- **Setup script:** [declinedword.ss.php](https://github.com/Sarjuuk/aowow/blob/master/setup/tools/sqlgen/declinedword.ss.php). **Command:** `php aowow --sql=declinedwords`.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`wordId`](#wordid) | `smallint(5) unsigned` | No | `—` |
| [`caseIdx`](#caseidx) | `tinyint(3) unsigned` | No | `—` |
| [`word`](#word) | `varchar(131)` | No | `—` |

## Description

### wordId

Identifier for the associated word record.

<br>

### caseIdx

The case idx value stored for this record.

<br>

### word

The word value stored for this record.

## Indexes

- **PRIMARY KEY:** `wordId,caseIdx`

---

[Database table index](database)

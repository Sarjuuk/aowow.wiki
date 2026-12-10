# errors

**Table purpose:** Errors retained for diagnostics.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`date`](#date) | `TIMESTAMP` | No | `CURRENT_TIMESTAMP` |
| [`version`](#version) | `tinyint(3) unsigned` | No | `—` |
| [`occurences`](#occurences) | `smallint` | No | `1` |
| [`phpError`](#phperror) | `smallint(5) unsigned` | No | `—` |
| [`file`](#file) | `varchar(150)` | No | `—` |
| [`line`](#line) | `smallint(5) unsigned` | No | `—` |
| [`query`](#query) | `varchar(250)` | No | `—` |
| [`post`](#post) | `text` | No | `—` |
| [`userGroups`](#usergroups) | `smallint(5) unsigned` | No | `—` |
| [`message`](#message) | `text` | Yes | `NULL` |

## Description

### date

The timestamp when this error was last recorded. It is set on insert and updated when the row changes.

<br>

### version

The version value stored for this record.

<br>

### occurences

The number of times this error has been recorded.

<br>

### phpError

The php error value stored for this record.

<br>

### file

The file name or path for this record.

<br>

### line

The line value stored for this record.

<br>

### query

The query value stored for this record.

<br>

### post

The post value stored for this record.

<br>

### userGroups

The user groups value stored for this record.

<br>

### message

The message value stored for this record.

## Indexes

- **PRIMARY KEY:** `file,line,phpError,version,userGroups`

---

[Database table index](database)

# setup_custom_data

**Table purpose:** Custom data managed by the setup/import process.

## Manually collected data

- Stores manual overrides reapplied to generated tables during setup.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`command`](#command) | `varchar(100)` | No | `''` |
| [`entry`](#entry) | `int(11)` | No | `0` |
| [`field`](#field) | `varchar(100)` | No | `''` |
| [`value`](#value) | `text` | Yes | `NULL` |
| [`comment`](#comment) | `text` | Yes | `NULL` |

## Description

### command

The command value stored for this record.

<br>

### entry

typeId

<br>

### field

The field value stored for this record.

<br>

### value

The stored value for this record.

<br>

### comment

The comment text for this record.

## Indexes

- **aowow_setup_custom_data_command_IDX (KEY):** `command`

---

[Database table index](database)

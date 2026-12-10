# profiler_items

**Table purpose:** Item inventory and equipment associated with profiler characters.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `int(10) unsigned` | Yes | `NULL` |
| [`slot`](#slot) | `tinyint(3) unsigned` | Yes | `NULL` |
| [`item`](#item) | `mediumint(8) unsigned` | Yes | `NULL` |
| [`subItem`](#subitem) | `smallint(6)` | Yes | `NULL` |
| [`permEnchant`](#permenchant) | `mediumint(8) unsigned` | Yes | `NULL` |
| [`tempEnchant`](#tempenchant) | `mediumint(8) unsigned` | Yes | `NULL` |
| [`extraSocket`](#extrasocket) | `tinyint(3) unsigned` | Yes | `NULL` |
| [`gem1`](#gem1-4) | `mediumint(9)` | Yes | `NULL` |
| [`gem2`](#gem1-4) | `mediumint(9)` | Yes | `NULL` |
| [`gem3`](#gem1-4) | `mediumint(9)` | Yes | `NULL` |
| [`gem4`](#gem1-4) | `mediumint(9)` | Yes | `NULL` |

## Description

### id

The row identifier for this record.

<br>

### slot

The slot number for this record.

<br>

### item

The item identifier for this record. References [items.id](db-items#id).

<br>

### subItem

The sub item value stored for this record.

<br>

### permEnchant

The perm enchant value stored for this record.

<br>

### tempEnchant

The temp enchant value stored for this record.

<br>

### extraSocket

not used .. the appropriate gem slot is set to -1 instead

<br>

### gem[1-4]

These fields store the indexed gem values for indices 1 through 4.

## Indexes

- **id_slot (UNIQUE KEY):** `id,slot`
- **id (KEY):** `id`
- **item (KEY):** `item`

## Foreign keys

- `id` references [`profiler_profiles`](db-profiler_profiles#id) (`id`); ON DELETE CASCADE ON UPDATE CASCADE.

---

[Database table index](database)

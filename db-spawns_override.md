# spawns_override

**Table purpose:** Overrides for generated or imported spawn locations.

## Manually collected data

- Contains manually maintained corrections to generated spawn locations.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`type`](#type) | `smallint(5) unsigned` | No | `—` |
| [`typeGuid`](#typeguid) | `mediumint(9)` | No | `—` |
| [`areaId`](#areaid) | `mediumint(8) unsigned` | No | `—` |
| [`floor`](#floor) | `mediumint(8) unsigned` | No | `—` |
| [`revision`](#revision) | `tinyint(3) unsigned` | No | `—` |

## Description

### type

The entity type or category for this record.

<br>

### typeGuid

The type guid value stored for this record.

<br>

### areaId

The area identifier for this record. References [zones.id](db-zones#id).

<br>

### floor

The floor value stored for this record.

<br>

### revision

Aowow revision, when this override was applied

## Indexes

- **PRIMARY KEY:** `type,typeGuid`

---

[Database table index](database)

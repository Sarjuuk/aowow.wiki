# profiler_sync

**Table purpose:** Profiler synchronization state and import metadata.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`realm`](#realm) | `tinyint(3) unsigned` | No | `—` |
| [`realmGUID`](#realmguid) | `int(10) unsigned` | No | `—` |
| [`type`](#type) | `smallint(5) unsigned` | No | `—` |
| [`typeId`](#typeid) | `int(10) unsigned` | No | `—` |
| [`status`](#status) | `tinyint(3) unsigned` | No | `—` |
| [`errorCode`](#errorcode) | `tinyint(3) unsigned` | No | `0` |
| [`lastUpdated`](#lastupdated) | `TIMESTAMP` | No | `CURRENT_TIMESTAMP` |

## Description

### realm

The realm value stored for this record.

### realmGUID

The realm guid value stored for this record.

### type

The entity type or category for this record.

### typeId

The identifier of the entity selected by type for this record.

### lastUpdated

The timestamp when the record was last updated. It is set on insert and updated when the row changes.

### status

Profiler sync state:

| Value | State |
|---:|---|
| 1 | Waiting in the queue |
| 2 | Being processed |
| 3 | Ready |
| 4 | Error |

### errorCode

The error code value stored for this record.

## Indexes

- **realm_realmGUID_type_typeId (UNIQUE KEY):** `realm,realmGUID,type`
- **type_typeId (UNIQUE KEY):** `type,typeId`

---

[Database table index](database)

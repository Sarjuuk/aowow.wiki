# guides

**Table purpose:** Community guide content and publication metadata.

## Manually collected data

- Contains user-authored guide content.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `mediumint(8) unsigned` | No | `AUTO_INCREMENT` |
| [`category`](#category) | `smallint(5) unsigned` | No | `0` |
| [`classId`](#classid) | `tinyint(3) unsigned` | No | `0` |
| [`specId`](#specid) | `tinyint(3)` | No | `-1` |
| [`title`](#title) | `varchar(100)` | No | `''` |
| [`name`](#name) | `varchar(100)` | No | `''` |
| [`description`](#description-1) | `varchar(200)` | No | `''` |
| [`url`](#url) | `varchar(50)` | Yes | `NULL` |
| [`locale`](#locale) | `tinyint(3) unsigned` | No | `0` |
| [`status`](#status) | `tinyint(3) unsigned` | No | `1` |
| [`rev`](#rev) | `tinyint(3) unsigned` | No | `0` |
| [`cuFlags`](#cuflags) | `int(10) unsigned` | No | `0` |
| [`roles`](#roles) | `smallint(5) unsigned` | No | `0` |
| [`views`](#views) | `mediumint(8) unsigned` | No | `0` |
| [`userId`](#userid) | `mediumint(8) unsigned` | Yes | `NULL` |
| [`date`](#date) | `int(10) unsigned` | No | `0` |
| [`approveUserId`](#approveuserid) | `mediumint(8) unsigned` | Yes | `NULL` |
| [`approveDate`](#approvedate) | `int(10) unsigned` | No | `0` |
| [`deleteUserId`](#deleteuserid) | `mediumint(8) unsigned` | Yes | `NULL` |
| [`deleteData`](#deletedata) | `int(10) unsigned` | No | `0` |

## Description

### id

The row identifier for this record.

### category

The category identifier for this record.

### classId

The class identifier for this record. References [classes.id](db-classes#id).

### specId

Identifier for the associated spec record.

### title

title for menus + lists

### name

title for the page tiself

### description

The description text for this record.

### url

The URL for this record.

### locale

The locale identifier for this record.

### status

Publication state:

| Value | State |
|---:|---|
| 0 | None |
| 1 | Draft |
| 2 | Awaiting review |
| 3 | Approved |
| 4 | Rejected |
| 5 | Archived |

### rev

The rev value stored for this record.

### cuFlags

see defines.php for flags

### roles

The roles value stored for this record.

### views

The views value stored for this record.

### userId

The owning account identifier for this record. References [account.id](db-account#id).

### date

The date or timestamp for this record.

### approveUserId

Identifier for the associated approve user record. References [account.id](db-account#id).

### approveDate

The approve date value stored for this record.

### deleteUserId

Identifier for the associated delete user record. References [account.id](db-account#id).

### deleteData

The delete data value stored for this record.

## Indexes

- **PRIMARY KEY:** `id`

---

[Database table index](database)

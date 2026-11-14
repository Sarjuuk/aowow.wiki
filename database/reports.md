# reports

**Table purpose:** User-submitted content reports.

## Manually collected data

- Contains user-submitted reports about site data.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `mediumint(8) unsigned` | No | `AUTO_INCREMENT` |
| [`userId`](#userid) | `mediumint(8) unsigned` | No | `—` |
| [`assigned`](#assigned) | `mediumint(8) unsigned` | No | `0` |
| [`status`](#status) | `tinyint(3) unsigned` | No | `0` |
| [`createDate`](#createdate) | `int(10) unsigned` | No | `—` |
| [`mode`](#mode) | `tinyint(3) unsigned` | No | `—` |
| [`reason`](#reason) | `tinyint(3) unsigned` | No | `—` |
| [`subject`](#subject) | `mediumint(9)` | No | `0` |
| [`ip`](#ip) | `varchar(50)` | No | `—` |
| [`description`](#description-1) | `text` | No | `—` |
| [`userAgent`](#useragent) | `varchar(255)` | No | `—` |
| [`appName`](#appname) | `varchar(32)` | No | `—` |
| [`url`](#url) | `varchar(255)` | No | `—` |
| [`relatedUrl`](#relatedurl) | `varchar(255)` | Yes | `NULL` |
| [`email`](#email) | `varchar(255)` | Yes | `NULL` |

## Description

### id

The row identifier for this record.

### userId

The owning account identifier for this record. References [account.id](account.md#id).

### assigned

The assigned value stored for this record.

### status

0:new; 1:solved; 2:rejected

### createDate

The create date value stored for this record.

### mode

The mode for this record.

### reason

The reason text for this record.

### subject

The subject value stored for this record.

### ip

The IP address for this record.

### description

The description text for this record.

### userAgent

The user agent value stored for this record.

### appName

The app name value stored for this record.

### url

The URL for this record.

### relatedUrl

The related url value stored for this record.

### email

The email address for this record.

## Indexes

- **PRIMARY KEY:** `id`
- **userId (KEY):** `userId`

---

[Database table index](../database.md)

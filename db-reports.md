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

The owning account identifier for this record. References [account.id](db-account#id).

### assigned

Account ID of the staff member assigned to the report; `0` means unassigned.

### status

Report handling state:

| Value | State |
|---:|---|
| 0 | New |
| 1 | Solved |
| 2 | Rejected |

### createDate

Unix timestamp when the report was created.

### mode

Kind of content being reported:

| Value | Content |
|---:|---|
| 0 | General |
| 1 | Comment |
| 2 | Forum post |
| 3 | Screenshot |
| 4 | Character profile |
| 5 | Video |
| 6 | Guide |

### reason

Reason code; the available reasons depend on `mode`.

### subject

ID of the reported content; interpretation depends on `mode`.

### ip

The IP address for this record.

### description

The description text for this record.

### userAgent

HTTP User-Agent string sent by the client.

### appName

Name of the application that submitted the report.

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

[Database table index](database)

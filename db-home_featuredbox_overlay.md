# home_featuredbox_overlay

**Table purpose:** Overlay assets and display settings for featured home-page content.

## Manually collected data

- Contains manually configured overlay content for home-page featured boxes.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`featureId`](#featureid) | `smallint(5) unsigned` | No | `—` |
| [`left`](#left) | `smallint(5) unsigned` | No | `—` |
| [`width`](#width) | `smallint(5) unsigned` | No | `—` |
| [`url`](#url) | `varchar(150)` | No | `—` |
| [`title_loc0`](#title_locn) | `varchar(100)` | Yes | `''` |
| [`title_loc2`](#title_locn) | `varchar(100)` | Yes | `''` |
| [`title_loc3`](#title_locn) | `varchar(100)` | Yes | `''` |
| [`title_loc4`](#title_locn) | `varchar(100)` | Yes | `''` |
| [`title_loc6`](#title_locn) | `varchar(100)` | Yes | `''` |
| [`title_loc8`](#title_locn) | `varchar(100)` | Yes | `''` |

## Description

### featureId

Identifier for the associated feature record.

<br>

### left

The left value stored for this record.

<br>

### width

The width value stored for this record.

<br>

### url

The URL for this record.

<br>

### title_locN

Fields store localized values for their corresponding base fields. The numeric suffix identifies the locale:

| Locale ID | Locale code |
|:-:|:-:|
| 0 | `enUS` |
| 2 | `frFR` |
| 3 | `deDE` |
| 4 | `zhCN` |
| 6 | `esES` |
| 8 | `ruRU` |

## Indexes

- **FK_home_featurebox (KEY):** `featureId`

## Foreign keys

- `featureId` references [`home_featuredbox`](db-home_featuredbox#id) (`id`); ON DELETE CASCADE ON UPDATE CASCADE.

---

[Database table index](database)

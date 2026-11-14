# seo_descriptions

**Table purpose:** Search-engine description text associated with entities.

## Manually collected data

- Contains manually authored search-engine descriptions and translations.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`page`](#page) | `varchar(255)` | No | `—` |
| [`locale`](#locale) | `tinyint(3)` | No | `—` |
| [`description`](#description-1) | `text` | No | `—` |
| [`comment`](#comment) | `varchar(255)` | Yes | `NULL` |

## Description

### page

The page value stored for this record.

### locale

The locale identifier for this record.

### description

The description text for this record.

### comment

The comment text for this record.

## Indexes

- **PRIMARY KEY:** `page,locale`

---

[Database table index](../database.md)

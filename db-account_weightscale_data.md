# account_weightscale_data

**Table purpose:** Account-related weightscale data data.

## Manually collected data

- Stores user-configured stat weights for account-owned weight scales; default presets are also seeded.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `int(11)` | No | `—` |
| [`field`](#field) | `varchar(15)` | No | `—` |
| [`val`](#val) | `smallint(5) unsigned` | No | `—` |

## Description

### id

The row identifier for this record.

<br>

### field

The field value stored for this record.

<br>

### val

The val value stored for this record.

## Indexes

- **id (KEY):** `id`

## Foreign keys

- `id` references [`account_weightscales`](db-account_weightscales#id) (`id`); ON DELETE CASCADE ON UPDATE CASCADE.

---

[Database table index](database)

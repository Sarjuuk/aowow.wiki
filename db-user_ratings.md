# user_ratings

**Table purpose:** User-submitted ratings for supported entities.

## Manually collected data

- Contains user-submitted ratings.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`type`](#type) | `enum('COMMENT','GUIDE')` | No | `—` |
| [`entry`](#entry) | `int(11)` | No | `0` |
| [`userId`](#userid) | `int(10) unsigned` | Yes | `NULL` |
| [`value`](#value) | `tinyint(4)` | No | `0` |

## Description

### type

Entity being rated:

| Value | Entity |
|---|---|
| `COMMENT` | A comment |
| `GUIDE` | A guide |

<br>

### entry

ID of the comment or guide selected by `type`.

<br>

### userId

The owning account identifier for this record. References [account.id](db-account#id).

<br>

### value

Rating submitted by the user. Valid values depend on `type`:

| `type` | Stored values | Meaning |
|---|---|---|
| `COMMENT` | `-2`, `-1`, `1`, `2` | Negative values are downvotes; positive values are upvotes. Magnitude `2` is a supervote. |
| `GUIDE` | `1`-`5` | Guide rating. A submitted `0` removes the rating instead of storing a row. |

## Indexes

- **type (UNIQUE KEY):** `type,entry,userId`
- **FK_acc_co_rate_user (KEY):** `userId`

## Foreign keys

- `userId` references [`account`](db-account#id) (`id`); ON DELETE SET NULL ON UPDATE CASCADE.

---

[Database table index](database)

# account_reputation

**Table purpose:** A ledger of reputation-affecting account actions.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`userId`](#userid) | `int(10) unsigned` | No | `—` |
| [`action`](#action) | `tinyint(3) unsigned` | No | `—` |
| [`amount`](#amount) | `tinyint(3)` | No | `—` |
| [`sourceA`](#sourcea) | `int(10) unsigned` | No | `0` |
| [`sourceB`](#sourceb) | `int(10) unsigned` | No | `0` |
| [`date`](#date) | `int(10) unsigned` | No | `0` |

## Description

### userId

The owning account identifier for this record. References [account.id](db-account#id).

<br>

### action

e.g. upvote a comment

<br>

### amount

The amount for this record.

<br>

### sourceA

e.g. upvoting user

<br>

### sourceB

e.g. upvoted commentId

<br>

### date

The date or timestamp for this record.

## Indexes

- **userId_action_source (UNIQUE KEY):** `userId,action,sourceA,sourceB`
- **userId (KEY):** `userId`

## Foreign keys

- `userId` references [`account`](db-account#id) (`id`); ON DELETE CASCADE ON UPDATE CASCADE.

---

[Database table index](database)

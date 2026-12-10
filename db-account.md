# account

**Table purpose:** Account identities, authentication data, preferences, and moderation state.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `int(10) unsigned` | No | `AUTO_INCREMENT` |
| [`extId`](#extid) | `int(10) unsigned` | Yes | `NULL` |
| [`login`](#login) | `varchar(64)` | No | `''` |
| [`passHash`](#passhash) | `varchar(128)` | No | `—` |
| [`username`](#username) | `varchar(64)` | No | `—` |
| [`email`](#email) | `varchar(64)` | Yes | `NULL` |
| [`joinDate`](#joindate) | `int(10) unsigned` | No | `—` |
| [`dailyVotes`](#dailyvotes) | `smallint(5) unsigned` | No | `0` |
| [`consecutiveVisits`](#consecutivevisits) | `smallint(5) unsigned` | No | `0` |
| [`curIP`](#curip) | `varchar(45)` | No | `''` |
| [`prevIP`](#previp) | `varchar(45)` | No | `''` |
| [`curLogin`](#curlogin) | `int(10) unsigned` | No | `0` |
| [`prevLogin`](#prevlogin) | `int(10) unsigned` | No | `0` |
| [`locale`](#locale) | `tinyint(3) unsigned` | No | `0` |
| [`userGroups`](#usergroups) | `smallint(5) unsigned` | No | `0` |
| [`debug`](#debug) | `tinyint(1)` | No | `0` |
| [`avatar`](#avatar) | `tinyint(4)` | Yes | `0` |
| [`avatarborder`](#avatarborder) | `tinyint(3) unsigned` | No | `2` |
| [`wowicon`](#wowicon) | `varchar(55)` | No | `''` |
| [`title`](#title) | `varchar(50)` | No | `''` |
| [`description`](#description-1) | `text` | No | `''` |
| [`excludeGroups`](#excludegroups) | `smallint(5) unsigned` | No | `1` |
| [`userPerms`](#userperms) | `tinyint(3) unsigned` | No | `0` |
| [`status`](#status) | `tinyint(3) unsigned` | No | `0` |
| [`statusTimer`](#statustimer) | `int(10) unsigned` | No | `0` |
| [`token`](#token) | `varchar(40)` | Yes | `NULL` |
| [`updateValue`](#updatevalue) | `varchar(128)` | Yes | `NULL` |
| [`renameCooldown`](#renamecooldown) | `int(10) unsigned` | No | `0` |

## Description

### id

The row identifier for this record.

### extId

external user id

### login

only used for login

### passHash

The pass hash value stored for this record.

### username

unique; used for for links and display

### email

unique; can be used for login if AUTH_SELF and can be NULL if not

### joinDate

unixtime

### dailyVotes

The daily votes value stored for this record.

### consecutiveVisits

The consecutive visits value stored for this record.

### curIP

The cur ip value stored for this record.

### prevIP

The prev ip value stored for this record.

### curLogin

unixtime

### prevLogin

The prev login value stored for this record.

### locale

Preferred account locale:

| Locale ID | Locale code |
|:-:|---|
| 0 | `enUS` |
| 2 | `frFR` |
| 3 | `deDE` |
| 4 | `zhCN` |
| 6 | `esES` |
| 8 | `ruRU` |

### userGroups

Bitmask of groups assigned to the account.

### debug

Whether IDs are shown in result lists.

### avatar

Avatar source:

| Value | Source |
|---:|---|
| 0 | Default avatar |
| 1 | WoW icon in `wowicon` |
| 2 | Uploaded avatar in [account_avatars](db-account_avatars) |

### avatarborder

Selected avatar border style (`0`-`4`).

### wowicon

Icon name used when `avatar` is `1`.

### title

user can obtain custom titles

### description

The description text for this record.

### excludeGroups

profiler - exclude bitmask

### userPerms

Whether the account has administrative permissions.

### status

Account state:

| Value | State |
|---:|---|
| 0 | No pending account action |
| 1 | Awaiting account confirmation |
| 2 | Recovering username |
| 3 | Recovering password |
| 4 | Changing email |
| 5 | Changing password |
| 6 | Changing username |
| 7 | Account deletion pending |
| 99 | Deleted account stub |

### statusTimer

Unix timestamp when the current temporary status expires; `0` when no timer is active.

### token

identification key for changes to account

### updateValue

temp store for new passHash / email

### renameCooldown

timestamp when rename is available again

## Indexes

- **PRIMARY KEY:** `id`
- **username (UNIQUE KEY):** `username`
- **email (UNIQUE KEY):** `email`

---

[Database table index](database)

# profiler_profiles

**Table purpose:** Character profile identity and state.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `int(10) unsigned` | No | `AUTO_INCREMENT` |
| [`realm`](#realm) | `tinyint(3) unsigned` | Yes | `NULL` |
| [`realmGUID`](#realmguid) | `int(10) unsigned` | Yes | `NULL` |
| [`cuFlags`](#cuflags) | `int(10) unsigned` | No | `0` |
| [`custom`](#custom) | `tinyint(1)` | Yes | `0` |
| [`stub`](#stub) | `tinyint(1)` | Yes | `0` |
| [`deleted`](#deleted) | `tinyint(1)` | Yes | `0` |
| [`sourceId`](#sourceid) | `int(10) unsigned` | Yes | `NULL` |
| [`sourceName`](#sourcename) | `varchar(50)` | Yes | `NULL` |
| [`copy`](#copy) | `int(10) unsigned` | Yes | `NULL` |
| [`icon`](#icon) | `varchar(50)` | Yes | `NULL` |
| [`user`](#user) | `int(10) unsigned` | Yes | `NULL` |
| [`name`](#name) | `varchar(50)` | No | `—` |
| [`renameItr`](#renameitr) | `tinyint(3) unsigned` | Yes | `NULL` |
| [`race`](#race) | `tinyint(3) unsigned` | No | `—` |
| [`class`](#class) | `tinyint(3) unsigned` | No | `—` |
| [`level`](#level) | `tinyint(3) unsigned` | No | `—` |
| [`gender`](#gender) | `tinyint(3) unsigned` | No | `—` |
| [`guild`](#guild) | `int(10) unsigned` | Yes | `NULL` |
| [`guildrank`](#guildrank) | `tinyint(3) unsigned` | Yes | `NULL` |
| [`skincolor`](#skincolor) | `tinyint(3) unsigned` | No | `0` |
| [`hairstyle`](#hairstyle) | `tinyint(3) unsigned` | No | `0` |
| [`haircolor`](#haircolor) | `tinyint(3) unsigned` | No | `0` |
| [`facetype`](#facetype) | `tinyint(3) unsigned` | No | `0` |
| [`features`](#features) | `tinyint(3) unsigned` | No | `0` |
| [`nomodelMask`](#nomodelmask) | `int(10) unsigned` | No | `0` |
| [`title`](#title) | `tinyint(3) unsigned` | No | `0` |
| [`description`](#description-1) | `text` | Yes | `NULL` |
| [`playedtime`](#playedtime) | `int(10) unsigned` | No | `0` |
| [`gearscore`](#gearscore) | `smallint(5) unsigned` | No | `0` |
| [`achievementpoints`](#achievementpoints) | `smallint(5) unsigned` | No | `0` |
| [`lastupdated`](#lastupdated) | `int(11)` | No | `0` |
| [`talenttree1`](#talenttree1-3) | `tinyint(3) unsigned` | No | `0` |
| [`talenttree2`](#talenttree1-3) | `tinyint(3) unsigned` | No | `0` |
| [`talenttree3`](#talenttree1-3) | `tinyint(3) unsigned` | No | `0` |
| [`talentbuild1`](#talentbuild1-2) | `varchar(105)` | No | `''` |
| [`talentbuild2`](#talentbuild1-2) | `varchar(105)` | No | `''` |
| [`glyphs1`](#glyphs1-2) | `varchar(45)` | No | `''` |
| [`glyphs2`](#glyphs1-2) | `varchar(45)` | No | `''` |
| [`activespec`](#activespec) | `tinyint(3) unsigned` | No | `0` |

## Description

### id

The row identifier for this record.

<br>

### realm

The realm value stored for this record.

<br>

### realmGUID

The realm guid value stored for this record.

<br>

### cuFlags

see defines.php for flags

<br>

### custom

custom profile

<br>

### stub

profile stub needs resync

<br>

### deleted

only on custom profiles

<br>

### sourceId

Identifier for the associated source record.

<br>

### sourceName

The source name value stored for this record.

<br>

### copy

The copy value stored for this record.

<br>

### icon

The icon name or identifier for this record.

<br>

### user

The user identifier for this record. References [account.id](db-account#id).

<br>

### name

The name for this record.

<br>

### renameItr

The rename itr value stored for this record.

<br>

### race

The race identifier for this record. References [races.id](db-races#id).

<br>

### class

The class identifier for this record. References [classes.id](db-classes#id).

<br>

### level

The level for this record.

<br>

### gender

The gender value for this record.

<br>

### guild

The guild value stored for this record.

<br>

### guildrank

0: guild master

<br>

### skincolor

The skincolor value stored for this record.

<br>

### hairstyle

The hairstyle value stored for this record.

<br>

### haircolor

The haircolor value stored for this record.

<br>

### facetype

The facetype value stored for this record.

<br>

### features

The features value stored for this record.

<br>

### nomodelMask

Bit flags controlling nomodel; interpretation depends on the consuming game-data field.

<br>

### title

The title text for this record.

<br>

### description

The description text for this record.

<br>

### playedtime

The playedtime value stored for this record.

<br>

### gearscore

The gearscore value stored for this record.

<br>

### achievementpoints

The achievementpoints value stored for this record.

<br>

### lastupdated

The lastupdated value stored for this record.

<br>

### talenttree[1-3]

Index-specific meanings: 1: points spend in 1st tree; 2: points spend in 2nd tree; 3: points spend in 3rd tree.

<br>

### talentbuild[1-2]

These fields store the indexed talentbuild values for indices 1 through 2.

<br>

### glyphs[1-2]

These fields store the indexed glyphs values for indices 1 through 2.

<br>

### activespec

The activespec value stored for this record.

## Indexes

- **PRIMARY KEY:** `id`
- **realm_realmGUID (UNIQUE KEY):** `realm,realmGUID`
- **user (KEY):** `user`
- **guild (KEY):** `guild`
- **name (KEY):** `name`
- **idx_custom (KEY):** `custom`
- **idx_stub (KEY):** `stub`
- **idx_deleted (KEY):** `deleted`
- **idx_race (KEY):** `race`
- **idx_class (KEY):** `class`
- **idx_level (KEY):** `level`
- **idx_guildrank (KEY):** `guildrank`
- **idx_gearscore (KEY):** `gearscore`
- **idx_achievementpoints (KEY):** `achievementpoints`
- **idx_talenttree1 (KEY):** `talenttree1`
- **idx_talenttree2 (KEY):** `talenttree2`
- **idx_talenttree3 (KEY):** `talenttree3`

## Foreign keys

- `guild` references [`profiler_guild`](db-profiler_guild#id) (`id`); ON DELETE SET NULL ON UPDATE CASCADE.

---

[Database table index](database)

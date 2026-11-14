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

### realm

The realm value stored for this record.

### realmGUID

The realm guid value stored for this record.

### cuFlags

see defines.php for flags

### custom

custom profile

### stub

profile stub needs resync

### deleted

only on custom profiles

### sourceId

Identifier for the associated source record.

### sourceName

The source name value stored for this record.

### copy

The copy value stored for this record.

### icon

The icon name or identifier for this record.

### user

The user identifier for this record. References [account.id](account.md#id).

### name

The name for this record.

### renameItr

The rename itr value stored for this record.

### race

The race identifier for this record. References [races.id](races.md#id).

### class

The class identifier for this record. References [classes.id](classes.md#id).

### level

The level for this record.

### gender

The gender value for this record.

### guild

The guild value stored for this record.

### guildrank

0: guild master

### skincolor

The skincolor value stored for this record.

### hairstyle

The hairstyle value stored for this record.

### haircolor

The haircolor value stored for this record.

### facetype

The facetype value stored for this record.

### features

The features value stored for this record.

### nomodelMask

Bit flags controlling nomodel; interpretation depends on the consuming game-data field.

### title

The title text for this record.

### description

The description text for this record.

### playedtime

The playedtime value stored for this record.

### gearscore

The gearscore value stored for this record.

### achievementpoints

The achievementpoints value stored for this record.

### lastupdated

The lastupdated value stored for this record.

### talenttree[1-3]

Index-specific meanings: 1: points spend in 1st tree; 2: points spend in 2nd tree; 3: points spend in 3rd tree.

### talentbuild[1-2]

These fields store the indexed talentbuild values for indices 1 through 2.

### glyphs[1-2]

These fields store the indexed glyphs values for indices 1 through 2.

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

- `guild` references [`profiler_guild`](profiler_guild.md#id) (`id`); ON DELETE SET NULL ON UPDATE CASCADE.

---

[Database table index](../database.md)

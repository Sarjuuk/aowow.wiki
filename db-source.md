# source

**Table purpose:** Source/provenance metadata for imported game data.

## Rebuild

- **Setup script:** [source.ss.php](https://github.com/Sarjuuk/aowow/blob/master/setup/tools/sqlgen/source.ss.php). **Command:** `php aowow --sql=source`.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`type`](#type) | `tinyint(3) unsigned` | No | `—` |
| [`typeId`](#typeid) | `mediumint(9)` | No | `—` |
| [`moreType`](#moretype) | `tinyint(3) unsigned` | Yes | `NULL` |
| [`moreTypeId`](#moretypeid) | `mediumint(8) unsigned` | Yes | `NULL` |
| [`moreZoneId`](#morezoneid) | `mediumint(8) unsigned` | Yes | `NULL` |
| [`moreMask`](#moremask) | `mediumint(8) unsigned` | Yes | `NULL` |
| [`src1`](#src1-24) | `tinyint(3) unsigned` | Yes | `NULL` |
| [`src2`](#src1-24) | `tinyint(3) unsigned` | Yes | `NULL` |
| [`src3`](#src1-24) | `tinyint(3) unsigned` | Yes | `NULL` |
| [`src4`](#src1-24) | `tinyint(3) unsigned` | Yes | `NULL` |
| [`src5`](#src1-24) | `tinyint(3) unsigned` | Yes | `NULL` |
| [`src6`](#src1-24) | `tinyint(3) unsigned` | Yes | `NULL` |
| [`src7`](#src1-24) | `tinyint(3) unsigned` | Yes | `NULL` |
| [`src8`](#src1-24) | `tinyint(3) unsigned` | Yes | `NULL` |
| [`src9`](#src1-24) | `tinyint(3) unsigned` | Yes | `NULL` |
| [`src10`](#src1-24) | `tinyint(3) unsigned` | Yes | `NULL` |
| [`src11`](#src1-24) | `tinyint(3) unsigned` | Yes | `NULL` |
| [`src12`](#src1-24) | `tinyint(3) unsigned` | Yes | `NULL` |
| [`src13`](#src1-24) | `tinyint(3) unsigned` | Yes | `NULL` |
| [`src14`](#src1-24) | `tinyint(3) unsigned` | Yes | `NULL` |
| [`src15`](#src1-24) | `tinyint(3) unsigned` | Yes | `NULL` |
| [`src16`](#src1-24) | `tinyint(3) unsigned` | Yes | `NULL` |
| [`src17`](#src1-24) | `tinyint(3) unsigned` | Yes | `NULL` |
| [`src18`](#src1-24) | `tinyint(3) unsigned` | Yes | `NULL` |
| [`src19`](#src1-24) | `tinyint(3) unsigned` | Yes | `NULL` |
| [`src20`](#src1-24) | `tinyint(3) unsigned` | Yes | `NULL` |
| [`src21`](#src1-24) | `tinyint(3) unsigned` | Yes | `NULL` |
| [`src22`](#src1-24) | `tinyint(3) unsigned` | Yes | `NULL` |
| [`src23`](#src1-24) | `tinyint(3) unsigned` | Yes | `NULL` |
| [`src24`](#src1-24) | `tinyint(3) unsigned` | Yes | `NULL` |

## Description

### type

The entity type or category for this record.

<br>

### typeId

The identifier of the entity selected by type for this record.

<br>

### moreType

The more type value stored for this record.

<br>

### moreTypeId

Identifier for the associated more type record.

<br>

### moreZoneId

Identifier for the associated more zone record. References [zones.id](db-zones#id).

<br>

### moreMask

Bit flags controlling more; interpretation depends on the consuming game-data field.

<br>

### src[1-24]

Index-specific meanings: 
* 1: Crafted
* 2: Drop (npc / object / item) (modeMask)
* 3: PvP (g_sources_pvp)
* 4: Quest (side)
* 5: Vendor
* 6: Trainer
* 7: Discovery
* 8: Redemption
* 9: Talent
* 10: Starter
* 11: Event (special; not holidays) [not used]
* 12: Achievemement
* 13: Misc Source (sourceStringId)
* 14: Black Market [not used]
* 15: Disenchanted
* 16: Fished
* 17: Gathered
* 18: Milled
* 19: Mined
* 20: Prospected
* 21: Pickpocketed
* 22: Salvaged
* 23: Skinned
* 24: In-Game Store [not used].

## Indexes

- **PRIMARY KEY:** `type,typeId`

---

[Database table index](database)

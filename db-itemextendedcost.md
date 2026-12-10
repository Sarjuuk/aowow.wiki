# itemextendedcost

**Table purpose:** Honor, arena, currency, and item requirements for extended-cost purchases.

## DBC copy

- Created directly from `ItemExtendedCost.dbc` by `DBCReader`.

## Rebuild

- **Setup script:** [itemextendedcost.ss.php](https://github.com/Sarjuuk/aowow/blob/master/setup/tools/sqlgen/itemextendedcost.ss.php). **Command:** `php aowow --sql=itemextendedcost`.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `int signed` | No | `—` |
| [`reqHonorPoints`](#reqhonorpoints) | `int signed` | No | `—` |
| [`reqArenaPoints`](#reqarenapoints) | `int signed` | No | `—` |
| [`reqArenaSlot`](#reqarenaslot) | `int signed` | No | `—` |
| [`reqItemId1`](#reqitemid1-5) | `int signed` | No | `—` |
| [`reqItemId2`](#reqitemid1-5) | `int signed` | No | `—` |
| [`reqItemId3`](#reqitemid1-5) | `int signed` | No | `—` |
| [`reqItemId4`](#reqitemid1-5) | `int signed` | No | `—` |
| [`reqItemId5`](#reqitemid1-5) | `int signed` | No | `—` |
| [`itemCount1`](#itemcount1-5) | `int signed` | No | `—` |
| [`itemCount2`](#itemcount1-5) | `int signed` | No | `—` |
| [`itemCount3`](#itemcount1-5) | `int signed` | No | `—` |
| [`itemCount4`](#itemcount1-5) | `int signed` | No | `—` |
| [`itemCount5`](#itemcount1-5) | `int signed` | No | `—` |
| [`reqPersonalRating`](#reqpersonalrating) | `int signed` | No | `—` |

## Description

### id

The record identifier for this itemextendedcost record.

<br>

### reqHonorPoints

The source DBC's req honor points value for this itemextendedcost record.

<br>

### reqArenaPoints

The source DBC's req arena points value for this itemextendedcost record.

<br>

### reqArenaSlot

The source DBC's req arena slot value for this itemextendedcost record.

<br>

### reqItemId[1-5]

These fields store the indexed req item id values for indices 1 through 5. References [items.id](db-items#id).

<br>

### itemCount[1-5]

These fields store the indexed item count values for indices 1 through 5.

<br>

### reqPersonalRating

The source DBC's req personal rating value for this itemextendedcost record.

## Indexes

- **PRIMARY KEY:** `id`

---

[Database table index](database)

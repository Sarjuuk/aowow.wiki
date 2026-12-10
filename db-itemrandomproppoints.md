# itemrandomproppoints

**Table purpose:** Random-property point values by item level and item quality.

## DBC copy

- Created directly from `RandPropPoints.dbc` by `DBCReader`.

## Rebuild

- **Setup script:** [itemrandomproppoints.ss.php](https://github.com/Sarjuuk/aowow/blob/master/setup/tools/sqlgen/itemrandomproppoints.ss.php). **Command:** `php aowow --sql=itemrandomproppoints`.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `int signed` | No | `—` |
| [`epic1`](#epic1-5) | `int signed` | No | `—` |
| [`epic2`](#epic1-5) | `int signed` | No | `—` |
| [`epic3`](#epic1-5) | `int signed` | No | `—` |
| [`epic4`](#epic1-5) | `int signed` | No | `—` |
| [`epic5`](#epic1-5) | `int signed` | No | `—` |
| [`rare1`](#rare1-5) | `int signed` | No | `—` |
| [`rare2`](#rare1-5) | `int signed` | No | `—` |
| [`rare3`](#rare1-5) | `int signed` | No | `—` |
| [`rare4`](#rare1-5) | `int signed` | No | `—` |
| [`rare5`](#rare1-5) | `int signed` | No | `—` |
| [`uncommon1`](#uncommon1-5) | `int signed` | No | `—` |
| [`uncommon2`](#uncommon1-5) | `int signed` | No | `—` |
| [`uncommon3`](#uncommon1-5) | `int signed` | No | `—` |
| [`uncommon4`](#uncommon1-5) | `int signed` | No | `—` |
| [`uncommon5`](#uncommon1-5) | `int signed` | No | `—` |

## Description

### id

The record identifier for this itemrandomproppoints record.

<br>

### epic[1-5]

These fields store the indexed epic values for indices 1 through 5.

<br>

### rare[1-5]

These fields store the indexed rare values for indices 1 through 5.

<br>

### uncommon[1-5]

These fields store the indexed uncommon values for indices 1 through 5.

## Indexes

- **PRIMARY KEY:** `id`

---

[Database table index](database)

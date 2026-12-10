# summonproperties

**Table purpose:** Summoned-unit properties, including faction and behavior flags.

## DBC copy

- Created directly from `SummonProperties.dbc` by `DBCReader`.

## Rebuild

- **Setup script:** [summonproperties.ss.php](https://github.com/Sarjuuk/aowow/blob/master/setup/tools/sqlgen/summonproperties.ss.php). **Command:** `php aowow --sql=summonproperties`.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `int signed` | No | `—` |
| [`control`](#control) | `int unsigned` | No | `—` |
| [`slot`](#slot) | `int unsigned` | No | `—` |

## Description

### id

The record identifier for this summonproperties record.

<br>

### control

The source DBC's control value for this summonproperties record.

<br>

### slot

The source DBC's slot value for this summonproperties record.

## Indexes

- **PRIMARY KEY:** `id`

---

[Database table index](database)

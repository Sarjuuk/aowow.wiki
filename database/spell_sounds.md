# spell_sounds

**Table purpose:** Sound references associated with spell records.

## Rebuild

- **Setup script:** [sounds.ss.php](https://github.com/Sarjuuk/aowow/blob/master/setup/tools/sqlgen/sounds.ss.php). **Command:** `php aowow --sql=sounds`.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `smallint(5) unsigned` | No | `—` |
| [`animation`](#animation) | `smallint(5) unsigned` | No | `0` |
| [`ready`](#ready) | `smallint(5) unsigned` | No | `0` |
| [`precast`](#precast) | `smallint(5) unsigned` | No | `0` |
| [`cast`](#cast) | `smallint(5) unsigned` | No | `0` |
| [`impact`](#impact) | `smallint(5) unsigned` | No | `0` |
| [`state`](#state) | `smallint(5) unsigned` | No | `0` |
| [`statedone`](#statedone) | `smallint(5) unsigned` | No | `0` |
| [`channel`](#channel) | `smallint(5) unsigned` | No | `0` |
| [`casterimpact`](#casterimpact) | `smallint(5) unsigned` | No | `0` |
| [`targetimpact`](#targetimpact) | `smallint(5) unsigned` | No | `0` |
| [`castertargeting`](#castertargeting) | `smallint(5) unsigned` | No | `0` |
| [`missiletargeting`](#missiletargeting) | `smallint(5) unsigned` | No | `0` |
| [`instantarea`](#instantarea) | `smallint(5) unsigned` | No | `0` |
| [`persistentarea`](#persistentarea) | `smallint(5) unsigned` | No | `0` |
| [`casterstate`](#casterstate) | `smallint(5) unsigned` | No | `0` |
| [`targetstate`](#targetstate) | `smallint(5) unsigned` | No | `0` |
| [`missile`](#missile) | `smallint(5) unsigned` | No | `0` |
| [`impactarea`](#impactarea) | `smallint(5) unsigned` | No | `0` |

## Description

### id

SpellVisual.dbc/id

### animation

The animation value stored for this record.

### ready

The ready value stored for this record.

### precast

The precast value stored for this record.

### cast

The cast value stored for this record.

### impact

The impact value stored for this record.

### state

The state for this record.

### statedone

The statedone value stored for this record.

### channel

The channel value stored for this record.

### casterimpact

The casterimpact value stored for this record.

### targetimpact

The targetimpact value stored for this record.

### castertargeting

The castertargeting value stored for this record.

### missiletargeting

The missiletargeting value stored for this record.

### instantarea

The instantarea value stored for this record.

### persistentarea

The persistentarea value stored for this record.

### casterstate

The casterstate value stored for this record.

### targetstate

The targetstate value stored for this record.

### missile

not predicted by js

### impactarea

not predicted by js

## Indexes

- **PRIMARY KEY:** `id`

---

[Database table index](../database.md)

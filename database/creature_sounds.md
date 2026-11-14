# creature_sounds

**Table purpose:** Sound references associated with creature records.

## Rebuild

- **Setup script:** [sounds.ss.php](https://github.com/Sarjuuk/aowow/blob/master/setup/tools/sqlgen/sounds.ss.php). **Command:** `php aowow --sql=sounds`.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `smallint(5) unsigned` | No | `—` |
| [`greeting`](#greeting) | `smallint(5) unsigned` | No | `0` |
| [`farewell`](#farewell) | `smallint(5) unsigned` | No | `0` |
| [`angry`](#angry) | `smallint(5) unsigned` | No | `0` |
| [`exertion`](#exertion) | `smallint(5) unsigned` | No | `0` |
| [`exertioncritical`](#exertioncritical) | `smallint(5) unsigned` | No | `0` |
| [`injury`](#injury) | `smallint(5) unsigned` | No | `0` |
| [`injurycritical`](#injurycritical) | `smallint(5) unsigned` | No | `0` |
| [`death`](#death) | `smallint(5) unsigned` | No | `0` |
| [`stun`](#stun) | `smallint(5) unsigned` | No | `0` |
| [`stand`](#stand) | `smallint(5) unsigned` | No | `0` |
| [`footstep`](#footstep) | `smallint(5) unsigned` | No | `0` |
| [`aggro`](#aggro) | `smallint(5) unsigned` | No | `0` |
| [`wingflap`](#wingflap) | `smallint(5) unsigned` | No | `0` |
| [`wingglide`](#wingglide) | `smallint(5) unsigned` | No | `0` |
| [`alert`](#alert) | `smallint(5) unsigned` | No | `0` |
| [`fidget`](#fidget) | `smallint(5) unsigned` | No | `0` |
| [`customattack`](#customattack) | `smallint(5) unsigned` | No | `0` |
| [`loop`](#loop) | `smallint(5) unsigned` | No | `0` |
| [`jumpstart`](#jumpstart) | `smallint(5) unsigned` | No | `0` |
| [`jumpend`](#jumpend) | `smallint(5) unsigned` | No | `0` |
| [`petattack`](#petattack) | `smallint(5) unsigned` | No | `0` |
| [`petorder`](#petorder) | `smallint(5) unsigned` | No | `0` |
| [`petdismiss`](#petdismiss) | `smallint(5) unsigned` | No | `0` |
| [`birth`](#birth) | `smallint(5) unsigned` | No | `0` |
| [`spellcast`](#spellcast) | `smallint(5) unsigned` | No | `0` |
| [`submerge`](#submerge) | `smallint(5) unsigned` | No | `0` |
| [`submerged`](#submerged) | `smallint(5) unsigned` | No | `0` |
| [`transform`](#transform) | `smallint(5) unsigned` | No | `0` |
| [`transformanimated`](#transformanimated) | `smallint(5) unsigned` | No | `0` |

## Description

### id

CreatureDisplayInfo.dbc/id

### greeting

The greeting value stored for this record.

### farewell

The farewell value stored for this record.

### angry

The angry value stored for this record.

### exertion

The exertion value stored for this record.

### exertioncritical

The exertioncritical value stored for this record.

### injury

The injury value stored for this record.

### injurycritical

The injurycritical value stored for this record.

### death

The death value stored for this record.

### stun

The stun value stored for this record.

### stand

The stand value stored for this record.

### footstep

The footstep value stored for this record.

### aggro

The aggro value stored for this record.

### wingflap

The wingflap value stored for this record.

### wingglide

The wingglide value stored for this record.

### alert

The alert value stored for this record.

### fidget

The fidget value stored for this record.

### customattack

The customattack value stored for this record.

### loop

The loop value stored for this record.

### jumpstart

The jumpstart value stored for this record.

### jumpend

The jumpend value stored for this record.

### petattack

The petattack value stored for this record.

### petorder

The petorder value stored for this record.

### petdismiss

The petdismiss value stored for this record.

### birth

The birth value stored for this record.

### spellcast

The spellcast value stored for this record.

### submerge

The submerge value stored for this record.

### submerged

The submerged value stored for this record.

### transform

The transform value stored for this record.

### transformanimated

The transformanimated value stored for this record.

## Indexes

- **PRIMARY KEY:** `id`

---

[Database table index](../database.md)

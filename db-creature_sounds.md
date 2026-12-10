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

<br>

### greeting

The greeting value stored for this record.

<br>

### farewell

The farewell value stored for this record.

<br>

### angry

The angry value stored for this record.

<br>

### exertion

The exertion value stored for this record.

<br>

### exertioncritical

The exertioncritical value stored for this record.

<br>

### injury

The injury value stored for this record.

<br>

### injurycritical

The injurycritical value stored for this record.

<br>

### death

The death value stored for this record.

<br>

### stun

The stun value stored for this record.

<br>

### stand

The stand value stored for this record.

<br>

### footstep

The footstep value stored for this record.

<br>

### aggro

The aggro value stored for this record.

<br>

### wingflap

The wingflap value stored for this record.

<br>

### wingglide

The wingglide value stored for this record.

<br>

### alert

The alert value stored for this record.

<br>

### fidget

The fidget value stored for this record.

<br>

### customattack

The customattack value stored for this record.

<br>

### loop

The loop value stored for this record.

<br>

### jumpstart

The jumpstart value stored for this record.

<br>

### jumpend

The jumpend value stored for this record.

<br>

### petattack

The petattack value stored for this record.

<br>

### petorder

The petorder value stored for this record.

<br>

### petdismiss

The petdismiss value stored for this record.

<br>

### birth

The birth value stored for this record.

<br>

### spellcast

The spellcast value stored for this record.

<br>

### submerge

The submerge value stored for this record.

<br>

### submerged

The submerged value stored for this record.

<br>

### transform

The transform value stored for this record.

<br>

### transformanimated

The transformanimated value stored for this record.

## Indexes

- **PRIMARY KEY:** `id`

---

[Database table index](database)

# item_stats

**Table purpose:** Stores item stats data used by Aowow.

## Rebuild

- **Setup script:** [itemstats.ss.php](https://github.com/Sarjuuk/aowow/blob/master/setup/tools/sqlgen/itemstats.ss.php). **Command:** `php aowow --sql=stats`.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`type`](#type) | `smallint(5) unsigned` | No | `—` |
| [`typeId`](#typeid) | `mediumint(8)` | No | `—` |
| [`nsockets`](#nsockets) | `tinyint(3) unsigned` | No | `0` |
| [`dps`](#dps) | `float(8,2)` | Yes | `NULL` |
| [`damagetype`](#damagetype) | `tinyint(4)` | Yes | `NULL` |
| [`dmgmin1`](#dmgmin1) | `mediumint(5) unsigned` | Yes | `NULL` |
| [`dmgmax1`](#dmgmax1) | `mediumint(5) unsigned` | Yes | `NULL` |
| [`speed`](#speed) | `float(8,2)` | Yes | `NULL` |
| [`mledps`](#mledps) | `float(8,2)` | Yes | `NULL` |
| [`mledmgmin`](#mledmgmin) | `mediumint(5) unsigned` | Yes | `NULL` |
| [`mledmgmax`](#mledmgmax) | `mediumint(5) unsigned` | Yes | `NULL` |
| [`mlespeed`](#mlespeed) | `float(8,2)` | Yes | `NULL` |
| [`rgddps`](#rgddps) | `float(8,2)` | Yes | `NULL` |
| [`rgddmgmin`](#rgddmgmin) | `mediumint(5) unsigned` | Yes | `NULL` |
| [`rgddmgmax`](#rgddmgmax) | `mediumint(5) unsigned` | Yes | `NULL` |
| [`rgdspeed`](#rgdspeed) | `float(8,2)` | Yes | `NULL` |
| [`dmg`](#dmg) | `float(8,2)` | No | `0.00` |
| [`mana`](#mana) | `mediumint(6)` | No | `0` |
| [`health`](#health) | `mediumint(6)` | No | `0` |
| [`agi`](#agi) | `mediumint(6)` | No | `0` |
| [`str`](#str) | `mediumint(6)` | No | `0` |
| [`int`](#int) | `mediumint(6)` | No | `0` |
| [`spi`](#spi) | `mediumint(6)` | No | `0` |
| [`sta`](#sta) | `mediumint(6)` | No | `0` |
| [`energy`](#energy) | `mediumint(6)` | No | `0` |
| [`rage`](#rage) | `mediumint(6)` | No | `0` |
| [`focus`](#focus) | `mediumint(6)` | No | `0` |
| [`runic`](#runic) | `mediumint(6)` | No | `0` |
| [`defrtng`](#defrtng) | `mediumint(6)` | No | `0` |
| [`dodgertng`](#dodgertng) | `mediumint(6)` | No | `0` |
| [`parryrtng`](#parryrtng) | `mediumint(6)` | No | `0` |
| [`blockrtng`](#blockrtng) | `mediumint(6)` | No | `0` |
| [`mlehitrtng`](#mlehitrtng) | `mediumint(6)` | No | `0` |
| [`rgdhitrtng`](#rgdhitrtng) | `mediumint(6)` | No | `0` |
| [`splhitrtng`](#splhitrtng) | `mediumint(6)` | No | `0` |
| [`mlecritstrkrtng`](#mlecritstrkrtng) | `mediumint(6)` | No | `0` |
| [`rgdcritstrkrtng`](#rgdcritstrkrtng) | `mediumint(6)` | No | `0` |
| [`splcritstrkrtng`](#splcritstrkrtng) | `mediumint(6)` | No | `0` |
| [`_mlehitrtng`](#_mlehitrtng) | `mediumint(6)` | No | `0` |
| [`_rgdhitrtng`](#_rgdhitrtng) | `mediumint(6)` | No | `0` |
| [`_splhitrtng`](#_splhitrtng) | `mediumint(6)` | No | `0` |
| [`_mlecritstrkrtng`](#_mlecritstrkrtng) | `mediumint(6)` | No | `0` |
| [`_rgdcritstrkrtng`](#_rgdcritstrkrtng) | `mediumint(6)` | No | `0` |
| [`_splcritstrkrtng`](#_splcritstrkrtng) | `mediumint(6)` | No | `0` |
| [`mlehastertng`](#mlehastertng) | `mediumint(6)` | No | `0` |
| [`rgdhastertng`](#rgdhastertng) | `mediumint(6)` | No | `0` |
| [`splhastertng`](#splhastertng) | `mediumint(6)` | No | `0` |
| [`hitrtng`](#hitrtng) | `mediumint(6)` | No | `0` |
| [`critstrkrtng`](#critstrkrtng) | `mediumint(6)` | No | `0` |
| [`_hitrtng`](#_hitrtng) | `mediumint(6)` | No | `0` |
| [`_critstrkrtng`](#_critstrkrtng) | `mediumint(6)` | No | `0` |
| [`resirtng`](#resirtng) | `mediumint(6)` | No | `0` |
| [`hastertng`](#hastertng) | `mediumint(6)` | No | `0` |
| [`exprtng`](#exprtng) | `mediumint(6)` | No | `0` |
| [`atkpwr`](#atkpwr) | `mediumint(6)` | No | `0` |
| [`mleatkpwr`](#mleatkpwr) | `mediumint(6)` | No | `0` |
| [`rgdatkpwr`](#rgdatkpwr) | `mediumint(6)` | No | `0` |
| [`feratkpwr`](#feratkpwr) | `mediumint(6)` | No | `0` |
| [`splheal`](#splheal) | `mediumint(6)` | No | `0` |
| [`spldmg`](#spldmg) | `mediumint(6)` | No | `0` |
| [`manargn`](#manargn) | `mediumint(6)` | No | `0` |
| [`armorpenrtng`](#armorpenrtng) | `mediumint(6)` | No | `0` |
| [`splpwr`](#splpwr) | `mediumint(6)` | No | `0` |
| [`healthrgn`](#healthrgn) | `mediumint(6)` | No | `0` |
| [`splpen`](#splpen) | `mediumint(6)` | No | `0` |
| [`block`](#block) | `mediumint(6)` | No | `0` |
| [`mastrtng`](#mastrtng) | `mediumint(6)` | No | `0` |
| [`armor`](#armor) | `mediumint(6)` | No | `0` |
| [`armorbonus`](#armorbonus) | `mediumint(6)` | Yes | `NULL` |
| [`firres`](#firres) | `mediumint(6)` | No | `0` |
| [`frores`](#frores) | `mediumint(6)` | No | `0` |
| [`holres`](#holres) | `mediumint(6)` | No | `0` |
| [`shares`](#shares) | `mediumint(6)` | No | `0` |
| [`natres`](#natres) | `mediumint(6)` | No | `0` |
| [`arcres`](#arcres) | `mediumint(6)` | No | `0` |
| [`firsplpwr`](#firsplpwr) | `mediumint(6)` | No | `0` |
| [`frosplpwr`](#frosplpwr) | `mediumint(6)` | No | `0` |
| [`holsplpwr`](#holsplpwr) | `mediumint(6)` | No | `0` |
| [`shasplpwr`](#shasplpwr) | `mediumint(6)` | No | `0` |
| [`natsplpwr`](#natsplpwr) | `mediumint(6)` | No | `0` |
| [`arcsplpwr`](#arcsplpwr) | `mediumint(6)` | No | `0` |

## Description

### type

The entity type or category for this record.

### typeId

The identifier of the entity selected by type for this record.

### nsockets

The nsockets value stored for this record.

### dps

The dps value stored for this record.

### damagetype

The damagetype value stored for this record.

### dmgmin1

The dmgmin1 value stored for this record.

### dmgmax1

The dmgmax1 value stored for this record.

### speed

The speed value for this record.

### mledps

The mledps value stored for this record.

### mledmgmin

The mledmgmin value stored for this record.

### mledmgmax

The mledmgmax value stored for this record.

### mlespeed

The mlespeed value stored for this record.

### rgddps

The rgddps value stored for this record.

### rgddmgmin

The rgddmgmin value stored for this record.

### rgddmgmax

The rgddmgmax value stored for this record.

### rgdspeed

The rgdspeed value stored for this record.

### dmg

The dmg value stored for this record.

### mana

The mana value for this record.

### health

The health value for this record.

### agi

The agi value stored for this record.

### str

The str value stored for this record.

### int

The int value stored for this record.

### spi

The spi value stored for this record.

### sta

The sta value stored for this record.

### energy

The energy value stored for this record.

### rage

The rage value stored for this record.

### focus

The focus value stored for this record.

### runic

The runic value stored for this record.

### defrtng

The defrtng value stored for this record.

### dodgertng

The dodgertng value stored for this record.

### parryrtng

The parryrtng value stored for this record.

### blockrtng

The blockrtng value stored for this record.

### mlehitrtng

The mlehitrtng value stored for this record.

### rgdhitrtng

The rgdhitrtng value stored for this record.

### splhitrtng

The splhitrtng value stored for this record.

### mlecritstrkrtng

The mlecritstrkrtng value stored for this record.

### rgdcritstrkrtng

The rgdcritstrkrtng value stored for this record.

### splcritstrkrtng

The splcritstrkrtng value stored for this record.

### _mlehitrtng

The  mlehitrtng value stored for this record.

### _rgdhitrtng

The  rgdhitrtng value stored for this record.

### _splhitrtng

The  splhitrtng value stored for this record.

### _mlecritstrkrtng

The  mlecritstrkrtng value stored for this record.

### _rgdcritstrkrtng

The  rgdcritstrkrtng value stored for this record.

### _splcritstrkrtng

The  splcritstrkrtng value stored for this record.

### mlehastertng

The mlehastertng value stored for this record.

### rgdhastertng

The rgdhastertng value stored for this record.

### splhastertng

The splhastertng value stored for this record.

### hitrtng

The hitrtng value stored for this record.

### critstrkrtng

The critstrkrtng value stored for this record.

### _hitrtng

The  hitrtng value stored for this record.

### _critstrkrtng

The  critstrkrtng value stored for this record.

### resirtng

The resirtng value stored for this record.

### hastertng

The hastertng value stored for this record.

### exprtng

The exprtng value stored for this record.

### atkpwr

The atkpwr value stored for this record.

### mleatkpwr

The mleatkpwr value stored for this record.

### rgdatkpwr

The rgdatkpwr value stored for this record.

### feratkpwr

The feratkpwr value stored for this record.

### splheal

The splheal value stored for this record.

### spldmg

The spldmg value stored for this record.

### manargn

The manargn value stored for this record.

### armorpenrtng

The armorpenrtng value stored for this record.

### splpwr

The splpwr value stored for this record.

### healthrgn

The healthrgn value stored for this record.

### splpen

The splpen value stored for this record.

### block

The block value stored for this record.

### mastrtng

The mastrtng value stored for this record.

### armor

The armor value stored for this record.

### armorbonus

The armorbonus value stored for this record.

### firres

The firres value stored for this record.

### frores

The frores value stored for this record.

### holres

The holres value stored for this record.

### shares

The shares value stored for this record.

### natres

The natres value stored for this record.

### arcres

The arcres value stored for this record.

### firsplpwr

The firsplpwr value stored for this record.

### frosplpwr

The frosplpwr value stored for this record.

### holsplpwr

The holsplpwr value stored for this record.

### shasplpwr

The shasplpwr value stored for this record.

### natsplpwr

The natsplpwr value stored for this record.

### arcsplpwr

The arcsplpwr value stored for this record.

## Indexes

- **PRIMARY KEY:** `type,typeId`

---

[Database table index](../database.md)

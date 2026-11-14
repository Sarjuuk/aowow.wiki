# scalingstatvalues

**Table purpose:** Level-based values used to calculate scaled item statistics.

## DBC copy

- Created directly from `ScalingStatValues.dbc` by `DBCReader`.

## Rebuild

- **Setup script:** [scalingstatvalues.ss.php](https://github.com/Sarjuuk/aowow/blob/master/setup/tools/sqlgen/scalingstatvalues.ss.php). **Command:** `php aowow --sql=scalingstatvalues`.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `int signed` | No | `—` |
| [`shoulderMultiplier`](#shouldermultiplier) | `int signed` | No | `—` |
| [`trinketMultiplier`](#trinketmultiplier) | `int signed` | No | `—` |
| [`weaponMultiplier`](#weaponmultiplier) | `int signed` | No | `—` |
| [`rangedMultiplier`](#rangedmultiplier) | `int signed` | No | `—` |
| [`clothShoulderArmor`](#clothshoulderarmor) | `int signed` | No | `—` |
| [`leatherShoulderArmor`](#leathershoulderarmor) | `int signed` | No | `—` |
| [`mailShoulderArmor`](#mailshoulderarmor) | `int signed` | No | `—` |
| [`plateShoulderArmor`](#plateshoulderarmor) | `int signed` | No | `—` |
| [`weaponDPS1H`](#weapondps1h) | `int signed` | No | `—` |
| [`weaponDPS2H`](#weapondps2h) | `int signed` | No | `—` |
| [`casterDPS1H`](#casterdps1h) | `int signed` | No | `—` |
| [`casterDPS2H`](#casterdps2h) | `int signed` | No | `—` |
| [`rangedDPS`](#rangeddps) | `int signed` | No | `—` |
| [`wandDPS`](#wanddps) | `int signed` | No | `—` |
| [`spellPower`](#spellpower) | `int signed` | No | `—` |
| [`primBudged`](#primbudged) | `int signed` | No | `—` |
| [`tertBudged`](#tertbudged) | `int signed` | No | `—` |
| [`clothCloakArmor`](#clothcloakarmor) | `int signed` | No | `—` |
| [`clothChestArmor`](#clothchestarmor) | `int signed` | No | `—` |
| [`leatherChestArmor`](#leatherchestarmor) | `int signed` | No | `—` |
| [`mailChestArmor`](#mailchestarmor) | `int signed` | No | `—` |
| [`plateChestArmor`](#platechestarmor) | `int signed` | No | `—` |

## Description

### id

The record identifier for this scalingstatvalues record.

### shoulderMultiplier

The source DBC's shoulder multiplier value for this scalingstatvalues record.

### trinketMultiplier

The source DBC's trinket multiplier value for this scalingstatvalues record.

### weaponMultiplier

The source DBC's weapon multiplier value for this scalingstatvalues record.

### rangedMultiplier

The source DBC's ranged multiplier value for this scalingstatvalues record.

### clothShoulderArmor

The source DBC's cloth shoulder armor value for this scalingstatvalues record.

### leatherShoulderArmor

The source DBC's leather shoulder armor value for this scalingstatvalues record.

### mailShoulderArmor

The source DBC's mail shoulder armor value for this scalingstatvalues record.

### plateShoulderArmor

The source DBC's plate shoulder armor value for this scalingstatvalues record.

### weaponDPS1H
### weaponDPS2H

These fields store the indexed weapon dpsh values for indices 1 through 2.

### casterDPS1H
### casterDPS2H

These fields store the indexed caster dpsh values for indices 1 through 2.

### rangedDPS

The source DBC's ranged dps value for this scalingstatvalues record.

### wandDPS

The source DBC's wand dps value for this scalingstatvalues record.

### spellPower

The source DBC's spell power value for this scalingstatvalues record.

### primBudged

The source DBC's prim budged value for this scalingstatvalues record.

### tertBudged

The source DBC's tert budged value for this scalingstatvalues record.

### clothCloakArmor

The source DBC's cloth cloak armor value for this scalingstatvalues record.

### clothChestArmor

The source DBC's cloth chest armor value for this scalingstatvalues record.

### leatherChestArmor

The source DBC's leather chest armor value for this scalingstatvalues record.

### mailChestArmor

The source DBC's mail chest armor value for this scalingstatvalues record.

### plateChestArmor

The source DBC's plate chest armor value for this scalingstatvalues record.

## Indexes

- **PRIMARY KEY:** `id`

---

[Database table index](../database.md)

# itemenchantmentcondition

**Table purpose:** Condition records used to determine whether item enchantments apply.

## DBC copy

- Created directly from `SpellItemEnchantmentCondition.dbc` by `DBCReader`.

## Rebuild

- **Setup script:** [itemenchantmentcondition.ss.php](https://github.com/Sarjuuk/aowow/blob/master/setup/tools/sqlgen/itemenchantmentcondition.ss.php). **Command:** `php aowow --sql=itemenchantmentcondition`.

## Structure

| Field | Data type | Nullable | Default |
|---|---|---:|---|
| [`id`](#id) | `int signed` | No | `—` |
| [`ltOperandType1`](#ltoperandtype1-5) | `tinyint unsigned` | No | `—` |
| [`ltOperandType2`](#ltoperandtype1-5) | `tinyint unsigned` | No | `—` |
| [`ltOperandType3`](#ltoperandtype1-5) | `tinyint unsigned` | No | `—` |
| [`ltOperandType4`](#ltoperandtype1-5) | `tinyint unsigned` | No | `—` |
| [`ltOperandType5`](#ltoperandtype1-5) | `tinyint unsigned` | No | `—` |
| [`ltOperand1`](#ltoperand1-5) | `int signed` | No | `—` |
| [`ltOperand2`](#ltoperand1-5) | `int signed` | No | `—` |
| [`ltOperand3`](#ltoperand1-5) | `int signed` | No | `—` |
| [`ltOperand4`](#ltoperand1-5) | `int signed` | No | `—` |
| [`ltOperand5`](#ltoperand1-5) | `int signed` | No | `—` |
| [`operator1`](#operator1-5) | `tinyint unsigned` | No | `—` |
| [`operator2`](#operator1-5) | `tinyint unsigned` | No | `—` |
| [`operator3`](#operator1-5) | `tinyint unsigned` | No | `—` |
| [`operator4`](#operator1-5) | `tinyint unsigned` | No | `—` |
| [`operator5`](#operator1-5) | `tinyint unsigned` | No | `—` |
| [`rtOperandType1`](#rtoperandtype1-5) | `tinyint unsigned` | No | `—` |
| [`rtOperandType2`](#rtoperandtype1-5) | `tinyint unsigned` | No | `—` |
| [`rtOperandType3`](#rtoperandtype1-5) | `tinyint unsigned` | No | `—` |
| [`rtOperandType4`](#rtoperandtype1-5) | `tinyint unsigned` | No | `—` |
| [`rtOperandType5`](#rtoperandtype1-5) | `tinyint unsigned` | No | `—` |
| [`rtOperand1`](#rtoperand1-5) | `int signed` | No | `—` |
| [`rtOperand2`](#rtoperand1-5) | `int signed` | No | `—` |
| [`rtOperand3`](#rtoperand1-5) | `int signed` | No | `—` |
| [`rtOperand4`](#rtoperand1-5) | `int signed` | No | `—` |
| [`rtOperand5`](#rtoperand1-5) | `int signed` | No | `—` |

## Description

### id

The record identifier for this itemenchantmentcondition record.

<br>

### ltOperandType[1-5]

These fields store the indexed lt operand type values for indices 1 through 5.

<br>

### ltOperand[1-5]

These fields store the indexed lt operand values for indices 1 through 5.

<br>

### operator[1-5]

These fields store the indexed operator values for indices 1 through 5.

<br>

### rtOperandType[1-5]

These fields store the indexed rt operand type values for indices 1 through 5.

<br>

### rtOperand[1-5]

These fields store the indexed rt operand values for indices 1 through 5.

## Indexes

- **PRIMARY KEY:** `id`

---

[Database table index](database)

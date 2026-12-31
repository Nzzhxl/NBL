# NBL
NBL (Nzzhxl Binary Language), is a custom made programming language written in Python.
It Uses Binary Instead of Conventional Text-Based Syntax.

## How to Use Interpreter:
**Command Order:** `Function | Arguments`
- Binary-Based Syntax.
- Blocks Consist of 3–8 Bits, Separated by Spaces.
- Each Line Represents a Statement.
- Supports Custom Category & Function Configurations.
- Supports Arithmetic Expressions, Comparison Operators, Variables & Strings.

### Commands:
- `-nbl` - Run a .nbl File.
- `-create` - Create a .nbl File.
- `-block` - Display the Meaning of a Binary Block.
- `--about` - Information About NBL.
- `--debug` - Display Debug Information.
- `--no-template` - Create an Empty .nbl File.
- `--alt-template` - Create a .nbl File With a Smaller Template.
- `--overwrite` - Overwrite an Existing .nbl File.

### Functions (Simplified):
- VARIABLE_DECLARE - Create a Variable.
- VARIABLE_ASSIGN - Assign a Value to an Existing Variable.
- PRINT - Print Values or Evaluate & Print Expressions.

### Functions (Extended):
- VARIABLE_DECLARE - Create a Variable With or Without an Initial Value.
**Example:** `110 101 010 00101`

- VARIABLE_ASSIGN - Assign a New Value to an Existing Variable.
**Example:** `111 101 010 0011`

- PRINT - Print Strings, Variables, Arithmetic Expressions or Comparisons.
**Example:** `1110 00101 011 0011`

### Block Categories:
- `00` - Number.
- `01` - Symbol.
- `10` - Character.
- `11` - Function.

### Example Program:
```plaintext
110 101 010 00101
1110 101
111 101 010 0011
1110 101
```

**Output:**
```plaintext
5
3
```

### Block Inspection:
Use `-block` to Display the Meaning of a 3–8 Bit Binary Block.

**Example:** `nbl -block 1110`

**Output:** `PRINT`

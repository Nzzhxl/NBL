# NBL
NBL (Nzzhxl Binary Language), is a custom made programming language that uses binary-based syntax.
NBL & NCL (Nzzhxl Coding Language) Are Two Syntactic Forms of the Same Programming Language.

## Language Syntax:
- Binary-Based Syntax.
- Blocks Consist of 3–8 Bits, Separated by Spaces.
- Statements Can Be Separated by Lines or Semicolons.
- Supports Custom Category & Function Configurations.
- Supports Arithmetic Expressions, Comparison & Logical Operators, Variables & Strings.
- Supports Conditional Statements, Loops & User-Defined Functions.
- Supports Single-Line & Multi-Line Comments.

### CLI Commands:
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
- FUNCTION_CALL - Call a Function.
- CONDITIONAL - Execute Statements Based on a Condition.
- LOOP - Repeatedly Execute Statements.
- FUNCTION_DECLARE - Create a Function.
- FUNCTION_RETURN - Return a Value From a Function.
- INPUT - Receive User Input.
- BREAK - Exit a Loop.
- CONTINUE - Skip to the Next Iteration of a Loop.

### Functions (Extended):
- VARIABLE_DECLARE - Create a Variable With or Without an Initial Value.
**Example:** `110 101 010 00101`
- VARIABLE_ASSIGN - Assign a New Value to an Existing Variable.
**Example:** `111 101 010 0011`
- PRINT - Print Strings, Variables or Expressions.
**Example:** `1110 00101 011 0011`
- FUNCTION_CALL - Call a User-Defined Function With or Without Arguments.
**Example:** `1111 10110 01101 01110`
- CONDITIONAL - Execute Statements Using If, Else If & Else.
**Example:** `11100 000 001 0110000 1110 00101 0110001`
- LOOP - Execute Statements Using While, For, Do-While & C-Style For Loops.
**Example:** `11101 000 000 0110000 1110 00101 0110001`
- FUNCTION_DECLARE - Create a Function With or Without Parameters.
**Example:** `11110 10110 01101 01110 0110000 1110 00101 0110001`
- FUNCTION_RETURN - Exit a Function With or Without a Return Value.
**Example:** `11111 00101`
- INPUT - Receive User Input With or Without a Prompt.
**Example:** `111000 01101 01110`
- BREAK - Exit the Current Loop.
**Example:** `1110100`
- CONTINUE - Skip to the Next Iteration of the Current Loop.
**Example:** `1110101`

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

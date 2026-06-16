# Function definitions

**ToC:**
- [Purpose](#purpose)
- [Syntax](#syntax)
- [Grammar](#grammar)
- [Rules](#rules)
- [Function identifiers](#function-identifiers)
- [Function blocks](#function-blocks)
- [Parameters](#parameters)
  - [Required parameters](#required-parameters)
  - [Optional parameters](#optional-parameters)
- [Void functions](#void-functions)
- [Return behavior](#return-behavior)
- [Function calls](#function-calls)
- [Valid examples](#valid-examples)
- [Invalid examples](#invalid-examples)

function call: parameter muss nicht geschrieben/genannt werden. Wenn er nicht genannt wird, dann ist reihenfolge nicht egal, wenn er gennant wird ist dir Reihenfolge egal. wenn ein parameter benannt wird, müssen die anderen auch benannt werden.

---

## Purpose

A function definition creates a reusable block of code that can be called by its function name. Functions can optionally define parameters and can optionally return a value.

**Example syntax:**
```dnj
function $greet:
	args:
		[string]!name

	# function body
```

> This creates a function named `$greet`. The `$` symbol is part of the function name and must also be used when the function is called later.

---

## Syntax

**Function with return value:**
```dnj
function $FunctionName:
	args:
		[type]!parameter

	# function body
	return value
```

**Void function:**
```dnj
function [void]$FunctionName:
	args:
		[type]!parameter

	# function body
```

**Function call:**
```dnj
$FunctionName(parameter = value)
```

**A function definition consists of:**
1. The keyword `function`.
2. An optional return type declaration `[void]`.
3. A function identifier beginning with `$`.
4. A colon `:`.
5. An indented function body. 
6. An optional `args:` block for parameters.

---

## Grammar

```text
function_definition:
	"function" return_type? function_identifier ":" indented_function_body

return_type:
	"[void]"

function_identifier:
	"$" identifier
```

```text
identifier:
	letter (letter | digit | "_" | "-")*
```

```text
indented_function_body:
	indented_statement*
```

```text
args_block:
	"args" ":" indented_parameter_list

parameter:
	typed_parameter
	| typed_parameter_with_default_value

typed_parameter:
	"[" type_name "]" variable_identifier

typed_parameter_with_default_value:
	"[" type_name "]" variable_identifier "=" expression
```

```text
function_call:
	function_identifier "(" argument_list? ")"

argument_list:
	argument ("," argument)*

argument:
	argument_name "=" expression

argument_name:
	identifier
```

---

## Rules

- Function definitions start with the keyword `function`.
- Function identifiers must begin with `$`.
- The `$` symbol is part of the internal function name.
- Function identifiers are case-sensitive.
- Uppercase and lowercase letters are treated as different characters.
    - `$greet` and `$Greet` are two different functions.
- The function block starts after `:`.
- The function body must be indented.
- Function parameters can be defined inside an optional `args:` block.
- The `args:` block must be indented one level below the function definition.
- Function body statements must be indented at the same level as `args:`.
- Parameters inside the `args:` block must be indented.
- Each parameter is written on its own line.
- Parameters inside the `args:` block are not separated by commas.
- Functions are always called with parentheses, even if they do not receive arguments.
- Function call arguments are separated by commas.
- Function calls use named arguments.
- In a function call, the left side of `=` is the parameter name.
- In a function call, the right side of `=` is the value expression.
- Function identifiers follow the same naming character rules as variable identifiers, except that they begin with `$` instead of `!`.
- Function identifiers may contain:
    - letters
    - numbers
    - underscores `_`
    - hyphens `-`
- No other special characters are allowed in function identifiers.
- A hyphen is part of the function identifier only when there are no spaces around it.
- If spaces surround `-`, it is treated as an operator.
- `[void]` is not part of the function name.
- `[void]` means the function does not return a value.
- Required parameters must be defined before optional parameters.
- Optional parameters cannot appear before required parameters.

---

## Function identifiers

A function identifier begins with `$` and is case-sensitive.

**Example syntax:**
```dnj
$calculate-age
$print_user

$greet
$Greet
```

> The `$` symbol is part of the internal function name. `$greet` and `$Greet` are two different function identifiers.

---

## Function blocks

A function block starts after `:` and must be indented. The function block ends when the indentation returns to the previous indentation level.

**Example syntax:**
```dnj
function $example:
	!name = "Name"
	return !name

!outside = "This is outside the function"
```

> All statements that belong to the function must be indented under the function definition. `!name = "Name"` and `return !name` belong to the function. `!outside = "This is outside the function"` does not belong to the function.

---

## Parameters

Parameters are optional. If a function uses parameters, they are defined inside an `args:` block.

**Example syntax:**
```dnj
function $greet:
	args:
		[string]!name
		[int]!age = 0

	# function body
```

> The `args:` block defines which values can be passed into the function.

### Required parameters

A required parameter is a parameter without a default value.

**Syntax:**
```dnj
[type]!parameter
```

**Example syntax:**
```dnj
[string]!name
```

> The parameter `!name` is required because it has no default value. If a required parameter is missing when the function is called, the compiler/interpreter throws an error.

### Optional parameters

An optional parameter is a parameter with a default value.

**Syntax:**
```dnj
[type]!parameter = default_value
```

**Example syntax:**
```dnj
[int]!age = 0
```

> The parameter `!age` is optional because it has the default value `0`. If an optional parameter is not provided when the function is called, the default value is used.

---

## Void functions

A void function does not return a value.

**Syntax:**
```dnj
function [void]$FunctionName:
	# function body
```

**Example syntax:**
```dnj
function [void]$greet:
	args:
		[string]!name

	# no return value
```

> `[void]` means that the function does not return a value. `[void]` is not part of the function name.

A void function must not return a value.

```dnj
function [void]$greet:
	args:
		[string]!name

	return "Hello"
```

> Invalid because a void function cannot return a value.

A void function may use `return` without a value to exit the function early.

```dnj
function [void]$stop:
	return
```

> This exits the function without returning a value.

---

## Return behavior

A function without `[void]` must end with a `return` statement. The `return` statement can return a value or return `NULL` when no value is provided.

**Example syntax:**
```dnj
function $getNumber:
	!returnvalue = 3
	return !returnvalue
```

> The function returns the value stored in `!returnvalue`.

The return statement can return a value but can also be used without a value.

```dnj
return
```

> If `return` is used without a value, the returned value is `NULL`.

---

## Function calls

A function call executes a function.

**Syntax:**
```dnj
$FunctionName(parameter = value)
```

**Example syntax:**
```dnj
$greet(name = "Name", age = 21)
```

> This calls the function `$greet` and passes the values `"Name"` and `21`.

Function calls use named arguments. Named arguments can be passed in any order.

In a function call, the left side is the parameter name without `!` and the right side is the value expression. The arguments are separated by commas.

**Example:**
```dnj
!name = "Name"
!age = 21

$greet(name = !name, age = !age)
```

> The parameter `name` gets the value of the variable `!name`. The parameter `age` gets the value of the variable `!age`.

If the same argument name is provided more than once, the compiler/interpreter throws a runtime error. If a required argument is missing, the compiler/interpreter throws a runtime error. If an unknown argument is provided, the compiler/interpreter throws a runtime error.

A function without arguments is called with empty parentheses.

**Example syntax:**
```dnj
$functionname()
```

**Example:**
```dnj
function $getNumber:
	return 5

!result = $getNumber()
```

> The function `$getNumber` has no parameters, so it is called with empty parentheses.

---

## Valid examples

**Function without parameters:**
```dnj
function $getNumber:
	!returnvalue = 3
	return !returnvalue
```

**Function with required and optional parameters:**
```dnj
function $greet:
	args:
		[string]!name
		[int]!age = 0

	return !name
```

**Function where the returned value is `NULL`:**
```dnj
function $getName:
	!name = "Name"
	return
```

**Void function:**
```dnj
function [void]$printName:
	args:
		[string]!name

	# function body
```

**Void function with early return:**
```dnj
function [void]$stop:
	return
```

**Function call with literal values:**
```dnj
$greet(name = "Name", age = 29)

$greet(age = 29, name = "Name")
```

**Function call with variable values:**
```dnj
!name = "Name"
!age = 29

$greet(name = !name, age = !age)
```

**Function identifier with hyphen:**
```dnj
function $calculate-age:
	args:
		[int]!birth-year

	return !birth-year
```

---

## Invalid examples

**Example 1:**
```dnj
function greet:
	return
```

> Invalid because function identifiers must begin with `$`.

**Example 2:**
```dnj
function $ greet:
	return
```

> Invalid because spaces are not allowed between `$` and the identifier name.

**Example 3:**
```dnj
function $greet
	return
```

> Invalid because the function definition is missing `:`.

**Example 4:**
```dnj
function $greet:
args:
	[string]!name

return !name
```

> Invalid because the function body and `args:` block are not indented.

**Example 5:**
```dnj
function $greet:
	args:
		[string]!name,
		[int]!age = 0

	return !name
```

> Invalid because parameters inside the `args:` block are not separated by commas.

**Example 6:**
```dnj
function $greet:
	args:
		[string]!name

	return !name

$greet(!name = "Name")
```

> Invalid because function call argument names are written without `!`.

**Example 7:**
```dnj
function [void]$greet:
	return "Hello"
```

> Invalid because a void function cannot return a value.

**Example 8:**
```dnj
function $getName:
	!name = "Name"
```

> Invalid because a non-void function must have a `return` statement at the end.

**Example 9:**
```dnj
function $user$name:
	return
```

> Invalid because `$` is not allowed inside the function identifier after the first character.

**Example 10:**
```dnj
function $greet:
	args:
		[int]!age = 0
		[string]!name

	return !name
```

> Invalid because required parameters must be defined before optional parameters.

**Example 11:**
```dnj
$greet(name = "Name", name = "Other Name")
```

> Invalid because the same argument name cannot be provided more than once.

**Example 12:**
```dnj
$greet()
```

> Invalid if `$greet` has required parameters.

**Example 13:**
```dnj
$greet(firstname = "Name")
```

> Invalid if `$greet` has no parameter named `firstname`.

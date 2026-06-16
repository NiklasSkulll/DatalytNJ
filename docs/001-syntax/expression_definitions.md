# Expression definitions

**ToC:**
- [Purpose](#purpose)
- [Syntax](#syntax)
- [Grammar](#grammar)
- [Rules](#rules)
- [Literal expressions](#literal-expressions)
- [Variable and constant expressions](#variable-and-constant-expressions)
- [Arithmetic expressions](#arithmetic-expressions)
  - [Numeric type mixing](#numeric-type-mixing)
- [String expressions](#string-expressions)
- [Boolean expressions](#boolean-expressions)
- [Comparison expressions](#comparison-expressions)
  - [String comparison](#string-comparison)
  - [Boolean comparison](#boolean-comparison)
  - [NULL comparison](#null-comparison)
  - [Type behavior](#type-behavior)
- [Logical expressions](#logical-expressions)
- [Function call expressions](#function-call-expressions)
  - [Function call arguments](#function-call-arguments)
- [Parenthesized expressions](#parenthesized-expressions)
- [Null expressions](#null-expressions)
- [Operator precedence](#operator-precedence)
- [Runtime errors](#runtime-errors)
- [Valid examples](#valid-examples)
- [Invalid examples](#invalid-examples)

---

## Purpose

An expression is a piece of code that produces a value. Expressions can be used as values in variable assignments, function arguments, return statements, calculations, comparisons and logical operations.

**Example syntax:**
```dnj
!result = 5 + 3
```

> The expression `5 + 3` produces the value `8`, which is assigned to `!result`.

---

## Syntax

Expressions can be simple values or combined values.

**Examples:**
```dnj
"Hello"
23
3.14
TRUE
FALSE
NULL
!name
!APP_NAME!
5 + 3
"Hello " + !name
!age > 18
!active AND !verified
$add(a = 5, b = 10)
(5 + 3) * 2
```

---

## Grammar

```text
expression:
	literal_expression
	| variable_expression
	| constant_expression
	| arithmetic_expression
	| string_expression
	| boolean_expression
	| comparison_expression
	| logical_expression
	| function_call_expression
	| parenthesized_expression
	| null_expression
```

```text
literal_expression:
	string_literal
	| numeric_literal
	| boolean_literal
	| null_literal

variable_expression:
	variable_identifier

constant_expression:
	constant_identifier

function_call_expression:
	function_identifier "(" argument_list? ")"

parenthesized_expression:
	"(" expression ")"
```

```text
assignment_statement:
	variable_identifier "=" expression
```

> Assignment is a statement, not an expression. The right side of an assignment is an expression.

---

## Rules

- An expression produces a value.
- Assignment is not an expression.
- Assignment uses an expression on the right side of `=`.
- Literal values can be used directly as expressions.
- Variables can be used as expressions.
- Constants can be used as expressions.
- Function calls can be used as expressions only if the function returns a value.
- Void functions cannot be used as value expressions.
- Parentheses can be used to group expressions.
- `TRUE`, `FALSE` and `NULL` must be written uppercase.
- Arithmetic operators work with numeric values.
- String concatenation with `+` requires both sides to be strings.
- Logical operators `AND`, `OR` and `NOT` only work with boolean values.
- Comparison expressions produce boolean values.
- Division by zero causes a runtime error.

---

## Literal expressions

Literal expressions are direct values written in the source code.

**String literal:**
```dnj
"Hello"
```

**Integer literal:**
```dnj
23
```

**Double literal:**
```dnj
3.14
```

**Boolean literals:**
```dnj
TRUE
FALSE
```

**Null literal:**
```dnj
NULL
```

---

## Variable and constant expressions

A variable expression produces the value stored inside a variable.

**Variable expression:**
```dnj
!name
```

A constant expression produces the value stored inside a constant.

**Constant expression:**
```dnj
!APP_NAME!
```

**Example syntax:**
```dnj
!name = "Name"
!copy = !name
```

> The expression `!name` produces the value stored inside the variable `!name`.

---

## Arithmetic expressions

Arithmetic expressions are used for numeric calculations.

**Operators:**
```dnj
+  # addition
-  # subtraction
*  # multiplication
/  # division
```

**Example syntax:**
```dnj
!result = 5 + 3
!result = 10 - 2
!result = 4 * 2
!result = 5 / 2
```

> The `/` operator returns a decimal number if needed.

**Unary minus:**
```dnj
!temperature = -5
!result = -!age
```

> Unary minus is allowed for numeric values.

### Numeric type mixing

If `int` and `double` are mixed, the result is `double`.

**Example syntax:**
```dnj
!result = 5 + 3.14
```

> The result is a `double`.

If `decimal` is used, the other numeric value must also be `decimal` or must be explicitly converted.

Explicit conversion syntax is not defined yet and will be documented separately.

---

## String expressions

String expressions produce string values.

**Example syntax:**
```dnj
"Hello"
"Hello " + !name
```

The `+` operator can be used to combine strings. Both sides of a string concatenation must be strings.

**Example syntax:**
```dnj
!name = "Name"
!message = "Hello " + !name
```

> This creates the string `"Hello Name"`.

---

## Boolean expressions

Boolean expressions produce either `TRUE` or `FALSE`.

Boolean expressions can be direct boolean values or other expressions that produce `TRUE` or `FALSE`.

**Example syntax:**
```dnj
TRUE
FALSE
!active
!age > 18
```

`TRUE` and `FALSE` must be written uppercase.

These are invalid:
```dnj
true
false
True
False
```

---

## Comparison expressions

Comparison expressions compare two values and produce a boolean value.

**Operators:**
```dnj
==   # is equal
!=   # is not equal
>    # is greater than
>=   # is greater than or equal
<    # is less than
<=   # is less than or equal
```

**Example syntax:**
```dnj
!age == 18
!age != 18
!age > 18
!age >= 18
!age < 18
!age <= 18
```

### String comparison

String equality comparison is allowed.

**Example syntax:**
```dnj
"name" == "name"
"name" != "Name"
```

> String comparison is case-sensitive.

The operators `>`, `>=`, `<` and `<=` are only allowed for numeric values in version 1.

### Boolean comparison

Boolean values can be compared with `==` and `!=`.

**Example syntax:**
```dnj
TRUE == FALSE
TRUE != FALSE
```

Boolean values cannot be compared with `>`, `>=`, `<`, or `<=`.

### NULL comparison

`NULL` can be compared with `==` and `!=`.

**Example syntax:**
```dnj
!value == NULL
!value != NULL
```

`NULL` cannot be used in arithmetic expressions or numeric comparisons.

### Type behavior

If two compared values have different types, they are not equal.

**Example syntax:**
```dnj
5 == "5"
```

> This returns `FALSE` because `5` is an integer and `"5"` is a string.

---

## Logical expressions

Logical expressions combine boolean expressions. `AND`, `OR` and `NOT` only work with boolean values.

**Operators:**
```dnj
NOT   # negation
AND   # logical AND
OR    # logical OR
```

**Example syntax:**
```dnj
NOT !active
!active AND !verified
!active OR !admin
```

**This is valid:**
```dnj
!value == 1 AND !value2 == 3
```

> Both sides are comparison expressions and comparison expressions produce boolean values.

**This is invalid:**
```dnj
5 AND TRUE
"hello" OR FALSE
```

> Invalid because `5` and `"hello"` are not boolean expressions.

---

## Function call expressions

A function call expression calls a function and produces its return value. A function call can be assigned to a variable if the function returns a value.

**Example syntax:**
```dnj
$add(a = 5, b = 10)

!result = $add(a = 5, b = 10)
```

Void functions cannot be used as value expressions.

**If `$printName` is a void function:**
```dnj
!result = $printName(name = "Name")   # This is invalid

$printName(name = "Name")   # This is valid
```

### Function call arguments

Function calls use named arguments.

**Example syntax:**
```dnj
$greet(name = "Name", age = 25)
```

Named arguments can be passed in any order.

**Example syntax:**
```dnj
$greet(age = 25, name = "Name")
```

The same argument name cannot be provided more than once. If a required argument is missing, the compiler/interpreter throws a runtime error. If an unknown argument is provided, the compiler/interpreter throws a runtime error.

Function call argument validation is defined in more detail in `function_definitions.md`.

---

## Parenthesized expressions

Parenthesized expressions are used to group expressions and control evaluation order.

**Example syntax:**
```dnj
(5 + 3) * 2
(!age + 1) > 18
```

> Expressions inside parentheses are evaluated first.

---

## Null expressions

`NULL` represents an empty or missing value.

**Example syntax:**
```dnj
!value = NULL
```

`NULL` must be written uppercase.

**These are invalid:**
```dnj
null
Null
```

`NULL` can be compared with `==` and `!=`. `NULL` cannot be used in arithmetic expressions.

```dnj
!value == NULL
!value != NULL
```

---

## Operator precedence

**Operators are evaluated in this order:**
1. Parentheses
2. `NOT`
3. `*` and `/`
4. `+` and `-`
5. Comparison operators
6. `AND`
7. `OR`

Assignment is not part of expression precedence because assignment is a statement, not an expression.

**Example syntax:**
```dnj
!result = 5 + 3 * 2
```

> This is evaluated as `5 + (3 * 2)`.

**Example syntax:**
```dnj
!result = (5 + 3) * 2
```

> Parentheses change the evaluation order.

---

## Runtime errors

**The compiler/interpreter throws a runtime error in these cases:**
- Division by zero.
- Missing required function argument.
- Unknown function argument.
- Duplicate function argument.
- Using a void function as a value expression.
- Using `AND`, `OR`, or `NOT` with non-boolean values.
- Using arithmetic operators with invalid types.
- Using `NULL` in arithmetic expressions.
- Using `>`, `>=`, `<`, or `<=` with non-numeric values.

---

## Valid examples

**Literal expressions:**
```dnj
"Hello"
23
3.14
TRUE
FALSE
NULL
```

**Variable and constant expressions:**
```dnj
!name
!APP_NAME!
```

**Arithmetic expressions:**
```dnj
!result = 5 + 3
!result = 5 / 2
!temperature = -5
```

**String expressions:**
```dnj
!name = "Name"
!message = "Hello " + !name
```

**Boolean and comparison expressions:**
```dnj
!active = TRUE
!is-adult = !age >= 18
!same-name = "Name" == "Name"
!not-same-name = "Name" != "name"
```

**Logical expressions:**
```dnj
!allowed = !active AND !verified
!valid = !value == 1 AND !value2 == 3
```

**Function call expressions:**
```dnj
!result = $add(a = 5, b = 10)
$greet(age = 29, name = "Name")
```

**Parenthesized expressions:**
```dnj
!result = (5 + 3) * 2
!allowed = (!age + 1) > 18
```

**NULL comparison:**
```dnj
!value = NULL
!is-empty = !value == NULL
```

---

## Invalid examples

**Example 1:**
```dnj
"Age: " + 29
```

> Invalid because both sides of string concatenation must be strings.

**Example 2:**
```dnj
true
false
null
True
False
Null
```

> Invalid because `TRUE`, `FALSE` and `NULL` must be written uppercase.

**Example 3:**
```dnj
TRUE > FALSE
```

> Invalid because `>`, `>=`, `<` and `<=` are only allowed for numeric values.

**Example 4:**
```dnj
NULL > 5
NULL + 1
```

> Invalid because `NULL` cannot be used in numeric comparisons or arithmetic expressions.

**Example 5:**
```dnj
5 AND TRUE
"hello" OR FALSE
```

> Invalid because logical operators only work with boolean values.

**Example 6:**
```dnj
!result = 5 / 0
```

> Invalid because division by zero causes a runtime error.

**Example 7:**
```dnj
!result = $printName(name = "Name")
```

> Invalid if `$printName` is a void function.

**Example 8:**
```dnj
$greet(name = "Niklas", name = "Jonas")
```

> Invalid because the same argument name cannot be provided more than once.

**Example 9:**
```dnj
$greet()
```

> Invalid if `$greet` has required parameters.

**Example 10:**
```dnj
$greet(firstname = "Name")
```

> Invalid if `$greet` has no parameter named `firstname`.

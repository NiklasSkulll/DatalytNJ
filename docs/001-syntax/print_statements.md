# Print statements

**ToC:**
- [Purpose](#purpose)
- [Syntax](#syntax)
- [Grammar](#grammar)
- [Rules](#rules)
- [Print statement](#print-statement)
- [Write statement](#write-statement)
- [Printable values](#printable-values)
	- [Strings](#strings)
	- [Numbers](#numbers)
	- [Boolean values](#boolean-values)
	- [NULL](#null)
	- [Variables](#variables)
	- [Constants](#constants)
	- [Function call expressions](#function-call-expressions)
- [Expression behavior](#expression-behavior)
- [Escape sequences](#escape-sequences)
- [Standard output](#standard-output)
- [Valid examples](#valid-examples)
- [Invalid examples](#invalid-examples)

---

## Purpose

Print statements are used to write values to the standard output.

**DatalytNJ supports two output statements:**
- `print` writes a value followed by a newline.
- `write` writes a value without adding a newline.

Print and write statements can be used to display text, numbers, boolean values, `NULL`, variables, constants and expressions.

**Example syntax:**
```dnj
print "Hello"
write "Hello"
```

> `print` adds a newline after the output. `write` does not add a newline after the output.

---

## Syntax

**Print statement:**
```dnj
print expression
```

**Write statement:**
```dnj
write expression
```

**Examples:**
```dnj
print "Hello"
print !name
print 25
print TRUE
print NULL

write "Hello"
write !name
```

**A print or write statement consists of:**
1. The keyword `print` or `write`.
2. A value expression.

---

## Grammar

```text
print_statement:
	"print" expression

write_statement:
	"write" expression
```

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

> `print` and `write` are statements, not expressions.

---

## Rules

- `print` is a keyword.
- `write` is a keyword.
- `print` and `write` are statements.
- `print` and `write` are not functions.
- `print` and `write` do not require parentheses.
- `print` writes a value followed by a newline.
- `write` writes a value without adding a newline.
- `print` and `write` accept one expression.
- `print` and `write` follow normal expression rules.
- `print` and `write` cannot be used as value expressions.
- `print` and `write` can be used wherever statements are allowed.
- `print` and `write` can be used inside functions.
- Multiple values are not supported in one `print` or `write` statement in version 1.
- Void functions cannot be printed or written because void functions do not produce values.
- Print and write statements follow the normal string literal rules. Single-quoted strings are literal strings. Double-quoted strings are expandable strings.
- `print` and `write` write to standard output.
- Language keywords are lowercase.
- `print` and `write` must be written lowercase.
- `Print`, `PRINT`, `Write` and `WRITE` are invalid.

---

## Print statement

The `print` statement writes a value to standard output and adds a newline after the value.

**Example syntax:**
```dnj
print "Hello"
print "World"
```

**Output:**
```text
Hello
World
```

> Each `print` statement writes its value on a new line.

The `print` statement accepts any expression that produces a printable value.

**Example syntax:**
```dnj
print "Hello"
print 25
print 3.14
print TRUE
print FALSE
print NULL
print !name
print !age + 1
```

---

## Write statement

The `write` statement writes a value to standard output without adding a newline after the value.

**Example syntax:**
```dnj
write "Hello"
write "World"
```

**Output:**
```text
HelloWorld
```

> `write` does not automatically add a newline.

The `write` statement can be used when multiple values should be written on the same output line.

**Example syntax:**
```dnj
write "Hello "
write "World"
print "!"
```

**Output:**
```text
Hello World!
```

---

## Printable values

Print and write statements accept values produced by expressions.

### Strings

```dnj
print "Hello"
write "Hello"
```

### Numbers

```dnj
print 25
print 3.14
write 100
```

> Numbers are printed using their normal text representation.

### Boolean values

```dnj
print TRUE
print FALSE
```

**Output:**
```text
TRUE
FALSE
```

> Boolean values are printed as `TRUE` and `FALSE`.

### NULL

```dnj
print NULL
```

**Output:**
```text
NULL
```

> `NULL` is printed as the text `NULL`.

### Variables

```dnj
!name = "Name"
print !name
```

**Output:**
```text
Name
```

### Constants

```dnj
!APP_NAME! = "DatalytNJ"
print !APP_NAME!
```

**Output:**
```text
DatalytNJ
```

### Function call expressions

A function call can be printed if the function returns a value.

```dnj
function $getName:
	return "Name"

print $getName()
```

**Output:**
```text
Name
```

Void functions cannot be printed because they do not produce a value.

---

## Expression behavior

Print and write statements follow normal expression rules.

**Example syntax:**
```dnj
!name = "Name"
print "Hello " + !name
```

**Output:**
```text
Hello Name
```

String concatenation requires both sides to be strings.

**This is invalid:**
```dnj
print "Age: " + 25
```

> Invalid because both sides of string concatenation must be strings.

Multiple values are not supported in one print statement in version 1.

**This is invalid:**
```dnj
print "Name:", !name
```

> Invalid because `print` accepts one expression only.

**Use explicit concatenation instead:**
```dnj
print "Name: " + !name
```

> This prints `Name: ` and the string value of the variable `!name`.

Print and write statements follow the normal string literal rules. Single-quoted strings are literal strings. Double-quoted strings are expandable strings.

```dnj
print "Name: !name" # prints the text `Hello !name`
print 'Hello !name' # prints `Name: ` and the string value of the variable `!name`
```

---

## Escape sequences

String literals can contain supported escape sequences.

**Supported escape sequences:**
```text
\n   newline
\t   tab
\"   double quote
\\   backslash
```

Escape sequences are interpreted inside string literals.

**Newline example:**
```dnj
print "Hello\nWorld"
```

**Output:**
```text
Hello
World
```

**Tab example:**
```dnj
print "Name:\tName"
```

**Output:**
```text
Name:	Name
```

**Double quote example:**
```dnj
print "He said \"Hello\""
```

**Output:**
```text
He said "Hello"
```

**Backslash example:**
```dnj
print "C:\\Users\\Name"
```

**Output:**
```text
C:\Users\Name
```

Unknown escape sequences are invalid.

```dnj
print "Hello\q"
```

> Invalid because `\q` is not a supported escape sequence.

---

## Standard output

`print` and `write` write to standard output.

Standard output is the normal output stream of a program. In a terminal, this usually means that the text appears in the terminal window.

**Example syntax:**
```dnj
print "Program started"
```

**Output:**
```text
Program started
```

Error output is not handled by `print` or `write` in version 1.

---

## Valid examples

**Print string:**
```dnj
print "Hello"
```

**Print number:**
```dnj
print 25
print 3.14
```

**Print boolean values:**
```dnj
print TRUE
print FALSE
```

**Print NULL:**
```dnj
print NULL
```

**Print variable:**
```dnj
!name = "Name"
print !name
```

**Print constant:**
```dnj
!APP_NAME! = "DatalytNJ"
print !APP_NAME!
```

**Print string concatenation:**
```dnj
!name = "Name"
print "Hello " + !name
```

**Write without newline:**
```dnj
write "Hello "
write "World"
```

**Print inside a function:**
```dnj
function [void]$greet:
	args:
		[string]!name

	print "Hello " + !name
```

**Print returned function value:**
```dnj
function $getNumber:
	return 5

print $getNumber()
```

**Print with escape sequences:**
```dnj
print "Hello\nWorld"
print "Name:\tNiklas"
print "He said \"Hello\""
print "C:\\Users\\Name"
```

---

## Invalid examples

**Example 1:**
```dnj
Print "Hello"
```

> Invalid because the keyword `print` must be written lowercase.

**Example 2:**
```dnj
PRINT "Hello"
```

> Invalid because the keyword `print` must be written lowercase.

**Example 3:**
```dnj
Write "Hello"
```

> Invalid because the keyword `write` must be written lowercase.

**Example 4:**
```dnj
WRITE "Hello"
```

> Invalid because the keyword `write` must be written lowercase.

**Example 5:**
```dnj
print("Hello")
```

> Invalid because `print` is a statement and does not use parentheses.

**Example 6:**
```dnj
write("Hello")
```

> Invalid because `write` is a statement and does not use parentheses.

**Example 7:**
```dnj
!result = print "Hello"
```

> Invalid because `print` is a statement, not an expression.

**Example 8:**
```dnj
!result = write "Hello"
```

> Invalid because `write` is a statement, not an expression.

**Example 9:**
```dnj
print "Age: " + 25
```

> Invalid because string concatenation requires both sides to be strings.

**Example 10:**
```dnj
print "Name:", !name
```

> Invalid because `print` accepts one expression only.

**Example 11:**
```dnj
function [void]$doSomething:
	print "Doing something"

print $doSomething()
```

> Invalid because void functions do not produce values.

**Example 12:**
```dnj
print "Hello\q"
```

> Invalid because `\q` is not a supported escape sequence.

# Variable declarations

**ToC:**
- [Purpose](#purpose)
- [Syntax](#syntax)
- [Grammar](#grammar)
- [Rules](#rules)
- [Type behavior](#type-behavior)
- [Supported types](#supported-types)
- [Optional explicit type declaration](#optional-explicit-type-declaration)
  - [Type declaration: variables](#type-declaration-variables)
  - [Type declaration: constants](#type-declaration-constants)
- [Type checking](#type-checking)
- [Variable reassignment](#variable-reassignment)
- [Constant declarations](#constant-declarations)
- [Valid examples](#valid-examples)
- [Invalid examples](#invalid-examples)

---

## Purpose

A variable declaration creates a new variable and assigns a value to it.

**Example syntax:**
```dnj
!variable = "String"
```

> This creates a variable named `!variable` with the string value `"String"`. The `!` symbol is part of the variable name and must also be used when the variable is accessed later.

---

## Syntax

```dnj
!VariableName = Value
```

**A variable declaration consists of:**
1. A variable identifier beginning with `!`
2. The assignment operator `=`
3. A value expression

---

## Grammar

```text
variable_declaration:
	variable_identifier "=" expression

variable_identifier:
	"!" identifier
```

```text
identifier:
	letter (letter | digit | "_" | "-")*
```

---

## Rules

- Variable identifiers are case-sensitive.
- Variable identifiers must begin with `!`.
- The `!` symbol is part of the internal variable name.
- Uppercase and lowercase letters are treated as different characters.
	- `!name` and `!Name` are two different variables.
- Spaces are allowed before and after `=`.
- Spaces are not required before and after `=`.
- Spaces are not allowed between `!` and the identifier name.
- Spaces are not allowed inside variable identifiers.
- Spaces are not allowed between an explicit type declaration and the variable or constant identifier.
- The identifier name after `!` must start with a letter.
- The identifier name after `!` may contain:
	- letters
	- numbers
	- underscores `_`
	- hyphens `-`
- A hyphen is part of the variable identifier only when there are no spaces around it.
- If spaces surround `-`, it is treated as an operator.
- No other special characters are allowed in variable identifiers.
- Variable reassignment uses the same syntax as variable declaration.
- A variable declaration or reassignment is an assignment statement.
- The right side of `=` is an expression.

---

## Type behavior

Variables do not require explicit type declarations.

**Example syntax:**
```dnj
!name = "string"
!age = 29
!active = TRUE
```

> If no explicit type is declared, the type is inferred from the assigned value.

---

## Supported types

**The first version supports these built-in types:**
- `bool`
- `string`
- `int32`
- `int` as an alias for `int32`
- `int64`
- `double`
- `decimal`

**Planned future built-in types:**
- `array`
- `vector`
- `object`

---

## Optional explicit type declaration

### Type declaration: variables

A type can optionally be written before the variable.

**Syntax:**
```dnj
[type]!variable = value
```

**Example syntax:**
```dnj
[string]!name = "string"
[int]!age = 29
[bool]!active = TRUE
```

**Grammar:**
```text
typed_variable_declaration:
	"[" type_name "]" "!" identifier "=" expression
```

The explicit type declaration is not part of the variable name.

### Type declaration: constants

Constants can also use explicit type declarations. The explicit type declaration is not part of the constant name.

**Syntax:**
```dnj
[type]!ConstantName! = value
```

**Example syntax:**
```dnj
[double]!PI! = 3.14159
[string]!APP_NAME! = "MyLanguage"
```

**Grammar:**
```text
typed_constant_declaration:
	"[" type_name "]" constant_identifier "=" expression
```

---

## Type checking

Type declarations are checked at runtime.

**Example syntax:**
```dnj
[int]!age = 29
```

> This is valid.

```dnj
[int]!age = "hello"
```

> This causes a runtime error because `!age` was declared as `int`, but the assigned value is a `string`.

---

## Variable reassignment

A variable can be assigned a new value after it has already been created. If the variable does not exist yet, the statement creates a new variable. If the variable already exists, the statement reassigns the existing variable.

**Syntax:**
```dnj
!variable = new_value
```

**Example syntax:**
```dnj
!name = "Niklas"
!name = "Jonas"
```

> This first creates the variable `!name` with the value `"Niklas"` and then changes its value to `"Jonas"`.

---

## Constant declarations

A constant declaration creates a named value that cannot be reassigned after creation.

**Syntax:**
```dnj
!ConstantName! = Value
```

**Example syntax:**
```dnj
!PI! = 3.14159
```

> This creates a constant named `!PI!` with the value `3.14159`. After creation, assigning a new value to `!PI!` is not allowed.

**Rules:**
- Constant identifiers begin with `!` and end with `!`.
- Both `!` symbols are part of the internal constant name.
- Constants are case-sensitive.
- Constants cannot be reassigned after declaration.
- The identifier name between the `!` symbols must follow the same naming rules as variable identifiers.

**Identifier distinction:**
- A variable identifier and a constant identifier are different if their full names are different.

**Example identifier distinction:**
```dnj
!name = "Not Fixed Name"
!name! = "Fixed Name"
```

> `!name` and `!name!` are two different identifiers.

**Grammar:**
```text
constant_declaration:
	constant_identifier "=" expression

constant_identifier:
	"!" identifier "!"
```

---

## Valid examples

```dnj
!name = "string"
!name="string"
!user_name = "string"
!user-name = "string"
!user1 = "string"
[string]!message = "string"

!PI! = 3.14159
[double]!PI! = 3.14159
[string]!APP_NAME! = "MyLanguage"
```

---

## Invalid examples

**Example 1:**
```dnj
! user = "string"
```

> Invalid because spaces are not allowed after `!`.

**Example 2:**
```dnj
!user name = "string"
```

> Invalid because spaces are not allowed inside variable names.

**Example 3:**
```dnj
!1user = "string"
```

> Invalid because variable names must not start with a number.

**Example 4:**
```dnj
!user$name = "string"
!user.name = "string"
!user@name = "string"
```

> Invalid because `$`, `.` and `@` are not allowed.

**Example 5:**
```dnj
[string] !name = "string"
```

> Invalid because spaces are not allowed between the type declaration and the variable identifier.

**Example 6:**
```dnj
!PI! = 3.14159
!PI! = 5
```

> Invalid because constants cannot be reassigned after declaration.

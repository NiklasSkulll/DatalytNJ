# AI-friendly documentation guidelines

**ToC:**
- [Purpose](#purpose)
- [Goal](#goal)
- [Why AI-friendly documentation matters](#why-ai-friendly-documentation-matters)
- [Documentation principles](#documentation-principles)
- [Recommended documentation files](#recommended-documentation-files)
- [Recommended example files](#recommended-example-files)
- [Valid and invalid examples](#valid-and-invalid-examples)
- [Style guide](#style-guide)
- [Error message examples](#error-message-examples)
- [Grammar reference](#grammar-reference)
- [AI prompt guide](#ai-prompt-guide)
- [Long-term documentation goals](#long-term-documentation-goals)

---

## Purpose

This document describes how DatalytNJ documentation should be written and organized so that the language is easier to understand for humans, contributors and AI-based coding tools.

DatalytNJ should provide clear rules, many examples and consistent documentation patterns. This helps developers learn the language and helps AI tools generate more accurate DatalytNJ code.

---

## Goal

The goal is to make DatalytNJ easy to understand, easy to learn and easy to generate correctly.

**Good documentation should make it clear:**
- what syntax is valid
- what syntax is invalid
- how language features behave
- which errors can happen
- how code should be formatted
- how examples should be written
- how AI tools should be prompted when generating DatalytNJ code

---

## Why AI-friendly documentation matters

AI tools learn best from clear and repeated patterns.

If the repository contains consistent documentation and many examples, AI tools can better understand the expected syntax and behavior of DatalytNJ.

**This is especially important because DatalytNJ uses syntax that is different from many existing languages, for example:**
```dnj
!variable = "value"
$functionname()
function $example:
	args:
		[string]!name

	return !name
```

Without clear examples, AI tools may incorrectly assume syntax from other languages. Good documentation reduces this risk.

---

## Documentation principles

**DatalytNJ documentation should follow these principles:**
- Use clear and simple explanations.
- Use consistent terminology across all documents.
- Explain the purpose of each language feature.
- Show the syntax before explaining advanced details.
- Include grammar rules where useful.
- Include valid examples.
- Include invalid examples.
- Explain why invalid examples are invalid.
- Keep examples consistent with the current language rules.
- Avoid undocumented behavior.
- Avoid multiple different ways to describe the same rule.
- Keep syntax examples small and focused.
- Update examples when language rules change.

---

## Recommended documentation files

**Over time, the project should include these documentation files:**
```text
docs/
├── 001-syntax/
│   ├── comments.md
│   ├── expression_definitions.md
│   ├── function_definitions.md
│   ├── variable_declarations.md
│   ├── classes.md
│   ├── print_statements.md
│   └── control-flow.md
│
├── 002-types/
│   ├── type_system.md
│   └── built_in_types.md
│
├── 003-compiler/
│   ├── compiler_pipeline.md
│   ├── lexer.md
│   ├── parser.md
│   ├── ast.md
│   ├── interpreter.md
│   └── code_generation.md
│
└── 004-additional-documentation/
    ├── file_extensions_to_avoid.md
    ├── ai_friendly_documentation_guidelines.md
    ├── style_guide.md
    ├── error_messages.md
    ├── grammar_reference.md
    └── ai_prompt_guide.md
```

---

## Recommended example files

The `examples/` folder should contain small example programs written in DatalytNJ.

**Recommended files:**
```text
examples/
├── hello.dnj
├── variables.dnj
├── constants.dnj
├── comments.dnj
├── expressions.dnj
├── functions.dnj
├── control-flow.dnj
├── classes.dnj
└── full-example.dnj
```

Each example file should focus on one topic.

**For example:**
```text
variables.dnj
```

> should mainly show variable declarations, reassignment and constants.

```text
functions.dnj
```

> should mainly show function definitions, parameters, return behavior and function calls.

```text
full-example.dnj
```

> can combine multiple features in one larger example program.

---

## Valid and invalid examples

Every syntax document should contain both valid and invalid examples. Valid examples show how the language should be written. Invalid examples show what should not be written and why.

**A good invalid example should include:**
1. the invalid code
2. the reason why it is invalid
3. the expected error behavior if useful

**Example:**
```dnj
[string] !name = "Name"
```

> Invalid because spaces are not allowed between the type declaration and the variable identifier.

This helps humans and AI tools learn the exact boundaries of the language.

---

## Style guide

The project should eventually include a dedicated style guide.

**Recommended file:**
```text
docs/004-additional-documentation/style_guide.md
```

**The style guide should define formatting rules such as:**
- indentation style
- whether tabs or spaces are preferred
- naming conventions
- where blank lines should be used
- how comments should be written
- how functions should be structured
- how examples should be formatted

**Example style rules:**
```text
- Use one statement per line.
- Use indentation for blocks.
- Use uppercase `TRUE`, `FALSE` and `NULL`.
- Use one parameter per line inside `args:`.
- Do not separate parameters inside `args:` with commas.
- Use commas only in function calls.
```

A style guide is useful because it makes all documentation and example files look consistent.

---

## Error message examples

The project should eventually include a dedicated error message documentation file.

**Recommended file:**
```text
docs/004-additional-documentation/error_messages.md
```

This file should document common compiler/interpreter errors.

**Example:**
```text
Error[<Errorcode>] Line[<Linenumber>]: Unclosed multi-line comment. Expected closing marker '/#'.
```

**Useful error documentation should include:**
- error code
- error message
- invalid code example
- explanation
- possible fix

**Example structure:**
Heading(Level 2): Unclosed multi-line comment

Heading(Level 3): Invalid code and error message

**Invalid code:**
```dnj
#/
This comment is never closed
```

**Error:**
```text
Error[<Errorcode>] Line[<Linenumber>]: Unclosed multi-line comment. Expected closing marker '/#'.
```

Heading(Level 3): Reason for this error

The multi-line comment starts with `#/` but does not end with `/#`.

Heading(Level 3): Fix for this error

**Add the closing marker:**
```dnj
#/
This comment is closed.
/#
```

Good error documentation helps developers debug code and helps AI tools understand how invalid code should be corrected.

---

## Grammar reference

The project should eventually include a central grammar reference.

**Recommended file:**
```text
docs/004-additional-documentation/grammar_reference.md
```

This file should collect the most important grammar rules from the syntax documents.

**Example:**
```text
variable_declaration:
	variable_identifier "=" expression

variable_identifier:
	"!" identifier
```

```text
function_definition:
	"function" return_type? function_identifier ":" indented_function_body

function_identifier:
	"$" identifier
```

The grammar reference should not replace the detailed syntax documents. It should act as a central overview for implementers, contributors and tool developers.

---

## AI prompt guide

The project should eventually include a short guide for using AI tools with DatalytNJ.

**Recommended file:**
```text
docs/004-additional-documentation/ai_prompt_guide.md
```

The AI prompt guide should explain how to prompt AI tools when generating or reviewing DatalytNJ code.

**Example prompt:**
```text
Generate DatalytNJ code using the following rules:
- Variables start with `!`.
- Functions start with `$`.
- Blocks are indentation-based.
- Boolean literals are `TRUE` and `FALSE`.
- Null is written as `NULL`.
- Function parameters are defined inside an `args:` block.
- Function calls use named arguments without `!` on the left side.
```

This is useful because DatalytNJ has syntax that AI tools may not know by default.

**A good AI prompt guide should include:**
- short language rule summary
- common mistakes AI tools should avoid
- examples of good prompts
- examples of expected output

---

## Long-term documentation goals

**The long-term goal is to make the DatalytNJ repository useful for:**
- language users
- contributors
- compiler/interpreter developers
- documentation writers
- AI coding tools
- future IDE or editor extension developers

**To reach this goal, the project should provide:**
- strict syntax documentation
- many valid examples
- many invalid examples
- tutorial-style example files
- a style guide
- error message documentation
- a grammar reference
- an AI prompt guide
- real example projects

The more consistent examples the repository contains, the easier it becomes for humans and AI tools to understand and generate correct DatalytNJ code.

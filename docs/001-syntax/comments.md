# Comments

**ToC:**
- [Purpose](#purpose)
- [Syntax](#syntax)
- [Grammar](#grammar)
- [Rules](#rules)
- [Single-line comments](#single-line-comments)
- [Multi-line comments](#multi-line-comments)
- [Comment marker spacing](#comment-marker-spacing)
- [Error behavior](#error-behavior)
- [Valid examples](#valid-examples)
- [Invalid examples](#invalid-examples)

---

## Purpose

Comments are ignored by the compiler/interpreter.

Comments can be used to explain code, temporarily disable code, or add notes for developers.

---

## Syntax

**Single-line comment:**
```dnj
# comment text
```

**Multi-line comment:**
```dnj
#/
comment text
/#
```

---

## Grammar

```text
single_line_comment:
	"#" comment_text_until_line_end

multi_line_comment:
    "#/" comment_text_until_first_closing_marker "/#"
```

---

## Rules

- Comments are ignored by the compiler/interpreter.
- Comments are ignored during lexing and are not passed to the parser.
- A single-line comment starts with `#`.
- A single-line comment ends at the end of the current line.
- A multi-line comment starts with `#/`.
- A multi-line comment ends with `/#`.
- The multi-line comment start marker `#/` must be written without spaces.
- If `#` and `/` are separated by whitespace, it is treated as a single-line comment.
- The multi-line comment end marker `/#` must be written without spaces.
- If a multi-line comment is not closed with `/#`, the compiler/interpreter throws an error.
- Nested multi-line comments are not supported.
- If `#/` appears inside a multi-line comment, it is treated as normal comment text.
- The multi-line comment ends at the first following `/#`.
- Comment markers inside string values are treated as normal text.

---

## Single-line comments

A single-line comment starts with `#` and continues until the end of the line.

**Example syntax:**
```dnj
# This is a single-line comment
```

> The compiler/interpreter ignores everything after `#` until the line ends.

**Inline comment example:**
```dnj
!name = "Name" # This stores the user name
```

> In this example, only this part is executed: `!name = "Name"`. The comment is ignored: `# This stores the user name`.

---

## Multi-line comments

A multi-line comment starts with `#/` and continues until the next closing marker `/#`.

**Example syntax:**
```dnj
#/
This is a multi-line comment.
It can span multiple lines.
/#
```

> Everything between `#/` and `/#` is ignored by the compiler/interpreter.

**Multi-line comment example:**
```dnj
#/
!name = "Name"
!age = 23
/#

!active = TRUE
```

> In this example, only this statement is executed: `!active = TRUE`.

---

## Comment marker spacing

The characters `#` and `/` must be directly next to each other to start a multi-line comment.

**This starts a multi-line comment:**
```dnj
#/
This is a multi-line comment.
/#
```

**This starts a single-line comment:**
```dnj
# / This is a single-line comment
```

> Because there is a space between `#` and `/`, the compiler/interpreter treats `#` as the start of a single-line comment.

---

## Error behavior

If a multi-line comment starts with `#/` and no closing `/#` is found, the compiler/interpreter throws an error.

**Invalid example:**
```dnj
#/
This comment is never closed
```

**Error message:**
```text
Error[<Errorcode>] Line[<Linenumber>]: Unclosed multi-line comment. Expected closing marker '/#'.
```

> The error line number should point to the line where the multi-line comment started.

---

## Valid examples

**Single-line comments:**
```dnj
# This is a comment

!name = "Name" # This is an inline comment
```

**Multi-line comments:**
```dnj
!name = "Name"

#/
This is a multi-line comment.
This is ignored.
!age = 29
#/ This is treated as normal comment text.
The comment ends here:
/#

!active = TRUE
```

**`# /` is a single-line comment:**
```dnj
# / This is not a multi-line comment
```

**Comment markers inside strings:**
```dnj
!text = "# this is not a comment"
!blockText = "#/ this is not a multi-line comment /#"
```

---

## Invalid examples

**Example 1:**
```dnj
#/
This multi-line comment is not closed
```

> Invalid because the multi-line comment does not end with `/#`.

**Example 2:**
```dnj
#/
This multi-line comment is closed incorrectly.
#/
```

> Invalid because the multi-line comment must end with `/#`, not `#/`.

**Example 3:**
```dnj
#/
This multi-line comment is closed with a space.
/ #
```

> Invalid because the multi-line comment end marker must be written as `/#` without spaces.

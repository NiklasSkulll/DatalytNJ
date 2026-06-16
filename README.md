# **DatalytNJ** - Programming language

**Table of Contents**
- [Project overview](#project-overview)
- [Project status](#project-status)
- [Language overview](#language-overview)
- [Example](#example)
- [Design goals](#design-goals)
- [Documentation](#documentation)
  - [Syntax documentation](#syntax-documentation)
- [Project structure](#project-structure)
  - [Folder overview](#folder-overview)
- [Implementation](#implementation)
- [Design influences](#design-influences)
- [Maintainers](#maintainers)
- [Branding](#branding)
- [License](#license)

---

## Project overview

DatalytNJ is a compiled programming language focused on readability, structured code and flexible programming styles.

It uses indentation-based code blocks, optional explicit type declarations and a script-like syntax while supporting both procedural programming and optional object-oriented programming.

DatalytNJ source files use the `.dnj` file extension.

---

## Project status

DatalytNJ is currently in the early design and development phase.

The language specification is being designed first, followed by the implementation of the compiler/interpreter in C++.

**Current focus areas:**
- Language syntax design
- Variable declarations
- Comments
- Expressions
- Function definitions
- Compiler/interpreter project structure

---

## Language overview

- **Language style:** Compiled programming language
- **Programming style:** Procedural with optional object-oriented programming
- **Source file extension:** `.dnj`
- **Project file extension:** `.dnjproj`
- **Planned solution file extension:** `.dnjsln`
- **Typing:** Optional explicit type declarations with runtime type checking
- **Blocks:** Indentation-based
- **Comments:** Single-line and multi-line comments
- **Variables:** Variable identifiers start with `!`
- **Functions:** Function identifiers start with `$`

---

## Example

```dnj
# Variable declarations
[string]!name = "Name"
[int]!age = 25
!active = TRUE

# Function definition
function $greet:
	args:
		[string]!name
		[int]!age = 0

	return "Hello " + !name

# Function call
!message = $greet(name = !name, age = !age)
```

---

## Design goals

**DatalytNJ is designed with the following goals:**
- readable syntax
- clear structure
- script-like development experience
- support for larger applications
- optional explicit typing
- optional object-oriented programming
- compiled execution
- beginner-friendly syntax without limiting future scalability

---

## Documentation

The language design documentation is organized in the `docs/` folder.

```text
docs/
├── 001-syntax/
├── 002-types/
├── 003-compiler/
└── 004-additional-documentation/
```

### Syntax documentation

**The syntax documentation currently includes:**
- comments
- expressions
- function definitions
- variable declarations

**Planned syntax documentation:**
- classes
- print statements
- control flow

---

## Project structure

```text
DatalytNJ/
├── README.md
├── CMakeLists.txt
│
├── docs/
├── examples/
├── include/
├── src/
├── tests/
├── scripts/
└── build/
```

### Folder overview

- `docs/` contains language design and project documentation.
- `examples/` contains example programs written in DatalytNJ.
- `include/` contains C++ header files for the compiler/interpreter.
- `src/` contains the C++ implementation files.
- `tests/` contains automated tests for language features.
- `scripts/` contains helper scripts for building and running the project.
- `build/` contains generated build output and should not be committed to Git.

---

## Implementation

The compiler/interpreter is planned to be implemented in C++.

The first implementation goal is to build a working interpreter for the core language features. Compiler/code generation support can be added later after the syntax, parser, AST and runtime behavior are stable.

**Planned implementation stages:**
1. Lexer
2. Parser
3. Abstract Syntax Tree
4. Runtime values and environment
5. Interpreter
6. Diagnostics and error reporting
7. Code generation

---

## Design influences

**DatalytNJ is influenced by several programming language styles, including:**
- script-oriented readability
- indentation-based code blocks
- optional explicit typing
- procedural programming
- object-oriented programming

The goal is not to copy another language, but to build a language with its own consistent syntax and development experience.

---

## Maintainers

DatalytNJ is created and maintained by Niklas Schneider and Jonas Weirauch.

**Maintainers:**
- [NiklasSkulll](https://github.com/NiklasSkulll)
- [jonasyr](https://github.com/jonasyr)

The project is intended to grow as an open and community-driven programming language.

---

## Branding

See [BRANDING.md](BRANDING.md) for branding and project-name usage guidelines.

---

## License

DatalytNJ is licensed under the GNU General Public License v3.0 or later (`GPL-3.0-or-later`).

See the [LICENSE](LICENSE) file for details.

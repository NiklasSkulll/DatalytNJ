# Detailed project structure

```text
DatalytNJ/
├── README.md                                        # Main project overview, goals, setup instructions and examples
├── CMakeLists.txt                                   # CMake build configuration for compiling the C++ project
│
├── docs/                                            # Language design and project documentation
│   ├── 001-syntax/                                  # Syntax rules of the DatalytNJ language
│   │   ├── comments.md                              # ✅
│   │   ├── expression_definitions.md                # ✅
│   │   ├── function_definitions.md                  # ✅
│   │   ├── variable_declarations.md                 # ✅
│   │   ├── classes.md                               # ❌
│   │   ├── print_statements.md                      # ❌
│   │   └── control-flow.md                          # ❌
│   │
│   ├── 002-types/                                   # Type system, built-in types and type checking behavior
│   │   ├── type_system.md                           # ❌
│   │   └── built_in_types.md                        # ❌
│   │
│   ├── 003-compiler/                                # Internal compiler/interpreter architecture documentation
│   │   ├── compiler_pipeline.md                     # ❌
│   │   ├── lexer.md                                 # ❌
│   │   ├── parser.md                                # ❌
│   │   ├── ast.md                                   # ❌
│   │   ├── interpreter.md                           # ❌
│   │   └── code_generation.md                       # ❌
│   │
│   └── 004-additional-documentation/                # Extra notes that do not directly belong to syntax, types, or compiler design
│       ├── ai_friendly_documentation_guidelines.md  # ✅
│       ├── detailed_project_structure.md            # ✅
│       ├── file_extensions_to_avoid.md              # ✅
│       └── syntax_highlighting.md                   # ❌
│
├── examples/                                        # Example programs written in DatalytNJ
│   ├── hello.dnj                                    # ❌
│   ├── variables.dnj                                # ❌
│   ├── comments.dnj                                 # ❌
│   ├── expressions.dnj                              # ❌
│   └── functions.dnj                                # ❌
│
├── include/                                         # Public C++ header files for the compiler/interpreter
│   └── dnj/                                         # DatalytNJ C++ namespace/module headers
│       ├── lexer/                                   # Header files for tokenizing source code
│       │   ├── Token.hpp                            # ❌
│       │   ├── TokenType.hpp                        # ❌
│       │   └── Lexer.hpp                            # ❌
│       │
│       ├── parser/                                  # Header files for parsing tokens into an AST
│       │   └── Parser.hpp                           # ❌
│       │
│       ├── ast/                                     # Header files for AST node structures
│       │   ├── Expr.hpp                             # ❌
│       │   ├── Stmt.hpp                             # ❌
│       │   ├── LiteralExpr.hpp                      # ❌
│       │   ├── VariableExpr.hpp                     # ❌
│       │   ├── BinaryExpr.hpp                       # ❌
│       │   ├── VariableDeclStmt.hpp                 # ❌
│       │   └── FunctionDeclStmt.hpp                 # ❌
│       │
│       ├── runtime/                                 # Header files for runtime values, scopes and interpretation
│       │   ├── Value.hpp                            # ❌
│       │   ├── Environment.hpp                      # ❌
│       │   └── Interpreter.hpp                      # ❌
│       │
│       ├── diagnostics/                             # Header files for errors, warnings and reporting
│       │   ├── Error.hpp                            # ❌
│       │   └── ErrorReporter.hpp                    # ❌
│       │
│       └── cli/                                     # Header files for the command-line interface
│           └── Cli.hpp                              # ❌
│
├── src/                                             # C++ implementation files for the compiler/interpreter
│   ├── main.cpp                                     # ❌
│   │
│   ├── lexer/                                       # Lexer implementation
│   │   └── Lexer.cpp                                # ❌
│   │
│   ├── parser/                                      # Parser implementation
│   │   └── Parser.cpp                               # ❌
│   │
│   ├── ast/                                         # AST implementation
│   │   ├── Expr.cpp                                 # ❌
│   │   └── Stmt.cpp                                 # ❌
│   │
│   ├── runtime/                                     # Runtime and interpreter implementation
│   │   ├── Value.cpp                                # ❌
│   │   ├── Environment.cpp                          # ❌
│   │   └── Interpreter.cpp                          # ❌
│   │
│   ├── diagnostics/                                 # Error and diagnostic reporting implementation
│   │   ├── Error.cpp                                # ❌
│   │   └── ErrorReporter.cpp                        # ❌
│   │
│   └── cli/                                         # Command-line interface implementation
│       └── Cli.cpp                                  # ❌
│
├── tests/                                           # Automated tests for lexer, parser, expressions, variables and functions
│   ├── lexer_tests.cpp                              # ❌
│   ├── parser_tests.cpp                             # ❌
│   ├── expression_tests.cpp                         # ❌
│   ├── variable_tests.cpp                           # ❌
│   └── function_tests.cpp                           # ❌
│
├── scripts/                                         # Helper scripts for building, running and testing the project
│   ├── build.sh                                     # ❌
│   ├── build.ps1                                    # ❌
│   └── run_examples.ps1                             # ❌
│
└── build/                                           # Generated build output (not committed to git)
```

# UTDLang Compiler Project

[![UTDLang Compiler Project demo](media/demo.gif)](media/demo.mp4)

[Watch the 23-second demo](media/demo.mp4)

This repository contains a small compiler front-end for the UTD language. It implements the typical compiler phases needed for parsing and semantic analysis: a lexer (JFlex), a parser (CUP), AST node definitions, scoped symbol tables, and a type-checking/semantic analysis pass. The project includes a set of test programs and expected outputs to exercise the type checker.

## Key components

- `tokens.jflex` — lexer specification (JFlex)
- `grammar.cup` — parser grammar (CUP)
- `Lexer.java`, `parser.java`, `sym.java` — generated lexer/parser scaffolding
- `AstNodes.java` — AST classes and node utilities
- `SemanticContext.java`, `SymbolTable.java`, `TypeInfo.java`, `SemanticException.java` — semantic analysis and type system
- `TypeCheckingTest.java`, `LexerTest.java`, `ScannerTest.java` — test drivers

## Build and run

You need a Java JDK. The JFlex and CUP jars are in the repo, so there is nothing else to install.

```
make all                                         # generate the lexer and parser, then compile
make run                                         # type-check example3In.txt
make run RUN_INPUT=p3tests/p3tests/badDec.as RUN_OUTPUT=badDec-output.txt   # type-check any program
make clean
```

`make run` prints the program and the type checker's output, and writes the output to `RUN_OUTPUT`. For inputs that don't end in `.txt`, always set `RUN_OUTPUT`, or the output overwrites the input file.

## Tests

- Test programs are in `p3tests/p3tests/`.
- Expected outputs are in `p3tests-results/`.

[Project page](https://www.veermickey.com/projects/utdlang/)

# hello_world

"Hello, World!" in every programming language — a growing collection of minimal programs that print the classic greeting, one file per language.

**Status:** Active (add new languages via PR).

---

## What's here

64 language implementations as of the last update. Each is a standalone file at the repo root; the README contains a table mapping every language to its file and the command to run it.

**Languages included** (A–Z):

Ada, Assembly (FASM/Win32), AWK, BASIC, Batch (Windows), Brainfuck, C, C#, C++, Chef, Clojure, COBOL, CoffeeScript, Crystal, D, Dart, Elixir, Elm, Erlang, F#, Forth, Fortran, Go, Groovy, Hack, Haskell, HTML, Idris, INTERCAL, Java, JavaScript, Julia, Kotlin, Lisp (Common Lisp), LOLCODE, Lua, MATLAB, Nim, Objective-C, OCaml, Pascal, Perl, PHP, PowerShell, Prolog, Python, R, Racket, Ruby, Rust, Scala, Scheme, Shell (Bash), Smalltalk, SQL, Swift, Tcl, TypeScript, Vala, VB.NET, VBScript, Whitespace, XSLT, Zig.

There are also platform-specific subdirectories: `android/` and `dotnet10/`.

---

## How to run a sample

You need the language's compiler, interpreter, or runtime installed. The README table lists the exact command for each language. A few quick examples:

| Language | Command |
|---|---|
| Python | `python hello.py` |
| Go | `go run hello.go` |
| Rust | `rustc hello.rs && .\hello.exe` |
| JavaScript | `node hello.js` |
| Ruby | `ruby hello.rb` |
| PowerShell | `pwsh -File .\hello.ps1` |

For languages that require a specialized environment (Chef, INTERCAL, Whitespace, Brainfuck, MATLAB, SQL), the README notes which interpreter to use.

---

## Contributing

Open a PR adding a new `hello.<ext>` file at the repo root. Include the language name, filename, and run command in the README table row. Languages already present don't need new entries — check the table before submitting.

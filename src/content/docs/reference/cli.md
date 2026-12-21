---
title: Command-Line Interface
description: Flags, stdin, exit codes, and argument handling for the pyle interpreter.
---

The `pyle` binary runs a script file, reads one from stdin, or executes an inline code string. There is no REPL and no persistent session between runs.

## Usage

```sh
pyle [options] [script] [args...]
pyle [options] -c "code" [args...]
```

| Flag | Description |
| --- | --- |
| `-h`, `--help` | Print usage and exit |
| `-v`, `--version` | Print version information and exit |
| `-c`, `--code "code"` | Execute the given string as Pyle source (also `--code=...`) |
| `-d`, `--dissassamble` | Print the disassembled bytecode before running |

The misspelling `--dissassamble` is the actual flag name. `-d` is the short form.

```sh
pyle --version
# Pyle version {{pyle.version}} (abc1234)

pyle -d script.pyl
pyle -c "print(1 + 2)"
pyle script.pyl one two --flag
```

## Inline code

`-c` / `--code` runs a string as a complete program. It is one-shot: each invocation starts a fresh VM, so no state carries between runs.

```sh
pyle -c "print(1 + 2)"                                  # 3
pyle -c 'let m = import("math"); print(m.sqrt(16))'     # 4
pyle -c 'let os = import("os"); print(os.args)' a b     # [a, b]
```

Everything after the code string goes to the script as `os.args`, exactly like the script path. The virtual script name becomes `<code>` in error messages.

The ability to run inline strings does not make `pyle` a REPL: there is no prompt, no read-eval-print loop, and no shared state across invocations.

## Reading from stdin

Use `-` as the script path to read the program from stdin.

```sh
echo 'print("hi")' | pyle -
```

The virtual script name becomes `<stdin>` in error messages.

## Argument splitting

The interpreter uses a simple, predictable rule:

- Flags before the script path (or `-c` code) belong to `pyle`.
- The first non-flag token is the script path; with `-c`, its argument is the code and there is no separate script path.
- Everything after the script path (or after the `-c` code) goes to the script verbatim, even `-d` or `--version`.
- `--` before the script forces positional parsing.

```sh
pyle -d script.pyl -v
```

Here `-d` is interpreted by `pyle`, and `-v` is passed to the script. Inside the script, `os.args` is `["-v"]`.

```pyle
let os = import("os")
print(os.args)
print(os.script_path())
print(os.script_dir())
```

## Exit codes

| Situation | Exit code |
| --- | --- |
| Successful run | `0` |
| `--version` or `--help` | `0` |
| No script given | `1` |
| Lex, parse, or compile error | `1` |
| Uncaught runtime panic | `1` |
| Script calls `exit(n)` | `n` |

`exit(code?)` exits immediately with the given code, defaulting to `0`.

```pyle
if not ok {
    exit(2)
}
```

## Declaration files

The interpreter refuses to run or import a `.d.pyl` file:

```text
Error: 'std/os.d.pyl' is a type definition file, not a script.
```

Declaration files are for editors and the language server.

## Import paths

The interpreter adds two directories to the import path:

- `std/` next to the executable.
- `./std/` relative to the current working directory.

That is how `import("worker")` finds `std/worker.pyl`. Add more with `add_import_path`.

## Globals set by the CLI

The CLI sets `PYLE_GIT_HASH` to the build's git hash. `PYLE_VERSION` is always available.

```pyle
printf("Pyle {} ({})", PYLE_VERSION, PYLE_GIT_HASH)
```

`PYLE_GIT_HASH` is only set by the CLI, not by `libpyle`.

## Environment variables

The interpreter does not require any environment variables. Worker processes are initialized from the spawn environment, so `os.is_worker()` and `os.worker_args()` work in the child.

## Related

- [os](/stdlib/os/) for `os.args`, `os.script_path()`, and `os.script_dir()`.
- [Bytecode & VM](/reference/bytecode/) for the `-d` output.

# `wasm2native`: native executables via wasm2c (unstable)

The `wasm2native` unstable feature lets `moon build --target wasm` produce a
real native executable in addition to working entirely on the wasm pipeline.
It exists for hosts where `moonc` has no C/native backend — for example
platforms that are only served by the wasm build of the compiler ("wasmoo"),
which rejects `-target native` outright.

```console
$ moon -Z wasm2native build --target wasm
$ ./_build/wasm/release/build/main/main   # a real native executable
```

## How it works

The wasm pipeline is unchanged up to and including `link-core` (which links
the program in WASI mode, importing only `wasi_snapshot_preview1` functions).
With the feature enabled, the otherwise no-op `MakeExecutable` action on the
wasm backend lowers into a single chained command:

1. **`wasm2c`** (from [WABT]) translates the linked `.wasm` into portable C
   (`__wasm2c_module.c`/`.h`, module name `moonbit`);
2. **`moon tool write-wasm2c-harness`** parses the generated header and emits
   a matching host harness (`__wasm2c_harness.c`) containing `main()` and
   minimal WASI shims — `fd_write` (stdout/stderr) and `proc_exit` are
   implemented, any other WASI import gets an `ENOSYS` stub. The harness must
   be generated rather than shipped statically because the wasm2c
   `instantiate` signature depends on which imports the module actually uses;
3. the system **C compiler** compiles both together with the wasm2c runtime
   sources (`wasm-rt-impl.c` etc.) into the executable, placed next to the
   `.wasm` artifact (same stem, no extension; `.exe` would apply on Windows,
   but see limitations).

Wasm traps (e.g. panics) are caught by the harness, reported as
`wasm trap: <reason>` on stderr, and exit with status 1.

## Toolchain discovery

| Tool | Default | Override |
| --- | --- | --- |
| `wasm2c` | found in `PATH` | `WASM2C_OVERRIDE` |
| runtime sources | `<wabt-prefix>/share/wabt/wasm2c`, derived from the resolved `wasm2c` path | `WASM2C_RUNTIME_DIR` |
| `wasm-rt.h` | `<wabt-prefix>/include`, falling back to the runtime dir | (follows the above) |
| C compiler | first of `cc`, `gcc`, `clang` in `PATH` | `WASM2C_CC` |

Install WABT with e.g. `brew install wabt` or from
[the WABT repository][WABT].

## Scope and limitations

* Only applies to `moon build` on the **wasm** backend (not wasm-gc — wasm2c
  cannot translate WasmGC). `moon run` and `moon test` still execute the wasm
  artifact through `moonrun`.
* The module must export `_start`, i.e. be a main package linked in WASI mode
  (the default with the `wasi_link` feature). Imports from modules other than
  `wasi_snapshot_preview1` are rejected.
* Not supported on Windows (the command chain relies on `sh`).
* WASI coverage is intentionally minimal: stdout/stderr output and exit codes
  work; programs calling other system interfaces will hit `ENOSYS` stubs at
  runtime (reported on stderr).

[WABT]: https://github.com/WebAssembly/wabt

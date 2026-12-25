# ball-build

`ball-build` is the build system for BALL programs. The tool is written in
BALL in `build.rill`. It reads a `ball.build` manifest and compiles targets to
native x86-64 Linux executables through `bounce`.

Part of [BALL](https://github.com/llm-generated-lang/ball), generated for
the [llm-generated-lang research record](https://github.com/llm-generated-lang).

`ball-build` needs the BALL runtime and the `bounce` compiler:

- https://github.com/llm-generated-lang/ball
- https://github.com/llm-generated-lang/bounce

In a BALL checkout with submodules, this repository is at `subprojects/build`.
The `ball-build` command at the BALL root runs this program.

## Manifest

Each non-comment line has this form:

```
TARGET = SOURCE [BOUNCE_OPTIONS...]
```

`TARGET` is the output executable path. `SOURCE` is a BALL source file.
Options after `SOURCE` are passed to `bounce`: `--governor`, `--header`,
`--link`, `--cxx`, or `-I`. Paths are relative to the manifest directory.
Paths with spaces are not supported.

Example:

```
build/fizzbuzz = examples/fizzbuzz.rill
build/rill = subprojects/editor/rill.rill --governor subprojects/compiler/governors/hardened.rillgov
```

## Run

From the BALL checkout root:

```
python3 ball subprojects/build/build.rill --list
python3 ball subprojects/build/build.rill build/fizzbuzz
python3 ball subprojects/build/build.rill --file path/to/ball.build TARGET
python3 ball-build build/rill
```

The default manifest is `ball.build` in the current directory. Output
directories are created as needed.

## Files

- `build.rill`: manifest parser, option parser, include and governor expansion,
  and native build runner
- `headers/std.rillh`: shared path and word helpers
- `governors/build.rillgov`: resource governor for ball-build

## License

MIT. See `LICENSE`.

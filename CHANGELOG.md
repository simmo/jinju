# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Unknown flags in non-strict mode: with `strict: false`, `run` receives the flags a command doesn't define in `unknown`, as given (e.g. `--foo=bar`), so it can pass them on to another tool. `strict` can be set on the program, a scope or a command, and the nearest setting wins
- Value types `flag.date` / `arg.date` (ISO 8601, as a `Date`), `flag.json` / `arg.json` (any JSON, typed as `JsonValue`) and `flag.entry` / `arg.entry` (`key=value` as a `[key, value]` pair, for `-D key=value`), and `choices` on `flag.number` / `arg.number`, which narrows the type
- Cancellation: `run` receives a `signal` (`AbortSignal`), aborted on Ctrl+C or `SIGTERM` while the command runs. A cancelled run exits with `128` plus the signal's number (`130` for Ctrl+C), the first cancellation decides the exit code, and a second signal gets Node's default handling. `jinju({ signals })` chooses the signals, and `app.run(argv, { signal })` (`RunOptions`) cancels from your own `AbortSignal`. `Command.execute` takes the signal as a second argument
- Deprecation: `deprecated: true` or `deprecated: 'Use --dest instead'` on a command or flag keeps it working, but prints a warning to stderr when it's used (`ErrorTemplate.formatWarning`) and marks it in help (`HelpTemplate.formatDeprecated`, and a `deprecated` field on `HelpData`, `HelpCommand` and `HelpFlag`)
- `.multiple({ separator: ',' })` on a flag also splits each value, so `--tag a,b` gives two values (also for values from environment variables). Help shows the separator, and `HelpParam` has a `separator` field

### Changed

- **Breaking:** `RunContext` has two new fields, `unknown` and `signal`, which `run` always receives. Code that builds a context by hand, e.g. to unit-test a handler written separately, must add them: `unknown: []` and `signal: new AbortController().signal`
- **Breaking:** `.default()` takes each default as its own argument. Replace `.multiple().default(['a', 'b'])` with `.multiple().default('a', 'b')`; single defaults (`.default('x')`) are unchanged. An array is now always one value (e.g. an `entry` pair). Modifiers work in any order, since a param keeps all its default values and a single one uses the first. `DefaultValue` is now `DefaultValues` (the argument list), `ParamInit.defaultValue` is now `defaults`, and `Param.defaults` holds the values
- **Breaking:** `HelpParam.choices` and `ParamOptions.choices` are `readonly (string | number)[]`, since `flag.number` and `arg.number` take `choices`. Custom help templates that treat choices as strings should convert them, e.g. with `String(choice)`

### Fixed

- `.multiple(on)` with a non-literal `boolean` keeps its `V | V[]` type through `.required()` and `.default()`, which previously narrowed it to `V`
- Help shows object defaults as JSON and `Date` defaults in ISO 8601, instead of `[object Object]` and a local date string, and falls back to `String(value)` for values JSON can't represent. `HelpTemplate.formatValue` takes the value type's name as an optional second argument
- Docs favicons include PNG, ICO and Apple touch icon versions alongside the SVG, so they show in Safari too

## [0.1.1] - 2026-10-25

### Changed

- Tooling: updated `fallow` to 3.35 and `tsdown` to 0.23.2

## [0.1.0] - 2026-10-24

### Added

- Flags: `flag.string` (with typed `choices`), `flag.number` (`min`, `max`, `integer`), `flag.url`, `flag.email`, `flag.directory` and `flag.file` (`exists`), and `flag.custom` for user-defined parsers, which may be async
- Standard Schema support: `flag.schema(schema, name?)` and `arg.schema(schema, name?)` use any Standard Schema (zod, valibot, arktype, …) as the parser, with types from the schema's output. Schemas that can't receive a string (e.g. `z.number()`) are type errors. No new dependencies; a compatible `StandardSchemaV1` type is exported
- Environment variable fallback: `env: 'API_TOKEN'` on any flag reads the variable when the flag isn't given (priority: argv, env, default), parsed and validated like a command-line value. `jinju({ env })` supplies the variables (defaults to `process.env`), and `HelpFlag.env` exposes them to help templates
- Switches: `flag.boolean` (with `--no-x` negation, and `--x=<value>` accepting `true`/`false`, `1`/`0`, `yes`/`no`, `on`/`off`) and `flag.count` (`-vvv`). Built-in `--help`/`--version` follow the same rules
- Positional args: `arg.*` creators sharing the same parsers as flags, plus `arg.custom`
- Immutable modifiers `.required()`, `.multiple()` and `.default()` on flags and args, with fully inferred types (`InferFlagType`, `InferArgType`, `InferFlags`, `InferArgs`). `Flag`, `Arg` and `Switch` are classes built on a shared abstract `Param` base. Every type used in a public signature is exported (e.g. `Param`, `Defined`, `ParseOptions`, `MergeFlags`, `CheckArgs`)
- Positional allocation supporting one `.multiple()` arg in any position (e.g. `cp`-style `[...sources, dest]`)
- `command()` with typed `run` context, optional `name`, `aliases`, `hidden` and exit codes returned from `run`
- `scope()` for flags and args shared by groups of commands; scopes nest, and shared flags are accepted before the command name
- Dynamic segments: a `:name` key in the command tree reads a value before the command name into the commands' arg called `name` (e.g. `app my-site deploy`), with static names taking priority and setup checked by `jinju()`. Mistakes in the command tree are compile-time errors: `$` must be a command, one segment per level, no args on `$` next to a segment, and (with literal arg names) each command's segment args. `Arg` has a third type parameter carrying its literal `name`, and `CheckTree` (with its building blocks `TreeErrors`, `NodeErrors` and `SegmentError`) is exported
- `jinju()` program with nested command trees (`$` for a level's own command), built-in `--help`/`-h` and `--version`, help generation, `strict` mode and injectable `stdout`, `stderr` and `exit`
- Customisable help: pass a `HelpTemplate` instance as `help` to `jinju()`. Configure it with `sortFlags` and `showHidden`, or extend it and override any method: `render`, `sections`, the per-section and per-row formatters (`formatFlag`, `formatArg`, `formatCommand`, …) and the layout primitives. It renders from `HelpData`, the building blocks of a page with no filtering or sorting applied: the program, path, usage lines, and every subcommand, arg and flag with its syntax `label`, `source` (command, scope or built-in), raw details and creator `options`. Also exported: `formatPath`, and the `HelpTemplateOptions`, `HelpRow`, `HelpData`, `HelpProgram`, `HelpPathPart`, `HelpCommand`, `HelpArg`, `HelpFlag` and `HelpParam` types
- Customisable errors: pass an `ErrorTemplate` instance as `error` to `jinju()`. Configure it with `hint`, or extend it and override `render`, `sections`, `formatErrors`, `formatError`, `formatHint` or `formatCommand`. It renders from `ErrorData`: the program, the `JinjuError` instances, the matched path, the words as typed, and the matched level's `HelpData`. Also exported: the `ErrorData` and `ErrorTemplateOptions` types
- `packageVersion(import.meta.url)` reads `version` from the nearest `package.json`, for `jinju({ version })`
- Tokenizer support for `--x=v`, `--x v`, `-xv`, bundled shorts (`-abc`), negative numbers as values and `--`
- Error classes extending `JinjuError`; errors are collected and reported together
- Tooling: `fallow` (with type-aware analysis enabled, and `fallow dead-code` checked in CI), CI tests on Node 22, 24 and 26 (including loading the build with `require()`), coverage checks (100% required), CI summary support and type tests run by `vitest`
- `AGENTS.md` (imported by `CLAUDE.md`) with contributor guidance for coding agents, including keeping the changelog and documentation up to date
- Documentation site at https://jinju.js.org/, built with VitePress: guides and an API reference, with examples type-checked against the source. Docs are versioned: the root is the latest release, `/x.y.z/` each release and `/next/` the newest prerelease, with a version switcher. Every release redeploys it to GitHub Pages. For AI assistants, it publishes `llms.txt`, `llms-full.txt` and a Markdown copy of every page, with the types the examples show on hover written in as comments, and each page has a Copy page menu for copying it as Markdown or opening it in ChatGPT or Claude
- Docs tooling: `docs:dev`, `docs:build` and `docs:build:all` scripts, a docs build in CI (catching dead links and broken examples), and a test that every export has an entry in the API reference

### Changed

- `README.md` is now a short introduction. The full reference has moved to the documentation site, which is also the package's `homepage`
- Build is ESM-only (`dist/index.js`, `dist/index.d.ts`), built with `tsdown` (rolldown), with `exports` fixed to match the build output
- Requires Node `>=22.12`. CommonJS projects can `require('jinju')`, which loads the ESM build
- Replaced `eslint` with `oxlint` and `prettier` with `oxfmt`
- Updated `node` to `v24` (pinned to `24.22.0` in `.nvmrc`), `vitest` to `v5` and `typescript` to `v6`
- Updated GitHub Actions `actions/checkout` and `actions/setup-node` to `v7`
- Releases publish to npm with Trusted Publishing (OIDC) instead of an `NPM_TOKEN` secret, and published versions now carry provenance. Prereleases run from `release.yml` after CI passes on `main`
- Bump dependencies
- Releases are staged on npm (`npm stage publish` via trusted publishing) and go live once approved on npmjs.com
- VSCode config updates
- Updated LICENSE date

### Removed

- The 0.0.1 APIs (`celebrate`, `debug`, `fail`, `log`, `spinner`, `success`, `warn`) and configuration support, replaced by the command-line toolkit above
- CommonJS build, and `rollup` with its plugins (replaced by `tsdown`)

## [0.0.1] - 2025-05-06

### Added

- Initial setup
- New APIs; `celebrate`, `debug`, `fail`, `log`, `spinner`, `success`, `warn`
- Ability to set a configuration

[Unreleased]: https://github.com/simmo/jinju/compare/0.1.1...HEAD
[@simmo]: https://github.com/simmo
[0.0.1]: https://github.com/simmo/jinju/compare/0.0.1-beta.16...0.0.1
[0.1.1]: https://github.com/simmo/jinju/compare/0.1.0...0.1.1
[0.1.0]: https://github.com/simmo/jinju/compare/0.1.0-beta.1...0.1.0

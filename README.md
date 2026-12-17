# waxir-form-count

Use waxir-form-count when you want form count on HTML pages to fail loudly in CI instead of quietly in production.

Form count checks for HTML pages (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about form count
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/waxir-form-count/releases) and [wiki](https://github.com/tahuq/waxir-form-count/wiki)

## The problem

Edge cases drive this project. Example one: browsers repair broken markup differently than strict parsers. Example two: inline event handlers block a strict content security policy.

## Quick start

```sh
npx waxir-form-count sample.html
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.html"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Heading levels are often skipped, which hurts navigation for screen readers.
- Relative links resolve against the base element when one is present.
- The lang attribute affects hyphenation and screen reader voice.

## Setup

```sh
npm install github:tahuq/waxir-form-count
```

Zero dependencies; requires Node 20 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N pages |
| `--no-output` | only the exit status matters |
| `--json` | emit a JSON array of findings |

## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Browsers repair broken markup differently than strict parsers. Inline event handlers block a strict content security policy. Heading levels are often skipped, which hurts navigation for screen readers. Relative links resolve against the base element when one is present. The lang attribute affects hyphenation and screen reader voice. A canonical link only helps when it points to a reachable page.

## Example run

```
[FIXABLE] waxir-form-count page=1 browsers repair broken markup differently than strict parser
[OK] waxir-form-count page=2 inline event handlers block a strict content security policy
[FIXABLE] waxir-form-count page=3 heading levels are often skipped, which hurts navigation for
[FIXABLE] waxir-form-count page=4 relative links resolve against the base element when one is 
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Everything is a command-line option. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.

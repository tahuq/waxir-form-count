# Using waxir-form-count

This usage guide shows how to run waxir-form-count on HTML pages, from a one-off form count check to a step in a CI job.

```sh
npx waxir-form-count sample.html
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.html"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N pages |
| `--no-output` | only the exit status matters |
| `--json` | emit a JSON array of findings |

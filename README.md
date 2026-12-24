# doful

doful exists because inline handlers on HTML pages kept going wrong in our scripts.

Inline handlers checks for HTML pages (typescript, single file, no dependencies)

## Documentation

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)

## Quick start

```sh
npx doful sample.html
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.html"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Heading levels are often skipped, which hurts navigation for screen readers. That alone justifies a check. Add the fact that the lang attribute affects hyphenation and screen reader voice.

## Setup

```sh
npm install github:gomyx/doful
```

Zero dependencies; requires Node 20 or newer.

## Checks

- Inline event handlers block a strict content security policy.
- Relative links resolve against the base element when one is present.
- A canonical link only helps when it points to a reachable page.
- Browsers repair broken markup differently than strict parsers.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N pages |
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |

## Not supported

Regional variants are recognised but not normalised.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**CI friendly?**
Yes; exit status plus optional JSON.

**Large inputs?**
It reads pages incrementally, so memory use stays low.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Heading levels are often skipped, which hurts navigation for screen readers. The lang attribute affects hyphenation and screen reader voice. Inline event handlers block a strict content security policy. Relative links resolve against the base element when one is present. A canonical link only helps when it points to a reachable page. Browsers repair broken markup differently than strict parsers.

## Example run

```
[OK] doful page=1 heading levels are often skipped, which hurts navigation for
[WARN] doful page=2 the lang attribute affects hyphenation and screen reader voi
[WARN] doful page=3 inline event handlers block a strict content security policy
[OK] doful page=4 relative links resolve against the base element when one is 
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Fails closed; options open it up. Stable ordering of results.

## Releases

- No release yet.

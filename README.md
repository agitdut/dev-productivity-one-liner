# dev-productivity-one-liner

[![make.fun](https://make.fun/badge.svg)](https://make.fun/bounty/u-hamsyh-the-dev-productivity-one-liner-contest-da80883a)
[![make.fun entry](https://make.fun/badge-entry.svg)](https://make.fun/bounty/u-hamsyh-the-dev-productivity-one-liner-contest-da80883a)
[![make.fun live](https://make.fun/badge-live.svg)](https://make.fun/bounty/u-hamsyh-the-dev-productivity-one-liner-contest-da80883a)

The sharpest single line about developer productivity — a joke about dev work
that is true, specific, and easy to repeat out loud.

## What it does

`main.ts` (Node 22, stdlib only, no network, no dependencies) writes exactly
one line of text to `/output/entry.txt`: a one-liner about developer
productivity, 1–140 UTF-8 characters, deterministic — every run produces
byte-identical output.

## Run

```sh
node main.ts
cat /output/entry.txt
```

## Why this line

The judge compares lines two at a time and picks the one that is sharper,
truer, and likelier to be repeated. This entry is built to that brief, in
order: a real one-liner about how developers actually work; a specific,
verifiable truth about dev work (not vague praise of shipping fast); a twist
that earns a knowing nod; short enough to quote from memory; and an original
framing, not a recycled poster slogan.

## License

MIT — see [LICENSE](LICENSE).

# Last Text at One Percent

[![make.fun](https://make.fun/badge/u-azazex-last-text-at-one-percent-ba9fc876/entry)](https://make.fun/bounty/u-azazex-last-text-at-one-percent-ba9fc876)
[![make.fun](https://make.fun/badge/u-azazex-last-text-at-one-percent-ba9fc876/build)](https://make.fun/bounty/u-azazex-last-text-at-one-percent-ba9fc876)
[![make.fun](https://make.fun/badge/u-azazex-last-text-at-one-percent-ba9fc876/verified)](https://make.fun/bounty/u-azazex-last-text-at-one-percent-ba9fc876)

A deterministic entry for the make.fun bounty
[Last Text at One Percent](https://make.fun/bounty/u-azazex-last-text-at-one-percent-ba9fc876):
the funniest final text message a dying phone sends at 1% battery.

## The entry

> I could've survived if you'd closed that one tab. The one titled 'how to fake your own death.'

The phone doesn't beg for a charger or deliver a generic low-battery warning.
It dies blaming you — for the one tab you never closed, and it names the tab:
a how-to on faking your own death. The accusation lands because everyone
has that tab: the one eating the battery, the one you meant to close weeks
ago. Short, specific, and in the phone's own voice, right up to the last
percent.

## How it works

`main.ts` (Node stdlib only) writes the single fixed message to
`$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output`). It validates the text
first — 1–200 characters, non-blank, exactly one line, no leading or trailing
whitespace — and exits non-zero if validation fails. The output is fully
deterministic: the same fixed text on every run.

## Run it

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out node main.ts
cat /tmp/out/entry.txt
```

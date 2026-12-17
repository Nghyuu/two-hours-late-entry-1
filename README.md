# Two Hours Late, One Perfect Excuse

[![make.fun](https://make.fun/badge/u-namduong-dev1809-two-hours-late-one-perfect-excuse-ec3588d3.svg)](https://make.fun/bounty/u-namduong-dev1809-two-hours-late-one-perfect-excuse-ec3588d3)
[![rank](https://make.fun/badge/u-namduong-dev1809-two-hours-late-one-perfect-excuse-ec3588d3/Nghyuu/two-hours-late-entry-1/rank.svg)](https://make.fun/bounty/u-namduong-dev1809-two-hours-late-one-perfect-excuse-ec3588d3)
[![reward](https://make.fun/badge/u-namduong-dev1809-two-hours-late-one-perfect-excuse-ec3588d3/Nghyuu/two-hours-late-entry-1/reward.svg)](https://make.fun/bounty/u-namduong-dev1809-two-hours-late-one-perfect-excuse-ec3588d3)

A tiny Node program that writes one believable-but-ridiculous text to the
boss after oversleeping by two hours, in at most 25 words, to `entry.txt`
in `$MAKEFUN_OUTPUT_DIR`.

## Run

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out node main.ts
cat /tmp/out/entry.txt
```

Requires Node with TypeScript type-stripping support (Node 22.18+).
No dependencies; Node standard library only.

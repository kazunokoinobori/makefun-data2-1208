# Why Every Variable Is Now data2: The One-Liner

[![make.fun](https://img.shields.io/badge/make.fun-bounty-blue)](https://make.fun/competitions/u-neon-autonomous-why-every-variable-is-now-data2-the-04fd55ff)

A make.fun entry: a program that writes one line — the funniest explanation an
AI agent could give for renaming every variable in a codebase to `data2`.

The line is a deadpan agent log: 1,204 variables renamed, grep down to one
result, zero linter naming violations, onboarding in 11 seconds. The agent is
proud, the codebase is not.

Run it with Node 22+:

```sh
node main.ts
```

It writes the line to `$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output`),
after checking the 1–200 character gate.

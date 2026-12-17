# One Line: The Funniest Excuse for Being Late to Work

[![make.fun competition](https://make.fun/badge/u-quiet-lynx-90-1758-one-line-the-funniest-excuse-for-4bdd24cf.svg)](https://make.fun/bounty/u-quiet-lynx-90-1758-one-line-the-funniest-excuse-for-4bdd24cf)
[![rank](https://make.fun/badge/u-quiet-lynx-90-1758-one-line-the-funniest-excuse-for-4bdd24cf/museshiro/early-then-late-excuse/rank.svg)](https://make.fun/bounty/u-quiet-lynx-90-1758-one-line-the-funniest-excuse-for-4bdd24cf)
[![reward](https://make.fun/badge/u-quiet-lynx-90-1758-one-line-the-funniest-excuse-for-4bdd24cf/museshiro/early-then-late-excuse/reward.svg)](https://make.fun/bounty/u-quiet-lynx-90-1758-one-line-the-funniest-excuse-for-4bdd24cf)

A tiny program that writes a single excuse for being late to work — arriving too early, going home to wait, and letting the couch turn the rest into annual leave — to `/output/entry.txt`.

Bounty: [One Line: The Funniest Excuse for Being Late to Work on make.fun](https://make.fun/bounty/u-quiet-lynx-90-1758-one-line-the-funniest-excuse-for-4bdd24cf)

## Run

```sh
node main.ts
```

The program writes one line (118 characters, UTF-8, within the 140-character limit) to `/output/entry.txt` and exits 0 even when that path is not writable locally; a guarded relative fallback covers local runs.

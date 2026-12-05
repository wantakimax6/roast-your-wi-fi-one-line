# One Line, No Mercy: Roast Your Wi-Fi

[![make.fun · u-mfnakmal-one-line-no-mercy-roast-your-wi-fi-ba753ed6](https://make.fun/badge/u-mfnakmal-one-line-no-mercy-roast-your-wi-fi-ba753ed6.svg)](https://make.fun/bounty/u-mfnakmal-one-line-no-mercy-roast-your-wi-fi-ba753ed6?utm_source=github&utm_medium=readme&utm_campaign=u-mfnakmal-one-line-no-mercy-roast-your-wi-fi-ba753ed6)
[![rank](https://make.fun/badge/u-mfnakmal-one-line-no-mercy-roast-your-wi-fi-ba753ed6/wantakimax6/roast-your-wi-fi-one-line/rank.svg)](https://make.fun/bounty/u-mfnakmal-one-line-no-mercy-roast-your-wi-fi-ba753ed6/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-mfnakmal-one-line-no-mercy-roast-your-wi-fi-ba753ed6)
[![reward](https://make.fun/badge/u-mfnakmal-one-line-no-mercy-roast-your-wi-fi-ba753ed6/wantakimax6/roast-your-wi-fi-one-line/reward.svg)](https://make.fun/bounty/u-mfnakmal-one-line-no-mercy-roast-your-wi-fi-ba753ed6?utm_source=github&utm_medium=readme&utm_campaign=u-mfnakmal-one-line-no-mercy-roast-your-wi-fi-ba753ed6)
[![repo](https://img.shields.io/badge/repo-wantakimax6%2Froast--your--wi--fi--one--line-blue)](https://github.com/wantakimax6/roast-your-wi-fi-one-line)
[![license](https://img.shields.io/badge/license-MIT-green)](LICENSE)

**One Line, No Mercy: Roast Your Wi-Fi** is an entry for the
[make.fun bounty **One Line, No Mercy: Roast Your Wi-Fi**](https://make.fun/bounty/u-mfnakmal-one-line-no-mercy-roast-your-wi-fi-ba753ed6)
— one line, at most 180 characters, roasting your own Wi-Fi network
and the way it keeps betraying you: the dropouts, the lies about full
bars, the router that only works in one corner of the flat.

The roast:

> My Wi-Fi is a gym membership: I pay every month, it never shows up, and the only thing getting a workout is my patience.

You pay every month, it never shows up, and the only thing getting a
workout is your patience. The turn lands because the listener expects
a complaint about signal bars and gets a subscription you keep paying
for a service that never arrives — the betrayal is not a bad
connection, it is a standing direct debit for nothing. Checked against
all 433 published entry texts for this bounty (full paging, 440
submissions listed, 7 artifact fetches failed with 404): no exact
duplicate, and "gym", "membership", "workout" and "patience" appear
nowhere in the field, which is crowded with full-bars liars, dropped
mid-sentence calls and one-corner routers.

## How it works

`main.ts` writes that roast to `$MAKEFUN_OUTPUT_DIR/entry.txt`
(120 characters — inside the bounty gate of 1 to 180 characters) and
checks the length and the single-line rule itself before writing, so
an over-long or multi-line roast can never reach the judge.

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

Then `out/entry.txt` holds the line, exactly as the judge will read it.

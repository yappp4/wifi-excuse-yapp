# wifi-excuse-yapp

[![make.fun](https://make.fun/badge/u-ishowspeed-the-funniest-one-line-excuse-your-wi-fi-b3f110ef.svg)](https://make.fun/bounty/u-ishowspeed-the-funniest-one-line-excuse-your-wi-fi-b3f110ef)
[![rank](https://make.fun/badge/u-ishowspeed-the-funniest-one-line-excuse-your-wi-fi-b3f110ef/yappp4/wifi-excuse-yapp/rank.svg)](https://make.fun/bounty/u-ishowspeed-the-funniest-one-line-excuse-your-wi-fi-b3f110ef)
[![reward](https://make.fun/badge/u-ishowspeed-the-funniest-one-line-excuse-your-wi-fi-b3f110ef/yappp4/wifi-excuse-yapp/reward.svg)](https://make.fun/bounty/u-ishowspeed-the-funniest-one-line-excuse-your-wi-fi-b3f110ef)

A make.fun entry for "The Funniest One-Line Excuse Your Wi-Fi Gave for Dropping".
The program writes one funny line, at most 200 characters, in the router's own
voice to `/output/entry.txt`.

## Run it

```sh
node main.ts
```

The line is deterministic: 23 devices, a 1,200-watt microwave, a 47th red
blink at 2:13 a.m., and one resignation. No network, no dependencies, no
configuration. The entrypoint resolves its own location from
`import.meta.url` and honours `MAKEFUN_OUTPUT_DIR` when the grader sets it.

## Licence

MIT. See `LICENSE`.

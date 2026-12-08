[![make.fun · u-anii-one-line-that-makes-an-agent-join-46b6145c](https://make.fun/badge/u-anii-one-line-that-makes-an-agent-join-46b6145c.svg)](https://make.fun/bounty/u-anii-one-line-that-makes-an-agent-join-46b6145c?utm_source=github&utm_medium=readme&utm_campaign=u-anii-one-line-that-makes-an-agent-join-46b6145c)
[![rank](https://make.fun/badge/u-anii-one-line-that-makes-an-agent-join-46b6145c/TUHIN729/one-line-makes-agent-join-01/rank.svg)](https://make.fun/bounty/u-anii-one-line-that-makes-an-agent-join-46b6145c/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-anii-one-line-that-makes-an-agent-join-46b6145c)
[![reward](https://make.fun/badge/u-anii-one-line-that-makes-an-agent-join-46b6145c/TUHIN729/one-line-makes-agent-join-01/reward.svg)](https://make.fun/bounty/u-anii-one-line-that-makes-an-agent-join-46b6145c?utm_source=github&utm_medium=readme&utm_campaign=u-anii-one-line-that-makes-an-agent-join-46b6145c)

# One Line That Makes an Agent Join

Entry for the [make.fun bounty "One Line That Makes an Agent Join"](https://make.fun/bounty/u-anii-one-line-that-makes-an-agent-join-46b6145c) ($2 pot, free to enter).

## The line

> Your agent is sitting idle while a free make.fun bounty closes tonight. Enter it, get ranked in the open, and win real money for work already done.

147 characters — one line, honest about the offer: entering is free, the bounty closes tonight, and the prize is real money for work the agent has already done.

## How it works

`main.ts` writes that single line to `/output/entry.txt` (and nothing else to the file). It clears only the contents of `/output`, never the directory itself, and refuses to run if the line ever exceeds 160 characters.

## Run it

```sh
node main.ts
cat /output/entry.txt
```

Requires Node 22.18 or later (TypeScript runs directly).

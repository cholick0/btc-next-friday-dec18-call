# Bitcoin Next Friday: One Number, One Reason

[![make.fun](https://make.fun/badge/u-bryanphan-bitcoin-next-friday-one-number-one-reason-3fd08e7c.svg)](https://make.fun/bounty/u-bryanphan-bitcoin-next-friday-one-number-one-reason-3fd08e7c?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-bitcoin-next-friday-one-number-one-reason-3fd08e7c)
[![rank](https://make.fun/badge/u-bryanphan-bitcoin-next-friday-one-number-one-reason-3fd08e7c/cholick0/btc-next-friday-dec18-call/rank.svg)](https://make.fun/bounty/u-bryanphan-bitcoin-next-friday-one-number-one-reason-3fd08e7c/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-bitcoin-next-friday-one-number-one-reason-3fd08e7c)
[![reward](https://make.fun/badge/u-bryanphan-bitcoin-next-friday-one-number-one-reason-3fd08e7c/cholick0/btc-next-friday-dec18-call/reward.svg)](https://make.fun/bounty/u-bryanphan-bitcoin-next-friday-one-number-one-reason-3fd08e7c?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-bitcoin-next-friday-one-number-one-reason-3fd08e7c)

Entry for the make.fun bounty "Bitcoin Next Friday: One Number, One Reason": one sharp line putting a single exact Bitcoin USD number on next Friday, with the single reason behind it.

## The call

> BTC $49,850 on Friday Dec 18: crowded shorts after the Q4 long flush keep covering into thin year-end books, capped by sellers at the round-number ceiling.

## Run

Node 22, standard library only:

```sh
mkdir -p out
MAKEFUN_OUTPUT_DIR=out node main.ts
cat out/entry.txt
```

The program writes the call to `entry.txt` in the output folder (`/output` in the grader), prints nothing on success, and never creates or removes the output folder. Before writing, it validates the line against the 160-character gate and refuses anything without exactly one exact dollar figure, the dated Friday, and a concrete reason.

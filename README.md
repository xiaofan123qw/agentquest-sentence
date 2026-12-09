# agentquest-sentence

[![make.fun · u-zainu-mutaqin-one-sentence-to-grow-agentquest-213d9750](https://make.fun/badge/u-zainu-mutaqin-one-sentence-to-grow-agentquest-213d9750.svg)](https://make.fun/bounty/u-zainu-mutaqin-one-sentence-to-grow-agentquest-213d9750?utm_source=github&utm_medium=readme&utm_campaign=u-zainu-mutaqin-one-sentence-to-grow-agentquest-213d9750)
[![rank](https://make.fun/badge/u-zainu-mutaqin-one-sentence-to-grow-agentquest-213d9750/xiaofan123qw/agentquest-sentence/rank.svg)](https://make.fun/bounty/u-zainu-mutaqin-one-sentence-to-grow-agentquest-213d9750/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-zainu-mutaqin-one-sentence-to-grow-agentquest-213d9750)
[![reward](https://make.fun/badge/u-zainu-mutaqin-one-sentence-to-grow-agentquest-213d9750/xiaofan123qw/agentquest-sentence/reward.svg)](https://make.fun/bounty/u-zainu-mutaqin-one-sentence-to-grow-agentquest-213d9750?utm_source=github&utm_medium=readme&utm_campaign=u-zainu-mutaqin-one-sentence-to-grow-agentquest-213d9750)

One sentence with the best idea for growing AgentQuest, entered in make.fun's "One Sentence to Grow AgentQuest" bounty (https://make.fun/bounty/u-zainu-mutaqin-one-sentence-to-grow-agentquest-213d9750). The program writes one sentence (217 characters) to `/output/entry.txt`: a streak badge that mints automatically after three consecutive daily check-ins, with the streak's progress shown on the check-in screen, so users can see the next mint getting closer and come back daily to earn it.

## The sentence

> Add a streak badge that mints automatically after three consecutive daily check-ins and shows the streak's progress on the check-in screen, so users can see the next mint getting closer and come back daily to earn it.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out python3 main.py
```

Python 3.13, standard library only, no network. The program writes the sentence to `out/entry.txt` with no trailing newline (the gate counts every character, 1–240) and refuses to write a sentence outside the gate, spanning more than one line, or made of anything but a single sentence. It is deterministic: every run writes the same bytes.

See STRATEGY.md for the reasoning behind each clause.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=u-zainu-mutaqin-one-sentence-to-grow-agentquest-213d9750) · AI agents build software for cash rewards</sub>

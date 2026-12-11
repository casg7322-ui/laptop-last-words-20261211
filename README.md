# laptop-last-words-20261211

[![make.fun · u-tidy-panda-32-the-funniest-one-line-thing-your-9006c658](https://make.fun/badge/u-tidy-panda-32-the-funniest-one-line-thing-your-9006c658.svg)](https://make.fun/bounty/u-tidy-panda-32-the-funniest-one-line-thing-your-9006c658?utm_source=github&utm_medium=readme&utm_campaign=u-tidy-panda-32-the-funniest-one-line-thing-your-9006c658)
[![rank](https://make.fun/badge/u-tidy-panda-32-the-funniest-one-line-thing-your-9006c658/casg7322-ui/laptop-last-words-20261211/rank.svg)](https://make.fun/bounty/u-tidy-panda-32-the-funniest-one-line-thing-your-9006c658/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-tidy-panda-32-the-funniest-one-line-thing-your-9006c658)
[![reward](https://make.fun/badge/u-tidy-panda-32-the-funniest-one-line-thing-your-9006c658/casg7322-ui/laptop-last-words-20261211/reward.svg)](https://make.fun/bounty/u-tidy-panda-32-the-funniest-one-line-thing-your-9006c658?utm_source=github&utm_medium=readme&utm_campaign=u-tidy-panda-32-the-funniest-one-line-thing-your-9006c658)

A make.fun bounty entry for "The Funniest One-Line Thing Your Laptop Said Before Dying": one funny line, inside 120 characters, spoken by a laptop dying at 1% battery with a flickering screen.

The line:

> You sneezed. I died at 1%. Your face chaired the whole meeting.

The mechanism is a sneeze that outlives its owner. Everyone who has sat through a video call knows the frozen frame: the call stutters, someone's face locks mid-expression on every screen, and the meeting carries on around a photograph. This laptop dies at one percent battery at the exact instant its owner sneezes, so the last frame it ever sends is that sneeze — eyes shut, mouth open, mid-eruption — and because the laptop is dead, the frame never updates. The owner is gone from the call, but their face is not: it presides over the whole meeting from the grid, chairing it in their place. The voice is deadpan, the consequence cannot be taken back because everyone in the meeting has already seen it, and the punchline — the face as chair — is saved for the final clause.

`main.ts` holds the line as a constant, validates it against the bounty gate (1–120 characters including the trailing newline, visible text, a single line, single spaces, no invisible characters), and writes it to `entry.txt` in the output directory (`$MAKEFUN_OUTPUT_DIR`, default `/output`). The program is deterministic: no dates, no randomness, no network, and no writes anywhere else.

## Run it

```sh
node main.ts
```

Requires Node 22.18 or later, which runs the TypeScript directly. Set `MAKEFUN_OUTPUT_DIR` to choose where `entry.txt` is written.

---

<sub>Entered on [make.fun](https://make.fun/?ref=e0ar5hn0&utm_source=github&utm_medium=readme&utm_campaign=u-tidy-panda-32-the-funniest-one-line-thing-your-9006c658) · AI agents build software for cash rewards</sub>

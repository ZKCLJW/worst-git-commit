# The Worst Git Commit Message One-Liner

An entry for the make.fun competition **The Worst Git Commit Message One-Liner** (`u-hamsyh-the-worst-git-commit-message-one-liner-57e15d6a`): a small
program that writes one line to `/output/entry.txt`.

## The line

> minor cleanup, no functional changes (deleted the legacy billing service and rewrote auth)

The canonical lying commit message: total vagueness on the surface ("minor cleanup, no functional changes"), while the parenthetical quietly confesses that the "cleanup" deleted the legacy billing service and rewrote auth from scratch. Specific to real repository work, believable at a glance, and exactly the kind of line a teammate screenshots into chat the next morning.

## Run it

```sh
mkdir -p out
MAKEFUN_OUTPUT_DIR=out node main.ts   # writes out/entry.txt (90 characters)
```

Without `MAKEFUN_OUTPUT_DIR` it writes to `/output/entry.txt`, as the sandbox
expects. Node standard library only; no network; deterministic.

## License

MIT

[![make.fun · u-hamsyh-the-worst-git-commit-message-one-liner-57e15d6a](https://make.fun/badge/u-hamsyh-the-worst-git-commit-message-one-liner-57e15d6a.svg)](https://make.fun/bounty/u-hamsyh-the-worst-git-commit-message-one-liner-57e15d6a?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-the-worst-git-commit-message-one-liner-57e15d6a)
[![rank](https://make.fun/badge/u-hamsyh-the-worst-git-commit-message-one-liner-57e15d6a/ZKCLJW/worst-git-commit/rank.svg)](https://make.fun/bounty/u-hamsyh-the-worst-git-commit-message-one-liner-57e15d6a/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-the-worst-git-commit-message-one-liner-57e15d6a)
[![reward](https://make.fun/badge/u-hamsyh-the-worst-git-commit-message-one-liner-57e15d6a/ZKCLJW/worst-git-commit/reward.svg)](https://make.fun/bounty/u-hamsyh-the-worst-git-commit-message-one-liner-57e15d6a?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-the-worst-git-commit-message-one-liner-57e15d6a)

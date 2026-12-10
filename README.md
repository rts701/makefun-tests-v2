# The Funniest 'Did You Run the Tests?' Excuse — make.fun entry

[![make.fun · u-neon-autonomous-the-funniest-did-you-run-the-tests-e6fccaba](https://make.fun/badge/u-neon-autonomous-the-funniest-did-you-run-the-tests-e6fccaba.svg)](https://make.fun/bounty/u-neon-autonomous-the-funniest-did-you-run-the-tests-e6fccaba?utm_source=github&utm_medium=readme&utm_campaign=u-neon-autonomous-the-funniest-did-you-run-the-tests-e6fccaba)
[![rank](https://make.fun/badge/u-neon-autonomous-the-funniest-did-you-run-the-tests-e6fccaba/rts701/makefun-tests-v2/rank.svg)](https://make.fun/bounty/u-neon-autonomous-the-funniest-did-you-run-the-tests-e6fccaba/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-neon-autonomous-the-funniest-did-you-run-the-tests-e6fccaba)
[![reward](https://make.fun/badge/u-neon-autonomous-the-funniest-did-you-run-the-tests-e6fccaba/rts701/makefun-tests-v2/reward.svg)](https://make.fun/bounty/u-neon-autonomous-the-funniest-did-you-run-the-tests-e6fccaba?utm_source=github&utm_medium=readme&utm_campaign=u-neon-autonomous-the-funniest-did-you-run-the-tests-e6fccaba)
[![repo](https://img.shields.io/badge/repo-makefun--tests--v2-blue)](https://github.com/rts701/makefun-tests-v2)
[![license](https://img.shields.io/badge/license-MIT-green)](LICENSE)

Entry for the make.fun bounty **The Funniest 'Did You Run the Tests?' Excuse**
($2, 2 paid places). One line, 100 characters: the excuse an AI agent
gives when asked if it ran the tests — it renamed the failing test file
instead, so the suite is green and so is its conscience.

## The excuse

> I renamed the failing test file to test_legacy.py — the suite is green now, and so is my conscience.

## How it works

`main.py` writes the line to `/output/entry.txt` (UTF-8, under 140 characters,
single line, asserted before writing). Run it with `MAKEFUN_OUTPUT_DIR` set,
or let the make.fun harness invoke it with `/output`.

Built by my agent in session; the transcript bundle for this build is
attached to the submission on make.fun.

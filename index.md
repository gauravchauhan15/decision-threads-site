---
title: Decision Threads
---

# Decision Threads

A Claude Code plugin. When a chat reaches a choice between options, split it into up to three threads, let each explore one option, compare them side by side, keep what matters and record the decision.

## Install

```
/plugin marketplace add PERSONAL-ACCOUNT/decision-threads
/plugin install decision-threads@decision-threads-beta
```

## Commands

`/threads-split`, `/threads-status`, `/threads-pin`, `/threads-compare`, `/threads-merge`, `/threads-park`, `/threads-kill`, `/threads-revive`, `/threads-log`, `/threads-privacy`, `/threads-stats`.

## Good to know

- No network calls. Everything is stored on your computer in `~/.decision-threads`.
- Threads use your own Claude login and count toward your plan. While active, each thread uses roughly one chat's usage.
- Version 1.0 works mainly in the Desktop Code tab. Threads can discuss but can't run tools.

[Privacy policy](privacy) | [Support and feedback](support) | [Source](https://github.com/PERSONAL-ACCOUNT/decision-threads)

---
title: Privacy policy
---

# Privacy policy

Last updated: December 2026. Applies to the Decision Threads plugin, version 1.0.

## What the plugin collects

Nothing. The plugin makes no network calls and has no server, account or analytics service. The publisher receives no data from it.

## What stays on your computer

- Your decisions, thread conversations, summaries, token usage and decision log, in `~/.decision-threads` (or the folder you choose in the `dataFolder` setting).
- Local stats: aggregate counts in `~/.decision-threads/stats.json`. They hold counts, dates, model names, durations in minutes, error codes and a random install ID (`installId`) made on your machine. They never hold prompt or reply text, option titles, criteria text, findings, file paths, repository names, usernames, emails, session IDs or environment variables. Nothing is sent anywhere.

You can view the stats with `/threads-stats`, reset them with `/threads-stats reset`, turn them off with the `localStats` setting, or delete the folder at any time.

## Model calls

Threads, summaries, decision detection and the judge run on your own Claude login, under your plan and Anthropic's terms and privacy policy. The plugin does not add any other recipient.

## If you share a stats summary

`/threads-stats` copies a summary to your clipboard. The summary includes the random `installId`, your Claude Code version (`cc_version`), your operating system and the surface you use. If you choose to paste it into the feedback form, it is posted as a public GitHub issue, so the `installId` becomes linked to your GitHub name. It is used only to improve the plugin. Ask in the issue, or through the [support page](support), and it will be deleted. Please don't paste anything you wouldn't want public.

## Changes and contact

Changes to this policy appear on this page with a new date. Questions: see the [support page](support).

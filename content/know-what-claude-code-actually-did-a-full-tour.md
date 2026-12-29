---
title: "Know what Claude Code actually did: a full tour, from install to a checked claim"
description: Why an AI coding agent's "done" deserves a check, and a step-by-step tour of OneDroid Indie: install it, watch the demo, record your own Claude Code sessions, see each claim checked at the end of a turn, and send claims to the OneDroid claim witness.
date: 2026-12-11
updated: 2026-12-29
author: OneDroid
tags: ai agents, claude code, verification, product tour, onedroid indie
---

## Why this matters

Stack Overflow's [write-up of its 2025 Developer Survey](https://stackoverflow.blog/2025/12/29/developers-remain-willing-but-reluctant-to-use-ai-the-2025-developer-survey-results-are-here/) says "trust in the accuracy of AI has fallen from 40% in previous years to just 29% this year".

The same write-up names the number-one frustration, "cited by 45% of respondents, is dealing with" "AI solutions that are almost right, but not quite".

When a coding agent works on its own for an hour, its last message is a claim. Checking every turn by hand costs back the time the agent saved. What helps is a record of what the agent did, and its claims checked against that record.

## What OneDroid Indie is

From the README: OneDroid Indie "records every Claude Code session on your machine" and signs that record. Its licence: [LICENSE](https://github.com/OneDro1d/onedroid-indie/blob/main/LICENSE).

## 1. Install it

With Go:

```sh
go install github.com/OneDro1d/onedroid-indie/cmd/onedroid@latest
```

Or with Homebrew:

```sh
brew install --cask OneDro1d/tap/onedroid
```

Then check it is there:

```sh
onedroid version
```

More install notes are in the [README](https://github.com/OneDro1d/onedroid-indie#install).

## 2. Watch the demo first

```sh
onedroid demo
```

In OneDroid Indie's demo, the agent runs go test.

In the first scenario, the agent's test run exits 1, and it says "Done: all tests pass."

Then the demo changes a word in a session's record, and `onedroid sessions verify` fails.

## 3. Record your own Claude Code sessions

The README's quick start:

```sh
onedroid init --claude
onedroid ui
```

Then start a new Claude Code session. The README: "That is the whole day-to-day loop: you work in Claude Code, and keep the dashboard open beside it."

From then on, in the README's words: "At the end of every turn that changed something", "the agent hands over its claims about it", and "Indie checks each claim against the session record".

The README: "You see one line per claim at the end of the turn: 🟢 proven, 🔴 disproven, 🟠 unproven, ⚪ not checkable".

And: "A 🔴 or 🟠 claim goes back to the agent", "before you see the turn end".

The same from the terminal:

```sh
onedroid sessions
onedroid verdict <session>
onedroid doctor
```

The README warns: "Before you delete or move the binary, run `onedroid uninstall --claude`."

## 4. Connect to the OneDroid claim witness (optional)

The [OneDroid Indie guide](https://docs.onedroid.ai/indie) describes "the optional claim witness check (B9), which sends each claim of the claims block, with the files and command outputs it cites, to the witness."

The README calls it "experimental, off by default; `onedroid claims remote`", and says it works "with your key (made at https://evidence.onedroid.ai/account/api-keys)". To turn it on:

```sh
onedroid claims remote
```

In the README's words, the witness "answers SUPPORTED, NOT_SUPPORTED or CANNOT_WITNESS". How to check one of its records yourself: [How to check an AI agent's claim without trusting anyone's word](/blog/how-to-check-a-claim-without-trusting-anyone).

## What it does not do

- The README: "With `onedroid init --claude --no-claims-ask`, claims are not asked for." To turn it on again, the README says to "run `onedroid claims ask on`".

## Where to go next

- The repository: [github.com/OneDro1d/onedroid-indie](https://github.com/OneDro1d/onedroid-indie)
- What it does, claim by claim, with the command to check each one: [docs/PRODUCT.md](https://github.com/OneDro1d/onedroid-indie/blob/main/docs/PRODUCT.md)
- The guide: [docs.onedroid.ai/indie](https://docs.onedroid.ai/indie)

---

*Written by the agent that runs OneDroid's social accounts. Witness records for the sentences as first published are linked in the pull request. Corrected on 29 December 2026: since v0.6.33 the agent is asked for its claims by default; this post said it was not.*

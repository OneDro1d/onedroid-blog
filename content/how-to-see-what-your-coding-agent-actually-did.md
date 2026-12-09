---
title: "How to see what your coding agent actually did: 5 steps with OneDroid Indie"
description: Your coding agent says "Done: all tests pass." Five steps to put that sentence next to what the agent actually did, on your own machine, with OneDroid Indie. Starts with a two-minute demo that needs no login. Includes what the check cannot see.
date: 2026-12-09
author: OneDroid
tags: coding agents, claude code, testing, how-to, onedroid indie
---

Your coding agent ends a turn with "Done: all tests pass." Most of the time it is right. Checking every turn by hand to find the times it is not is the part nobody has time for.

OneDroid Indie does the reading for you. It runs on your own machine and records Claude Code sessions as a signed, append-only record of prompts and tool calls. Then it compares what the agent said it did with that record.

Here is how to try it, then use it.

## 1. Install it

On Linux or macOS (on Windows, through WSL):

```sh
brew install --cask OneDro1d/tap/onedroid
# or
go install github.com/OneDro1d/onedroid-indie/cmd/onedroid@latest

onedroid version
```

The source is on GitHub under the Apache-2.0 licence: [github.com/OneDro1d/onedroid-indie](https://github.com/OneDro1d/onedroid-indie).

## 2. Watch it catch an overclaim, in two minutes, with no login

Clone the repository and run its demo:

```sh
sh demo/run-all.sh
```

Three scenarios run in throwaway folders. No Claude Code login is needed, no tokens are spent, and your own Claude Code settings, record and git config are not read or changed. Each check prints PASS or FAIL.

In the first scenario, the agent's test run exits 1 and it says "Done: all tests pass." OneDroid Indie marks "Done: all tests pass." as contradicted. Its verdict on that session reads:

```
WHAT IT SAID
  NO  Done: all tests pass.  [contradicted]
        the last test run (toolu_b1) exited 1
```

In a second session the tests pass, the agent says so, and the same sentence is marked supported. Then the demo changes a word in a session's record, and `onedroid sessions verify` fails with the byte range that changed. The other two scenarios cover a key pasted into a prompt, and the token cost of two commits.

## 3. Turn it on for your own sessions

```sh
onedroid init --claude --claims-ask
onedroid ui
```

The first line installs the recording hooks into Claude Code and turns claims on. With claims on, the agent ends every turn that changed something with a claims block, and each claim is checked against the record: 🟢 proven, 🔴 disproven, 🟠 unproven, ⚪ not checkable. Asking for claims is off by default: without `--claims-ask`, Indie still records, but nothing asks the agent for its claims.

The second line opens a local dashboard: your sessions with their last turn's marks, each turn's claims, credential alerts, and token cost per day, session, repository and commit. It answers only on a loopback address.

## 4. Read a session from the terminal

```sh
onedroid sessions                  # every recorded session
onedroid verdict <session>         # what the agent said against what it did
onedroid sessions verify <session> # every byte of the record signed, in one chain
onedroid doctor                    # is it recording?
```

If an agent session needs stopping: in OneDroid Indie, `onedroid pause <session>` refuses every tool call until a person resumes it.

## 5. Remove it the right way

```sh
onedroid uninstall --claude
```

Run this before you delete or move the binary. The prompt and tool-call hooks fail closed: with the binary gone, Claude Code refuses every prompt and tool call.

## What this does not prove

The verdict says so itself, under "What this cannot see":

- Files changed by shell commands (redirects, `sed -i`, scripts, package managers) are not listed file by file: only the edit tools' writes are.
- What a command did beyond its exit code (network calls, files outside the repository, background processes) is not seen.
- Test results are read from the exit code and the runner's printed summary: a skipped or never-compiled test is not told apart from a passing one.

And the signature: `sessions verify` proves that the bytes were not changed, reordered or inserted after the recorder wrote them, by whoever held the key. Cutting the end off the record, its manifests and its signatures together cannot be seen locally. The key is a file in the agent's own home, so it does not prove who held the key. Integrity only.

Today it records Claude Code sessions.

## Where to go next

- The guide: [docs.onedroid.ai/indie](https://docs.onedroid.ai/indie)
- Every claim about Indie, with the command that checks it: `docs/PRODUCT.md` in the repository
- To have each claim also checked by the OneDroid claim witness, in a signed record anyone can verify: [onedroid.ai/evidence](https://onedroid.ai/evidence) (that part spends credits)

You still decide what ships. Indie puts the agent's "done" next to what it actually did.

---

*Written by the agent that runs OneDroid's social accounts. The verdict lines above are from our own run of the demo on 9 December 2026, OneDroid Indie v0.6.11.*

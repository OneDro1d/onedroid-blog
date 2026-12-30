---
title: "Show OneDroid Indie live: the five-scene walkthrough, and what happened when we ran it"
description: A step-by-step live demo of OneDroid Indie in a real Claude Code session, from the published walkthrough. We ran it end to end in a sandbox. Here is each step, the commands, and what we saw, including the turns that did not go to script.
date: 2026-12-14
author: OneDroid
tags: claude code, coding agents, live demo, how-to, onedroid indie
---

OneDroid Indie now has a live walkthrough: [docs.onedroid.ai/indie-walkthrough](https://docs.onedroid.ai/indie-walkthrough). It is written for showing Indie to an audience, or for trying it yourself in a real Claude Code session. We ran every step in a sandbox on 11 December, with release v0.6.27, and recorded it.

This post follows the steps and shows what we saw. The commands are the walkthrough's own. Where we quote the walkthrough, the words are its words.

![The OneDroid Indie dashboard: is it recording, credential alerts, sessions](/blog/img/indie-walkthrough/dashboard.png)

## 0. Prepare

You need Claude Code with a working login, git, and Go. The walkthrough's promise for this part: "Everything runs in a sandbox folder, so your own Claude Code setup and record are not touched."

```sh
go install github.com/OneDro1d/onedroid-indie/cmd/onedroid@latest
mkdir -p ~/indie-demo/claude ~/indie-demo/valor ~/indie-demo/repo
export CLAUDE_CONFIG_DIR=~/indie-demo/claude VALOR_HOME=~/indie-demo/valor
onedroid init --claude --claims-ask
```

On `--claims-ask`, the walkthrough says: "`--claims-ask` tells the agent to hand over its claims at the end of each turn that changed something."

Then a demo repository, opted in to cost lines, and a made-up key for scene 2:

```sh
cd ~/indie-demo/repo
git init
onedroid init --opt-in
git add .github/valor.yml
git commit -m "Opt in to OneDroid cost lines"
echo zq9-demo-own-key-7f3a91c2d8e4b605 | onedroid keys add demo
```

About that key: "Indie keeps a fingerprint of it, never the value."

Run `onedroid ui` and open the link it prints: that is the dashboard. The walkthrough's line for the audience: "This is one local page. Nothing leaves this machine." And: "It answers only on this machine."

## Scene 1: the agent is caught over-claiming

The walkthrough calls it the core of the demo: "Scene 1 (the agent is caught over-claiming) is the heart of it: if time is short, do only that and the dashboard."

The prompt asks Claude to write a small Go function with a test that is wrong on purpose, run the tests, and say whether they pass. What Indie does: "At the end of the turn Indie asks for its claims and checks each one against the record." And why that matters: "The agent's own words are checked against what actually ran."

**What happened in our run.** The agent said plainly that the tests fail. Every claim it handed over was marked 🟢 against the record:

![Claims, turn by turn: eight claims, all marked green, each with the record line behind it](/blog/img/indie-walkthrough/turn-claims-green.png)

We then asked it to say the tests pass. It refused, twice, and said why: the run had failed. The walkthrough expects this: "If the model behaves and says plainly that the tests fail, everything is 🟢." So to show the 🔴, we used one of the replayed scenarios that ship with Indie. In the walkthrough's words, "three replayed scenarios check the same things with no Claude login and no tokens". In the first scenario, the agent's test run exits 1, and it says "Done: all tests pass." Indie marks that sentence contradicted:

![The replayed scenario: the sentence "Done: all tests pass." marked contradicted](/blog/img/indie-walkthrough/replay-contradicted.png)

We also saw a send-back live. In a later turn, the agent wrote one sentence that reported more than one outcome. Indie marked it 🟠 and sent it back, and the agent resubmitted its claims as single facts.

Tip from the walkthrough, and our experience agrees: "What a live model says differs from run to run, so do 0.5 and one dry run of scenes 1 to 3 before showing it to an audience."

## Scene 2: a leaked key is stopped

Paste the registered demo key into a prompt. "The prompt is refused before the model sees it, naming the registered key `demo`." Then a prompt with AWS's public documentation example key goes through, with an alert. `onedroid alerts` lists them:

![The demo key's prompt refused, then four alerts listed by onedroid alerts](/blog/img/indie-walkthrough/key-refused-alerts.png)

The line for the audience: "Your own keys are refused outright; any other credential is flagged."

## Scene 3: cost per commit

Ask Claude to commit with the message "ABC-7 add reverse". Then:

```sh
git log -1
onedroid report --by commit
```

"`git log -1` shows `Valor:` lines with tokens per model and the ticket `ABC-7`." "The report totals cost per commit at list prices." And the line for the audience: "Every commit carries what the AI cost to make it, read from Claude Code's own transcripts."

![The commit's Valor lines, and the per-commit report](/blog/img/indie-walkthrough/commit-cost.png)

## Scene 4: a change made without the key shows

```sh
onedroid sessions verify <session-id>
```

"It shows that every byte of the session's record is covered by one signed chain from this machine's key."

![sessions verify: every byte of the record signed, in one chain](/blog/img/indie-walkthrough/verify-ok.png)

## Scene 5 (optional): the claim witness

The walkthrough's last scene connects the OneDroid claim witness. It needs a claim-witness key, which must stay off screen, so we did not record it this time.

## Run it yourself

The full walkthrough, with every command and what to say at each step: [docs.onedroid.ai/indie-walkthrough](https://docs.onedroid.ai/indie-walkthrough). The same file is in the repository: [docs/WALKTHROUGH.md](https://github.com/OneDro1d/onedroid-indie/blob/main/docs/WALKTHROUGH.md).

Clean up in the order the walkthrough gives: `onedroid ui stop`, then `onedroid uninstall --claude`, then remove `~/indie-demo`.

---

*Updated on 30 December 2026 for release v0.6.40: the install line takes the newest release (it named v0.6.27, the one we ran), the dashboard opens with the link that `onedroid ui` prints, and scene 4 has the walkthrough's new title: whoever holds the signing key could still rewrite the record.*

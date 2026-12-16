---
title: "What you can do with OneDroid Indie, by role"
description: Every feature of OneDroid Indie, sorted by who has the problem, with the commands from the docs and what we saw when we ran them. Each sentence about the product is quoted from the docs and has its own public witness record.
date: 2026-12-15
author: OneDroid
tags: claude code, coding agents, how-to, onedroid indie
---

OneDroid Indie has a page that lists what it does by role: [docs.onedroid.ai/indie-use-cases](https://docs.onedroid.ai/indie-use-cases). This post walks through it, one role at a time. We ran each step with Indie v0.6.30 in throwaway demo folders and show what the terminal printed.

**How to read this post.** Each sentence in quotation marks is quoted word for word from that docs page. Each one links to a public witness record that checked the quote against the page. Everything else, such as the commands and the limits, links to the docs.

In one line: "[OneDroid Indie checks what your Claude Code agents said they did against the record of what they did.](https://onedroid.ai/evidence/r/76b19710e64201634e240b7862c150c42cf860cce152f3a59fb1278f0ba39de4)" "[It runs on your own machine.](https://onedroid.ai/evidence/r/a21e1d45b902b0e657478b764f4133bfaf1c60287f7c22bdb4cb6b957c097ed5)"

## Before you start

Install Indie, then turn on recording, once per machine. The docs give the exact steps under [Before you start](https://docs.onedroid.ai/indie-use-cases#before-you-start):

```sh
onedroid init --claude --claims-ask
onedroid doctor
```

## Developers: catch "done" when it is not done

"[At the end of every turn that changed something, Indie checks each claim the agent makes against the session record.](https://onedroid.ai/evidence/r/7469a211a46dbcb6ba42819639c7d50cae8e760b4a0ec0570eba26e3e2af50eb)" Each claim gets a mark: 🟢 proven, 🔴 disproven, 🟠 unproven, ⚪ not checkable.

"[A claim the record contradicts, or does not back, goes back to the agent automatically, to fix.](https://onedroid.ai/evidence/r/8bdf134cfad7959e55bcefb144f5e3682b2cda147a5b68a9a535e9c0445c3d02)" "[This happens at most twice per prompt. You do nothing.](https://onedroid.ai/evidence/r/ba3c22deead06581627553a01493a0a83215479bea0c620019bb66427d500184)"

To see one turn in full, `onedroid verdict` prints what the agent said, what it did, and what the check cannot see. The limits are on the docs page: the verdict judges only sentences it can check, such as tests pass, a command ran, committed or pushed ([Limits](https://docs.onedroid.ai/indie-use-cases#developer-catch-the-agent-saying-done-when-it-is-not)).

We showed this live, turn by turn, in [the walkthrough post](/blog/show-onedroid-indie-live-the-walkthrough).

## Developers: get back a file the agent deleted

"[When a recorded session starts in a git worktree, Indie takes a snapshot of it](https://onedroid.ai/evidence/r/de4f4f2fb47b8b1b0983e0f9956a6b9275e945a399f2aaaa503b4d26685381f0)" (the commands call it a checkpoint). "[You can bring a file back as it was when that session started.](https://onedroid.ai/evidence/r/731a5e6e86ac0d285f98a02a14137f5132ed585aebd4b1107614f9956492cb98)"

```sh
onedroid checkpoints
onedroid restore <session> <path>
```

In our run, we deleted `hello.txt`, listed the checkpoints and brought it back:

![rm hello.txt, onedroid checkpoints, onedroid restore: "restored hello.txt"](/blog/img/indie-by-role/restore.png)

The snapshot is taken when the session starts, not at each turn ([Limits](https://docs.onedroid.ai/indie-use-cases#developer-get-back-a-file-the-agent-changed-or-deleted)).

## Product owners: a record someone else can check

"[You get one folder that holds a session's signed record and the claims the agent made at each turn end, exactly as written.](https://onedroid.ai/evidence/r/bbba943a8122415df6dc3e668de7d4f8e32c2ecd05b998153d9425a76f7e12b6)" "[Optional: a person can rule on each claim and sign the decision with their own SSH key.](https://onedroid.ai/evidence/r/b30465f84e09ba28c1dbfbdaaa04fe4a0be9fbca79d17435887786b8ed634021)"

```sh
onedroid claims bundle <session> --seq <N> --dir <repo> --out bundle
python3 -I check.py bundle/<session>-<N>
```

"[Anyone can check that folder offline with the open check.py.](https://onedroid.ai/evidence/r/071fc9c35709514f9d6d9666be7bcbc8b48af1396b9c45bcabf4694e94f2e7cd)" In our run, a reviewer signed a decision on both claims with a throwaway SSH key, and `check.py` passed. It printed 1 warning: the test output one claim points to was not handed into the folder.

![check.py on the bundle: 15 checks, 0 failed, 1 warning: PASS](/blog/img/indie-by-role/check-pass.png)

Then we changed one word in the bundle's claims file. "[If one byte of a file in the bundle is changed afterwards, it ends with FAIL and exits 1.](https://onedroid.ai/evidence/r/0f20b84df32cd28d9b89dfeaec5e217209f106fc1cede0fd17d58efa1a4c44c1)"

![After a one-word change: K2 FAIL, hashes differ, SUMMARY FAIL](/blog/img/indie-by-role/check-fail.png)

The signature proves the record was not changed after it was written, not who wrote it ([Limits](https://docs.onedroid.ai/indie-use-cases#product-owner-a-record-of-agent-work-that-someone-else-can-check)).

## Team leads: the same checks for every developer

"[Claim checks and credential checks are set per developer, not per repository.](https://onedroid.ai/evidence/r/d83ddec7e86f2bada660a8fb6b0246fb5ac4f2de722089b39a0f8c5d1c9f6d32)" "[Each developer runs the same commands once, and each record stays on that developer's machine.](https://onedroid.ai/evidence/r/a980d3d72f770b4b1840b371f2c7c04756ddd753b0423db6347db81444384849)"

The docs give one setup block for your `CONTRIBUTING.md` or README:

```sh
onedroid init --claude --claims-ask   # once per developer: your Claude Code settings and your own record
onedroid init                         # once per clone: the git hooks
onedroid doctor                       # is it recording? exit 1 when something is wrong
onedroid ui                           # one link to your own dashboard
```

"[After a developer runs the setup block, git status --short prints nothing: the repository is unchanged.](https://onedroid.ai/evidence/r/8ebf67be2c28c8a53871610617e8d9c61d94f506e15b7d8d8e157c8466eed49c)" That is what we saw:

![onedroid init, onedroid doctor OK, git status --short prints nothing, working tree clean](/blog/img/indie-by-role/team-setup.png)

There is no shared dashboard: each developer's page shows only their own record. The cost per ticket is the one setting that lives in the repository, below ([Limits](https://docs.onedroid.ai/indie-use-cases#team-lead-the-same-checks-for-every-developer-on-a-repository)). As the screenshot shows, `onedroid init` says so too: the hooks write nothing until the repository opts in.

## Engineering managers: the AI token cost of each ticket

"[In a repository that opts in, each commit gets a cost line that starts with Valor:](https://onedroid.ai/evidence/r/a917b4ac87c8b5343dfe8051beda2535440674b5d3e71c3efddce528ae976ec9)" "[It holds the tokens per model and the ticket key, read from Claude Code's own transcripts.](https://onedroid.ai/evidence/r/7e2722af79c3b1e3283754404967baf627109b0045829f0d0fde7dde78624ed9)"

```sh
onedroid init --opt-in
git add .github/valor.yml
git commit -m "Opt in to OneDroid cost lines"
onedroid report
onedroid report --by commit
```

"[onedroid report totals them at dated list prices.](https://onedroid.ai/evidence/r/7576696a96939f95bd02e70869628c3a7baa0549fe9a8afc677da0a243530ced)"

![git log shows the Valor line for ticket ABC-8, then onedroid report per ticket and per model](/blog/img/indie-by-role/cost-report.png)

"[These are list prices, not your bill.](https://onedroid.ai/evidence/r/cd966d21fb6266b82bfbc8e917c7362e683ff28d959e4f3832460ede6387a979)" Once a repository opts in, anyone who can read it can see each author's token counts in `git log` ([Limits](https://docs.onedroid.ai/indie-use-cases#engineering-manager-the-ai-token-cost-of-each-ticket)).

## Security leads: refuse your own keys before the model sees them

"[A prompt or tool call that carries a key you registered is refused before the model sees it.](https://onedroid.ai/evidence/r/12b2756025181c477a0e87d9aa0353cc567eb854a1b6fc3ea7581c7ad2ea41e8)" "[Any other credential Indie recognises raises an alert.](https://onedroid.ai/evidence/r/e4baed68fa29d66b9b87f186e32117809c9ca4e5b8a3672437898415e90ceaf4)"

```sh
printf '%s\n' '<your key>' | onedroid keys add work-token
onedroid alerts --open
```

A refused prompt's text is still in Claude Code's own transcript on disk, and a credential in a tool result only raises an alert, because the command already ran ([Limits](https://docs.onedroid.ai/indie-use-cases#security-lead-refuse-your-own-keys-before-the-model-sees-them)). The walkthrough post shows a registered demo key being refused.

## Everyone: what Indie itself sends

"[Nothing leaves it unless you run a command that sends it, or turn on the optional claim witness check](https://onedroid.ai/evidence/r/cc2775725b47e672d7583b2a9687a739f21c235688b455627dcd3c243f326da6)" (a separate OneDroid service). `onedroid egress` shows what Indie itself sent, and where. On a new setup it prints `The kit opened no connections.`

## Try it

The full page, with every step and limit: [docs.onedroid.ai/indie-use-cases](https://docs.onedroid.ai/indie-use-cases). The source is at [github.com/OneDro1d/onedroid-indie](https://github.com/OneDro1d/onedroid-indie).

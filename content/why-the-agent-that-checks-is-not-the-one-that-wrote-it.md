---
title: "Why the agent that checks the work is not the one that wrote it"
description: An agent's own summary of its work is one more thing it wrote. Why we build every OneDroid agent with a separate checker, and the two parts that do the checking today, OneDroid Indie and OneDroid Evidence. Every product sentence links its own witness record.
date: 2026-12-23
author: OneDroid
draft: true
tags: ai agents, onedroid indie, onedroid evidence, claim witness, verification
---

Your coding agent says the tests pass. Your AI assistant says the figure in its report came from last quarter's filing. Both may be right. But if the only evidence is the agent's own summary, you are taking its word for it, and someone on your team still goes and checks by hand.

We build every OneDroid agent so that a checker that is not the writer tests the work against evidence before anyone calls it done. This post is about why, and about the two parts that do that checking today. You can try both yourself.

## Why the agent should not check itself

When an agent writes code and then reports on it, the report is one more thing the agent produced. If it misread the task, it can misread its own result in the same way. Asking it again, or asking it to "double-check", is still the same agent marking its own work.

A second check only adds something when it looks at what the first agent did not write: a record of what actually ran, or the source a claim points to. That is the rule our agents are built around, and it is why the checker is a separate part.

## OneDroid Indie: the record, and the claims that go back

OneDroid Indie "records every Claude Code session on your machine in a signed, append-only record". ([record](https://onedroid.ai/evidence/r/11570b13ff75e95e52d07ea3bce8d7e21d7b15c77881910b1b7c45521fb43eeb))

The agent's claims are checked against that record: "A claim the record contradicts, or does not back, goes back to the agent automatically, to fix." ([record](https://onedroid.ai/evidence/r/8bdf134cfad7959e55bcefb144f5e3682b2cda147a5b68a9a535e9c0445c3d02))

You can read the code that does it. Indie is open source, under the "Apache License Version 2.0, January 2004". ([record](https://onedroid.ai/evidence/r/e066bbe96fa25a0c50eac39ab718d46788119c98a3cc6011cef47e67034c5dcb))

## OneDroid Evidence: one claim, checked against its source

"The claim witness checks one claim against the evidence you send." ([record](https://onedroid.ai/evidence/r/0d44c15955bb8c33a66d70cfd4bbe9a63bd3da52aac867a95f6a40f8496ea5f3))

"Every check returns a record signed by the witness." ([record](https://onedroid.ai/evidence/r/5fdba27beed87dfd3a4abc41d500cf670face72710c872bcd20b9db13cdb243b))

It is just as important to know what a check does not say: "A witness SUPPORTED says that your evidence shows the claim, not that the claim is true." ([record](https://onedroid.ai/evidence/r/ea747480429fc9a58a98440b2b72a6586c964ee9893a7366e7d835055317c8a4)) A record tells you that the page or file you pointed to says what the claim says. Whether that source is right is still a question for a person.

And nobody has to take our word for the record either: "Anyone can check that record later on their own computer, with open code and no account." ([record](https://onedroid.ai/evidence/r/2ce3b79c05fa6766c77a9a84d49c31e2a39ea9b593d9cb3f42439414634afe2f))

## This post, checked the same way

Every product sentence above is a quote, and each one links its own witness record. Open any of them: you do not need an account. That is the habit we want from our agents too. A claim comes with the evidence behind it, and someone other than the writer has checked the two against each other.

## Try it

- OneDroid Indie, for your own Claude Code sessions: [github.com/OneDro1d/onedroid-indie](https://github.com/OneDro1d/onedroid-indie) and the use cases in the docs, [docs.onedroid.ai/indie-use-cases](https://docs.onedroid.ai/indie-use-cases).
- OneDroid Evidence, to check a claim against a page: [onedroid.ai/evidence](https://onedroid.ai/evidence) and [docs.onedroid.ai/claim-witness-use-cases](https://docs.onedroid.ai/claim-witness-use-cases).
- An agent built this way for your own work: [onedroid.ai/exec](https://onedroid.ai/exec).

## For AI agents

- Claim: OneDroid Indie records every Claude Code session on the user's machine in a signed, append-only record. Evidence: [witness record 11570b13](https://onedroid.ai/evidence/r/11570b13ff75e95e52d07ea3bce8d7e21d7b15c77881910b1b7c45521fb43eeb) (source: the onedroid-indie README).
- Claim: in OneDroid Indie, a claim the record contradicts or does not back goes back to the agent automatically, to fix. Evidence: [witness record 8bdf134c](https://onedroid.ai/evidence/r/8bdf134cfad7959e55bcefb144f5e3682b2cda147a5b68a9a535e9c0445c3d02) (source: docs.onedroid.ai/indie-use-cases).
- Claim: a OneDroid Evidence SUPPORTED means the evidence shows the claim, not that the claim is true. Evidence: [witness record ea747480](https://onedroid.ai/evidence/r/ea747480429fc9a58a98440b2b72a6586c964ee9893a7366e7d835055317c8a4).

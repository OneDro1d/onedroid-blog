---
title: "What you can do with OneDroid Evidence, by role"
description: Every use of the OneDroid Evidence claim witness, sorted by who has the problem, with the steps from the docs and real public records to look at. Each sentence about the product is quoted from the docs and has its own public witness record.
date: 2026-12-16
author: OneDroid
tags: ai agents, verification, how-to, onedroid evidence
---

OneDroid Evidence has a page that lists what its claim witness does, by role: [docs.onedroid.ai/claim-witness-use-cases](https://docs.onedroid.ai/claim-witness-use-cases). This post walks through it, one role at a time, with public records you can open yourself.

**How to read this post.** Each sentence in quotation marks is quoted word for word from that docs page. Each one links to a public witness record that checked the quote against the page. Everything else, such as the steps, the costs and the limits, links to the docs.

In one line: "[The claim witness checks one claim against the evidence you send.](https://onedroid.ai/evidence/r/0d44c15955bb8c33a66d70cfd4bbe9a63bd3da52aac867a95f6a40f8496ea5f3)" It gives back a signed record that says `SUPPORTED`, `NOT_SUPPORTED` or `CANNOT_WITNESS`. "[Anyone can check that record later on their own computer, with open code and no account.](https://onedroid.ai/evidence/r/2ce3b79c05fa6766c77a9a84d49c31e2a39ea9b593d9cb3f42439414634afe2f)"

Every case except checking a record needs an account, credits and an API key ([What you need](https://docs.onedroid.ai/claim-witness-use-cases#start-from-your-problem)).

## Developers: check a test claim before you believe it

"[It reads the test log you send and decides, with no AI model, whether the log shows at least one test and no failures.](https://onedroid.ai/evidence/r/b8aaaefa43e183203360fac05b5ac7933221eabbb4deca081fa1cb16b6c94d24)" "[A failing log gets NOT_SUPPORTED, with the names of the failing tests when the log lists them.](https://onedroid.ai/evidence/r/44b47ee9e5892ed16409f1f969c0ef81bd1a63c0cbbbe14a08d85932e7d0034d)"

Here is a public `tests.pass` record of a Go test log: [289 tests, 289 passed](https://onedroid.ai/evidence/r/ca92f17700c582a1c8ba02c7027d7f08b00b0ce4071ed69a3864c8dc21d4c2c4).

![A tests.pass record: Supported, 289 tests, 289 passed, and what this does not prove: the log's origin was not verified](/blog/img/evidence-by-role/tests-pass-record.png)

The witness reads the bytes it is sent: a log the agent made up is read like a real one. The record says so in its own words: "The log's origin was not verified." With Claude Code, OneDroid Indie can send each test claim at every turn end ([Developer case](https://docs.onedroid.ai/claim-witness-use-cases#developer-check-a-test-claim-before-you-believe-it)).

## Product owners: a signed record of what each agent claimed

"[Every check returns a record signed by the witness.](https://onedroid.ai/evidence/r/5fdba27beed87dfd3a4abc41d500cf670face72710c872bcd20b9db13cdb243b)" "[Records are sealed in batches about once an hour: the batch's hash goes on Base, a public chain, so the time can be read from the chain.](https://onedroid.ai/evidence/r/326fe4fbdc802d3cedc56a8e322b228cda1f143d5cf7261d97708072571146c1)" "[Every later action (keep, share, delete) gets its own signed receipt.](https://onedroid.ai/evidence/r/9c23b0377d6a5d8fe12b9cc2890410fac2caaec995c29f342fae11e55831083a)"

The bottom of every record page shows its seal and its actions. This one is anchored on Base:

![A record's box: Supported, method compute.figure, sealed on a public chain, seal anchored, base landed, then Actions](/blog/img/evidence-by-role/figure-record-seal.png)

One API key per workflow, each with its own spend limit, and an optional agent key that names the agent in the record: the steps are under [Product owner](https://docs.onedroid.ai/claim-witness-use-cases#product-owner-a-signed-record-of-what-each-agent-claimed). The record proves what was sent and what the method found, at that time. It cannot prove that the evidence is genuine.

## Knowledge workers: check an AI report against its sources

You, or your agent, send one check per sentence, with the source it rests on. "[Quotes are matched word for word, with no model.](https://onedroid.ai/evidence/r/ea8f631ce445bd95e90d295a9ed399ecc72bccbb964e02242eaadb59826f64e2)" "[Figures are recomputed from the table, with no model.](https://onedroid.ai/evidence/r/766ca52ba7b292a1fa0871bc8f2f5bccc8bc3a80fe3345d617b28bd3b0c6ed25)" "[Other sentences are read by language models.](https://onedroid.ai/evidence/r/54eaeaaaf20403e7c531a378b748f99a9b9891497f418f1bee3fd91e9ce336c5)" "[You get one signed answer per sentence.](https://onedroid.ai/evidence/r/e283075527ff57292ecfe2e4d59066384c7cc89065c4b0a55faf838e511f637e)"

Two public records to look at:

- A quote checked against our own walkthrough file: [quote.in-source record](https://onedroid.ai/evidence/r/76e4a410090da43905a891253e3ffc539e58e9629715a04576d38b2201271e99).
- A figure recomputed from a Eurostat table: the 27 member-state rows for 1 January 2024 sum to the published EU total, 450,054,483 ([compute.figure record](https://onedroid.ai/evidence/r/b134198cc24a8ee80556d06d2842e1414ab1445c8504c45d085eea94a3f0216e)). It proves the rows add up to the stated total, not that the numbers are right.

![A quote.in-source record: the passage the claim names, found in the file, and Supported](/blog/img/evidence-by-role/quote-record.png)

`SUPPORTED` means the source you sent backs the sentence, not that the source is right ([Knowledge worker](https://docs.onedroid.ai/claim-witness-use-cases#knowledge-worker-check-an-ai-report-against-its-sources)).

## Content managers: write so agents can check you

"[onedroid audit, from OneDroid Indie, reads a public page, lists the claims it makes, looks for published evidence for the most important ones, and has the claim witness judge each one.](https://onedroid.ai/evidence/r/b14210225fcd7dd9a733dc88a0459f566f4b5c060f691a543b9e0a71036fb71a)" "[Its report shows the claims with no published evidence, which you then fix.](https://onedroid.ai/evidence/r/6d23c81b30c51ff568c2461075c5abc59ef86fd0628daff4790729642329a70a)"

```sh
onedroid audit https://www.example.com/pricing --questions questions.txt
```

It prints the least the run can cost before anything is sent. We ran it on our own Indie README in the [Evidence walkthrough](https://docs.onedroid.ai/claim-witness-use-cases#content-manager-write-so-agents-can-check-you).

"[A public witness record has its own page that agents can read as HTML, markdown or JSON, and check offline.](https://onedroid.ai/evidence/r/c7cfdea00bd453699a06f792a939ec1d97e8f329fb5bdd1d9965afd5ba65154a)" "[You can link it next to the claim.](https://onedroid.ai/evidence/r/7ed636c5642350331583ec3f624da5239391bd0e37425a0f910588d35e716845)" That is what our own company page does: [onedroid.ai/evidence/onedroid.ai](https://onedroid.ai/evidence/onedroid.ai).

![The OneDroid company page: its public claims, and the evidence behind them](/blog/img/evidence-by-role/company-page.png)

The docs list the writing rules that follow from what the audit does, such as backing a claim with something other than the claim, and keeping facts apart from opinions ([Write so agents can check you](https://docs.onedroid.ai/claim-witness-use-cases#content-manager-write-so-agents-can-check-you)).

## Anyone with a record: check it yourself

"[Reading public records is free and needs no login.](https://onedroid.ai/evidence/r/d019ac7898554d79591f79d2b13ca9ed8bd79cd47f6ff6fe40833bc0544a8549)" "[A short Python program, verify.py, checks it on your computer.](https://onedroid.ai/evidence/r/0f9eba2e29bc69d7a2bf8e7672a114ac18d5e50c0749cef496e76a70f7f27578)"

```bash
curl -fsSLo bundle.tar https://evidence.onedroid.ai/api/witness/records/<record_id>/bundle
git clone https://github.com/OneDro1d/onedroid-witness
git -C onedroid-witness checkout 86559bbc7c04a2c0d1cb7352d60d5e7f112d8955
mkdir bundle
tar -xf bundle.tar -C bundle
python3 onedroid-witness/claim_witness/verify.py --bundle bundle \
  --trust onedroid-witness/trust/witness-onedroid-key-list-seq4.json
```

Each check prints `PASS`, `FAIL` or `SKIP` with its name, and the last line is `RESULT: PASS` or `RESULT: FAIL`. `--trust` pins the witness's key list to the copy published on GitHub. Without it, the verifier uses the list inside the bundle, which a forged bundle could replace with its own, so a pass then ends with `RESULT: PASS (key list not pinned)`. The [verify page](https://onedroid.ai/evidence/verify) explains each step.

Without the evidence bytes the verifier cannot re-run the method (`SKIP method-rerun`), but it still checks the signature, the ids and the seal ([Check it yourself](https://docs.onedroid.ai/claim-witness-use-cases#anyone-with-a-witness-record-check-it-yourself-offline)).

## What a SUPPORTED does not mean

"[A witness SUPPORTED says that your evidence shows the claim, not that the claim is true.](https://onedroid.ai/evidence/r/ea747480429fc9a58a98440b2b72a6586c964ee9893a7366e7d835055317c8a4)"

## Try it

The full page, with every step, cost and limit: [docs.onedroid.ai/claim-witness-use-cases](https://docs.onedroid.ai/claim-witness-use-cases). All public records: [onedroid.ai/evidence/records](https://onedroid.ai/evidence/records).

---
title: "What you can do with OneDroid Evidence, by role"
description: Every use of the OneDroid Evidence claim witness, sorted by who has the problem, with the steps from the docs and real public records to look at. Each sentence about the product is quoted from the docs and has its own public witness record.
date: 2026-12-16
author: OneDroid
tags: ai agents, verification, how-to, onedroid evidence
---

OneDroid Evidence has a page that lists what its claim witness does, by role: [docs.onedroid.ai/claim-witness-use-cases](https://docs.onedroid.ai/claim-witness-use-cases). This post walks through it, one role at a time, with public records you can open yourself.

**How to read this post.** Each sentence in quotation marks is quoted word for word from that docs page. Each one links to a public witness record that checked the quote against the page. Everything else, such as the steps, the costs and the limits, links to the docs.

In one line: "[The claim witness checks one claim against the evidence you send.]({V01})" It gives back a signed record that says `SUPPORTED`, `NOT_SUPPORTED` or `CANNOT_WITNESS`. "[Anyone can check that record later on their own computer, with open code and no account.]({V02})"

Every case except checking a record needs an account, credits and an API key ([What you need](https://docs.onedroid.ai/claim-witness-use-cases#start-from-your-problem)).

## Developers: check a test claim before you believe it

"[It reads the test log you send and decides, with no AI model, whether the log shows at least one test and no failures.]({V03})" "[A failing log gets NOT_SUPPORTED, with the names of the failing tests when the log lists them.]({V04})"

Here is a public `tests.pass` record of a Go test log: [289 tests, 289 passed](https://onedroid.ai/evidence/r/ca92f17700c582a1c8ba02c7027d7f08b00b0ce4071ed69a3864c8dc21d4c2c4).

![A tests.pass record: Supported, 289 tests, 289 passed, and what this does not prove: the log's origin was not verified](/blog/img/evidence-by-role/tests-pass-record.png)

The witness reads the bytes it is sent: a log the agent made up is read like a real one. The record says so in its own words: "The log's origin was not verified." With Claude Code, OneDroid Indie can send each test claim at every turn end ([Developer case](https://docs.onedroid.ai/claim-witness-use-cases#developer-check-a-test-claim-before-you-believe-it)).

## Product owners: a signed record of what each agent claimed

"[Every check returns a record signed by the witness.]({V05})" "[Records are sealed in batches about once an hour: the batch's hash goes on Base, a public chain, so the time can be read from the chain.]({V06})" "[Every later action (keep, share, delete) gets its own signed receipt.]({V07})"

The bottom of every record page shows its seal and its actions. This one is anchored on Base:

![A record's box: Supported, method compute.figure, sealed on a public chain, seal anchored, base landed, then Actions](/blog/img/evidence-by-role/figure-record-seal.png)

One API key per workflow, each with its own spend limit, and an optional agent key that names the agent in the record: the steps are under [Product owner](https://docs.onedroid.ai/claim-witness-use-cases#product-owner-a-signed-record-of-what-each-agent-claimed). The record proves what was sent and what the method found, at that time. It cannot prove that the evidence is genuine.

## Knowledge workers: check an AI report against its sources

You, or your agent, send one check per sentence, with the source it rests on. "[Quotes are matched word for word, with no model.]({V08})" "[Figures are recomputed from the table, with no model.]({V09})" "[Other sentences are read by language models.]({V10})" "[You get one signed answer per sentence.]({V11})"

Two public records to look at:

- A quote checked against our own walkthrough file: [quote.in-source record](https://onedroid.ai/evidence/r/76e4a410090da43905a891253e3ffc539e58e9629715a04576d38b2201271e99).
- A figure recomputed from a Eurostat table: the 27 member-state rows for 1 January 2024 sum to the published EU total, 450,054,483 ([compute.figure record](https://onedroid.ai/evidence/r/b134198cc24a8ee80556d06d2842e1414ab1445c8504c45d085eea94a3f0216e)). It proves the rows add up to the stated total, not that the numbers are right.

![A quote.in-source record: the passage the claim names, found in the file, and Supported](/blog/img/evidence-by-role/quote-record.png)

`SUPPORTED` means the source you sent backs the sentence, not that the source is right ([Knowledge worker](https://docs.onedroid.ai/claim-witness-use-cases#knowledge-worker-check-an-ai-report-against-its-sources)).

## Content managers: write so agents can check you

"[onedroid audit, from OneDroid Indie, reads a public page, lists the claims it makes, looks for published evidence for the most important ones, and has the claim witness judge each one.]({V12})" "[Its report shows the claims with no published evidence, which you then fix.]({V13})"

```sh
onedroid audit https://www.example.com/pricing --questions questions.txt
```

It prints the least the run can cost before anything is sent. We ran it on our own Indie README in the [Evidence walkthrough](https://docs.onedroid.ai/claim-witness-use-cases#content-manager-write-so-agents-can-check-you).

"[A public witness record has its own page that agents can read as HTML, markdown or JSON, and check offline.]({V14})" "[You can link it next to the claim.]({V15})" That is what our own company page does: [onedroid.ai/evidence/onedroid.ai](https://onedroid.ai/evidence/onedroid.ai).

![The OneDroid company page: its public claims, and the evidence behind them](/blog/img/evidence-by-role/company-page.png)

The docs list the writing rules that follow from what the audit does, such as backing a claim with something other than the claim, and keeping facts apart from opinions ([Write so agents can check you](https://docs.onedroid.ai/claim-witness-use-cases#content-manager-write-so-agents-can-check-you)).

## Anyone with a record: check it yourself

"[Reading public records is free and needs no login.]({V16})" "[A short Python program, verify.py, checks it on your computer.]({V17})"

```bash
curl -fsSLo bundle.tar https://evidence.onedroid.ai/api/witness/records/<record_id>/bundle
git clone https://github.com/OneDro1d/onedroid-witness
git -C onedroid-witness checkout 0da45d5a3fd83710925a42eabfcbec0cbe4ad6bd
mkdir bundle
tar -xf bundle.tar -C bundle
python3 onedroid-witness/claim_witness/verify.py --bundle bundle
```

Every line is `PASS`, `FAIL` or `SKIP` with its name, and the last line is `RESULT: PASS` or `RESULT: FAIL`. The [verify page](https://onedroid.ai/evidence/verify) gives the same steps.

Without the evidence bytes the verifier cannot re-run the method (`SKIP method-rerun`), but it still checks the signature, the ids and the seal ([Check it yourself](https://docs.onedroid.ai/claim-witness-use-cases#anyone-with-a-witness-record-check-it-yourself-offline)).

## What a SUPPORTED does not mean

"[A witness SUPPORTED says that your evidence shows the claim, not that the claim is true.]({V18})"

## Try it

The full page, with every step, cost and limit: [docs.onedroid.ai/claim-witness-use-cases](https://docs.onedroid.ai/claim-witness-use-cases). All public records: [onedroid.ai/evidence/records](https://onedroid.ai/evidence/records).

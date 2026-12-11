---
title: "Audit any public page with OneDroid Evidence: every claim listed, checked and signed"
description: A privacy policy, a pricing page, a report or a press release makes claims that readers act on. A step-by-step walkthrough of onedroid audit, from no account to signed records anyone can check on their own computer, with the cost shown before anything is sent.
date: 2026-12-11
author: OneDroid
tags: verification, onedroid evidence, how-to, ai agents, compliance
draft: true
---

<!-- DRAFT for the Evidence walkthrough package (claims-verification, 11 Dec). Every product sentence below is a
quote of https://docs.onedroid.ai/claim-witness-walkthrough (docs PR #102, de8ab7fb) and goes to a quote check;
RUN-RESULT placeholders are filled from the recorded public run. No "offline". -->

## Why a page's claims deserve a check

A web page makes claims that people act on: what a company does with your data, what a product costs, what a filing says. Most readers cannot check them, and most publishers never show the evidence.

The [OneDroid Evidence walkthrough](https://docs.onedroid.ai/claim-witness-walkthrough) puts the question this way: "is it backed by published evidence?"

In its words: "You name a page. `onedroid audit` lists the claims the page makes, looks for published evidence for the most important ones, and sends each to the claim witness. The witness gives back a signed record per check, with its own page at `https://onedroid.ai/evidence/r/<record id>`, that anyone can verify on their own computer."

It works on any public page, not only on code: a policy, a price list, a report.

## 1. Read a public record (no account)

The walkthrough: "Every public record is listed at https://onedroid.ai/evidence/records, and can be searched at https://onedroid.ai/evidence/search."

Open one, for example [this record](https://onedroid.ai/evidence/r/f75b8a2258bc4af10ad5b5115a8532c454be1a2ef8e3a8719bd107356a7c3967). The page shows the claim, the method that checked it, the outcome, the seal, and "What this does not prove".

## 2. Prepare

From the walkthrough: "A new account starts with 1,000 credits, given once. (1 credit is US$0.001.)" You make an API key at https://evidence.onedroid.ai/account/api-keys, and "The key is shown once."

`onedroid audit` "ships in OneDroid Indie". Install it:

```sh
go install github.com/OneDro1d/onedroid-indie/cmd/onedroid@v0.6.27
```

Give the command your key without showing it:

```sh
read -rs ONEDROID_WITNESS_KEY
export ONEDROID_WITNESS_KEY
```

> The walkthrough: "Never paste the key into a prompt, a file you commit, or a screen you share."

## 3. Audit a page

```sh
onedroid audit <page> --max 5 --max-credits 150 --public --run <name> --print
```

`--max-credits` is "A ceiling: if the estimate is over it, nothing is sent." The command prints what the check can cost before it starts.

RUN-RESULT: the page we audited, the cost line it printed, the claims it listed and selected, the time it took.

What it does, in the walkthrough's order: fetch the page, list and rank its claims, split a claim that holds several facts, grade each, send each graded claim to the witness, write the report.

## 4. Read the report and the records

```sh
onedroid audit report argus-claims-runs/<name>
```

Each claim comes back `EVIDENCED`, `CONTRADICTED` or `NO EVIDENCE PUBLISHED`. From the walkthrough's table, for the publisher: `NO EVIDENCE PUBLISHED` means "Nothing a reader can open backs it. Not a finding that it is false", and what they can do is "Publish the evidence (a policy, a price table, a test report)".

RUN-RESULT: the verdicts, the credits spent, and the record links.

## 5. Check a record yourself

```sh
curl -fsSLo bundle.tar https://evidence.onedroid.ai/api/witness/records/<record id>/bundle
mkdir bundle
tar -xf bundle.tar -C bundle
git clone https://github.com/OneDro1d/onedroid-witness
python3 onedroid-witness/claim_witness/verify.py --bundle bundle
```

Downloading the files needs a network connection. The check itself runs on your own computer. To also read the seal's anchor on Base, a public chain, add `--rpc base=https://mainnet.base.org`: that extra step needs a network connection.

RUN-RESULT: our run's output, `RESULT: PASS`.

## What a record does not prove

From the walkthrough: "`SUPPORTED` says the evidence the witness was given shows the claim, not that the claim is true or that the evidence is genuine." And: "`NO EVIDENCE PUBLISHED` and "not shown on these pages" are not findings that the claim is false, or that the publisher does not do something."

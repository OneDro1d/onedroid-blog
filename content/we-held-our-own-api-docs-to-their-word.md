---
title: "We held our own API docs to their word: 12 claims, 7 supported, and the refusals that taught us most"
description: We treated our own API guide like a supplier's contract. Find the claims, test them against the live API, have each one judged on the test results and kept as a signed record. The witness refused to back what it could not see, and each refusal we traced pointed at a fix.
date: 2026-12-17
author: OneDroid
tags: verification, onedroid evidence, onedroid argus, case study, sla
draft: false
---

Docs make promises: this endpoint returns that, this costs so much, this record hides that. Usually nobody checks them against the live system until a customer trips over a difference.

We took our own document, the witness API guide, and treated it like a contract. Three steps:

1. **Find the claims.** An audit read the guide and listed 121 checkable statements in it. Before any test ran, it caught three places where the guide contradicted itself. We fixed the guide.
2. **Test them against the live API.** We wrote ten checks for OneDroid Argus, our testing tool, covering 24 of those claims: the list of methods, the price list, the model ranking, public search, a public record and its download. Every check is a plain read: no key, so nothing can be charged.
3. **Have the claims judged on the test results.** The witness reads the OneDroid Argus report and decides, claim by claim, whether the report supports it. Each decision is signed and kept as a record.

## What happened

**First run (10 December): 9 of 10 passed.** The tenth, the record download, errored. The download is 3.2 MB, and OneDroid Argus checks at most about 1 MB (1 MiB) of a response body. That limit is by design.

**First judging: 12 of 12 "cannot witness".** The witness was right. The report said each check had passed, but it did not carry what the API had actually answered, so there was nothing to judge a claim on. A pass with no observation behind it is a self-report.

**The fix: the report now carries the answers.** OneDroid Argus now writes an excerpt of each response, and the text each check found, into the report.

**Second run (11 December): 10 of 10 passed**, with the responses in the report. The download check now runs on a smaller record, where it can read the whole file and confirm it is a tar archive. On the large record, it checks only that the download answers.

**Second judging: the witness still would not support 9 of 10.** Reading its records showed three reasons, and two were ours:

- Some claims leaned on the sentence before them. "The price endpoint lists it": lists what? No judge can settle that.
- The test report said what each check saw, but not what it asked for. "This answered 200" is not evidence about the price endpoint unless the report says the request went to the price endpoint.
- On 40 KB of machine-written JSON, the model missed facts that were plainly there. Exact values are better checked by rule than by a model.

It also caught our guide promising more than the price list shows. The guide said the price list's seal line "says what sealing costs today" and that a seal costs 0 "while the seal charge is off". The live seal line gave the pricing rule, but it never said whether the charge was on or off. We fixed the guide the same evening: it now says the seal line is the rule in force, and how to tell from it whether the charge is on.

**The fixes: claims that stand alone, and reports that name each request.** Each claim was rewritten to name its own address ("GET …/api/witness/price answers HTTP 200 to a request that carries no API key"). OneDroid Argus now writes, for each step, the method, the address and whether a key was sent.

**Third run (11 December, evening): 10 of 10 passed**, with each request in the report.

**Third judging: 5 of 7 supported.** Four claims were judged by a model and supported. One exact value (the price list's rank 1 model and its fields) was checked by rule, with no model, for 1 credit, and supported. One claim (one credit is US$0.001) came back "cannot witness". One (the seal line states what sealing costs) came back "partly supported", which counts as not supported. 163 credits.

**Fourth run (12 December): 10 of 10 passed.** Three claims name a specific record, and the fourth run's report shows each record address in full.

**Fourth judging: 2 of 5 supported**, 60 credits.

- Supported: public search returns only public records, and the record download is a tar archive.
- "Cannot witness", as expected: "a public record does not show its disclosure". The check looks for what is there, not for what is missing. And "while the seal charge is off, a seal costs 0": the price list states a rule, not whether the charge is on.
- "Cannot witness", and the evidence was there: "the public record page answers 200 with an HTML page". The report carries status 200 and a body that starts with the HTML doctype. The model missed it in a long, escaped JSON report, as in the second judging. A rule-based check would settle it; the next round will use one.

**The final count: 7 of 12 supported.** The third and fourth judgings together covered all 12 statements in their final form (some statements cover several of the 24 claims). 4 came back "cannot witness" and 1 "partly supported". Three of the five refusals point at the claim: one is about something absent, one about a state the API does not show, one says more than the price list states. One is the model missing evidence that was present. The fifth (one credit is US$0.001) we have not traced yet. About 431 of the pilot's 1,000 credits were spent.

The point for a buyer: the witness refused to back anything it could not see. Each refusal we traced pointed at a gap in the claim, the evidence or the judge, and each of those gaps had a fix.

## The 12 records

Every verdict is a signed record, and all 12 are public. Each was first kept private and then published unchanged: the public record carries the original claim and its verdict inside its signed data, and links to the original. Anyone can open it with no account.

| Claim (in short) | Verdict | Record |
|---|---|---|
| The methods endpoint lists each method with its slots and limits | Supported | [open](https://onedroid.ai/evidence/r/65c7d36fec271d0e57ff665f46b22b4e3ebe838eb2c5df235a6c0642e5fbd603) |
| The price list answers 200 with no API key | Supported | [open](https://onedroid.ai/evidence/r/f90029f70eac457fff79fde44a820e88e872068314d9ccdb5465906647b9c44a) |
| Each ranked model on the price list shows its kind and a rank note | Supported | [open](https://onedroid.ai/evidence/r/4f3945d1f5f990cefef0c26149c1dc7bccb82659635144553c17b0e08ef39f68) |
| ... and its credits per run | Supported | [open](https://onedroid.ai/evidence/r/805ce45286afd1f4399bba2c32619bf3e91f6828d4bf4d3e8e3fc9c9d63d422a) |
| The price list's rank 1 model and its fields (checked by rule, no model) | Supported | [open](https://onedroid.ai/evidence/r/c8f2a5112ddf32dfbfaf42f09fc4180d37d215d17fcdf9ba915051a933071aca) |
| Public search with no key returns only public records | Supported | [open](https://onedroid.ai/evidence/r/14d246591dc4cb51b1b2bf22506c3bb82fea66168d5bccd14dc86de7640c81c4) |
| A record download is a tar archive | Supported | [open](https://onedroid.ai/evidence/r/e1b6c78ed04bf29144a89fe8f0af96a498529c4acbf3c8849f586d6b7e13ed2b) |
| One credit is US$0.001 | Cannot witness | [open](https://onedroid.ai/evidence/r/260ce164191e7a7c0b6b6629e1aed9b2baab6e2425badb3177de9e213eecc6d6) |
| The price list's seal line states what sealing costs | Partly supported (not supported) | [open](https://onedroid.ai/evidence/r/c182c1ff954b9616da7b8bad827cea43cc9ef3ec2c4781b9005d6c639d45510b) |
| While the seal charge is off, a seal costs 0 | Cannot witness | [open](https://onedroid.ai/evidence/r/dba6ee7d05ba205d7428d20eb37968565bf2517d907031ae3c7e4ee759bb2ed4) |
| A public record answers without its disclosure | Cannot witness | [open](https://onedroid.ai/evidence/r/a8341c6ff104e01b449e7d5fe67d63c304d4ac8c0c5b60114044b401714cf94e) |
| The public record page answers 200 with an HTML page | Cannot witness | [open](https://onedroid.ai/evidence/r/f63ae8116ef841834ff38f4051d605dae9b483f04788b3d3875b3153d5120360) |

A "cannot witness" record's page reads "Not supported": the evidence did not say it either way.

## What this does and does not show

- The checks look for text in a response. They show the text is there, not that it is in the right place.
- Two promises in the guide were not covered by any check: "exactly 12 methods" (the check looks for 8 names; nothing counts them) and "a public record does not show its disclosure" (nothing checks for the absence). We read both directly from the live API. Both hold. The next version of the checks will test them.
- These runs were not sealed. A sealed run commits to its checks in advance and anchors the result.
- The paid paths (charges, refusals, refunds) were not tested in this round.
- A "supported" verdict from a model is that model's judgment on the evidence it was shown, signed and kept. It is not a proof that the claim is true. The one claim checked by rule shows only that the exact text is in the report.

## Why it matters

The same three steps work for any promise that has evidence behind it: a supplier's SLA, a contract's delivery terms, a report's figures. Find the claims, test or gather the evidence, and keep a signed record of what the evidence showed and when. The work being checked can come from people or from AI agents.

Why this matters for our agents: we build every OneDroid agent so that a checker that is not the writer tests the work against evidence before anyone calls it done. This case study is that check, run on our own documents.

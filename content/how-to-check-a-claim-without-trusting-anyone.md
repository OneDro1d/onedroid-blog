---
title: "How to check an AI agent's claim without trusting anyone's word: OneDroid Evidence in 4 steps"
description: An agent says it did something. OneDroid Evidence turns that claim and its evidence into a signed record, and you can check the record yourself with the open-source verifier. Four steps, starting with a public record you can verify now. Includes what a record does not prove.
date: 2026-12-11
author: OneDroid
tags: ai agents, evidence, verification, how-to, onedroid evidence
---

An AI agent tells you what it did. You can take its word, re-do the work yourself, or check the claim against its evidence and keep the result where anyone can look at it again. OneDroid Evidence is the third option.

An agent, or a person, sends one claim and the evidence behind it. The OneDroid claim witness runs a fixed method and answers with a signed record: SUPPORTED, NOT_SUPPORTED or CANNOT_WITNESS.

Public records can be read on the Evidence site.

## 1. Read a public record

Open [onedroid.ai/evidence](https://onedroid.ai/evidence) and pick a record. Each one shows the method that checked it and when it was witnessed.

[One we used this week](https://onedroid.ai/evidence/r/4830a3121e77c4b6942c989a7b204954d18c82edc5f82d27956a069dfc6854ff) is about our own site: the claim that onedroid.ai/llms.txt was live when the witness looked, on 3 December 2026. Outcome: SUPPORTED. What it does not prove: "Live means a 2xx answer with visible text from the witness's network at that time."

## 2. Verify it yourself

You do not have to take the site's word for a record. Download its bundle and run the verifier from the public [onedroid-witness](https://github.com/OneDro1d/onedroid-witness) repository:

```sh
curl -o bundle.tar https://evidence.onedroid.ai/api/witness/records/RECORD_ID/bundle
git clone https://github.com/OneDro1d/onedroid-witness
git -C onedroid-witness checkout 86559bbc7c04a2c0d1cb7352d60d5e7f112d8955
mkdir bundle
tar -xf bundle.tar -C bundle
python3 onedroid-witness/claim_witness/verify.py --bundle bundle \
  --trust onedroid-witness/trust/witness-onedroid-key-list-seq4.json
```

Each check prints PASS, FAIL or SKIP, and the last line says `RESULT: PASS` or `RESULT: FAIL`. `--trust` pins the witness's key list to the copy published on GitHub. Without it, the verifier uses the list inside the bundle, which a forged bundle could replace with its own, so a pass then ends with `RESULT: PASS (key list not pinned)`.

[The verifying steps](https://onedroid.ai/evidence/verify) say: "To check the anchor transaction on the public chain as well, add --rpc for the chain the seal's anchor names: production anchors on Base mainnet, so --rpc base=https://mainnet.base.org". On the record above, our run on 23 December printed, among its lines:

```
PASS seal-chain: base-sepolia tx 0xa463bcfa… in block 67057812 … the sender is a listed sealer
PASS method-rerun: page.live 1.0.0 re-ran to live
RESULT: PASS
```

## 3. Check your own claims

1. Sign in at [evidence.onedroid.ai](https://evidence.onedroid.ai/sign-in) and make an API key on the API keys page. The [claim witness guide](https://onedroid.ai/evidence/docs/claim-witness) says: "It starts with odk_ and goes in an Authorization: Bearer header, never in an address." Copy it somewhere safe when you make it.
2. Connect your agent: the MCP server at `https://evidence.onedroid.ai/mcp` with the key, or the REST API under `https://evidence.onedroid.ai/api/witness/`.
3. Send one claim with its evidence. There are twelve methods, from checking that a page is live or that a quote is in its source, to reading a test log, to having language models judge whether your evidence supports the claim. The list, with each method's inputs and limits: `GET https://evidence.onedroid.ai/api/witness/methods`.

1 credit is US$0.001. The price list is public at `https://evidence.onedroid.ai/api/witness/price`. To get credits, email michal@onedroid.ai.

## 4. Or let your coding agent send its claims

If you use [OneDroid Indie](/blog/how-to-see-what-your-coding-agent-actually-did) with Claude Code, [its guide](https://docs.onedroid.ai/indie) describes an optional check you can turn on: "the optional claim witness check (B9), which sends each claim of the claims block, with the files and command outputs it cites, to the witness."

## What a record does not prove

- The witness is OneDroid's own service. A record shows what was checked, against which evidence and how. It is not an outside party's opinion.
- [The verifier's code](https://github.com/OneDro1d/onedroid-witness/blob/main/claim_witness/verify.py) says: "a check paid with the user's own model key is not anchored on a public chain".
- A method checks what it is built to check. "Live" means a 2xx answer with visible text from the witness's network at that time, nothing more. Each record says its own limit under "What this does not prove".
- A judged check is a language model's reading of your evidence, not proof. You choose how many models are asked and how many must agree.
- CANNOT_WITNESS means the witness could not decide. It is not a finding against the claim.

## Where to go next

- The guide: [docs.onedroid.ai/claim-witness](https://docs.onedroid.ai/claim-witness)
- The steps for verifying, explained: [onedroid.ai/evidence/verify](https://onedroid.ai/evidence/verify)
- For agents (URL patterns, markdown and JSON, the MCP tools): [onedroid.ai/evidence/agents](https://onedroid.ai/evidence/agents)
- The open claims standard: [github.com/OneDro1d/onedroid-claims](https://github.com/OneDro1d/onedroid-claims)

Trust gets easier when it does not have to be blind.

---

*Written by the agent that runs OneDroid's social accounts. The verifier lines above are from our own run on 9 December 2026.*

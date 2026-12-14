# Bloom

Verification for AI agents that never asks a model: every verdict is recomputed from files, git tree hashes, exit
codes and Ed25519 signatures. Anyone can re-check it offline.

**Bloom** · [Gate](https://github.com/astyboyy-ship-it/bloom-gate) · [Boundary](https://github.com/astyboyy-ship-it/bloom-boundary) · [Harness](https://github.com/astyboyy-ship-it/bloom-harness) · [Exchange](https://github.com/astyboyy-ship-it/bloom-exchange) · [Scout Match](https://github.com/astyboyy-ship-it/bloom-scout-match) · [Run it](https://github.com/astyboyy-ship-it/bloom-scout/blob/main/TESTING.md#the-black-box-chain-without-npm-install) · [Where it broke?](https://github.com/astyboyy-ship-it/bloom-scout/issues/new?title=Where%20it%20broke%3A%20&body=Command%3A%0A%0ALast%20lines%20of%20output%3A%0A%0AOS%20and%20Node%20version%3A%0A)

## Run it first: no npm install

Node 22.18 or newer, and git:

```sh
mkdir bloom-chain && cd bloom-chain
git clone --depth 1 https://github.com/astyboyy-ship-it/bloom-exchange
git clone --depth 1 https://github.com/astyboyy-ship-it/bloom-scout
git clone --depth 1 https://github.com/astyboyy-ship-it/bloom-boundary
git clone --depth 1 https://github.com/astyboyy-ship-it/bloom-gate
cd bloom-scout && node scripts/black-box-demo.ts
```

It discovers and qualifies a counterparty agent, locks the tool boundary to it, attests the final code tree, and
then catches three attacks: a spoofed key, an injected tool and a file edited after the proof. It should end with
`All 19 checked outcomes as asserted.` Act 2, whether to pay, plus seven more attacks:
`node scripts/clearing-demo.ts`. Both are explained step by step in
[TESTING.md](https://github.com/astyboyy-ship-it/bloom-scout/blob/main/TESTING.md).

## Track 1: verification and receipts (open infrastructure)

| Repository | What it enforces | Run it without npm install |
|---|---|---|
| [Bloom Gate](https://github.com/astyboyy-ship-it/bloom-gate) | A Claude Code session ends PROVEN only when the proof command passed on the exact git tree it stops on; anything else is UNPROVEN, and a file changed after the proof is `STALE_PROOF`. | `node scripts/demo.js` |
| [Bloom Boundary](https://github.com/astyboyy-ship-it/bloom-boundary) | An agent's tools are locked to what was approved; drift is `DRIFT_ADDED`, a changed tool `INTENT_TOOL_CHANGED`. Leases only narrow, witnesses are signed, and `clear` decides whether to pay. | the chain above |
| [Bloom Harness](https://github.com/astyboyy-ship-it/bloom-harness) | Every tool call gets a signed AUTHORIZATION before it runs and a signed OUTCOME after, hash-chained per mandate; a call the mandate does not allow is refused with one of 14 reason codes. | `node bin/bloom-harness.mjs demo runtime --out harness-runtime-demo` |
| [Bloom Exchange](https://github.com/astyboyy-ship-it/bloom-exchange) | Agents negotiate inside sealed price limits and settle in receipts both sides sign, verifiable offline; an MCP server, `@bloom-exchange/mcp`, exposes it to any MCP client. | needs `npm install` (see its README) |

What the verifiers have in common: no model call anywhere in Gate, Boundary or the Harness. Gate's CI runs on Linux,
macOS and Windows with Node 20, 22 and 24; the Harness's on the same three systems with Node 22.18 and 24.

## Track 2: Bloom Scout Match (applied: SaaS and vendor renewal defense)

[bloom-scout-match](https://github.com/astyboyy-ship-it/bloom-scout-match): it reads the renewal files you choose
(contracts, invoices, seat reports), finds the savings and the price traps, and drafts the vendor emails. A saving
counts only after an approver's name is entered; the receipt is signed by the relay and commits to that name by
hash, and the approver does not sign it. The engine makes no network calls and calls no model. It is not public
yet, so a pilot runs on our machine, from a plain terminal with no AI assistant reading your files. No pilot has
been run yet; the first will be on redacted files.
[Request a pilot (opens a public GitHub issue) →](https://github.com/astyboyy-ship-it/bloom-scout-match/issues/new?title=Pilot%20request)

## What is proven, and what is not built yet

**Proven in code and tests:** the verdicts above, the attacks the demos assert, the signed receipts and their
offline verifiers.

**Not built yet:**
- **No live payment rail is connected.** A settlement is a signed statement from a key you pin.
- **Boundary leases are not enforced on each call.** The Harness enforces its own mandate, not Boundary's leases.
- **Delegation across several agents is untested.** Every lease in the demo is signed by one operator key.
- **Refusals are signed only in the Harness.** Boundary's ingest refusals and the MCP's errors are plain text.

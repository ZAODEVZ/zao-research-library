---
topic: technology
type: research
status: research-complete
last-validated: 2026-11-09
related-docs: 2442
original-query: "Deep research" (Zaal DM 25087, 25089): github.com/Kampouse/lisp-rlm
tier: QUICK
---

# 2446 - lisp-rlm: a Lisp that compiles to tiny NEAR contracts

> **One line:** A one-person Rust project that turns Lisp (or TypeScript) into very small WASM smart contracts for NEAR, with a browser playground and a local test runner. Clever, but NEAR-only, 4 stars, and no licence. Verdict: SKIP.

## What it is

| Item | Detail |
|---|---|
| Repo | Kampouse/lisp-rlm, Rust, created April 2026, last push 25 Oct 2026, 4 stars |
| Licence | **None on the repo.** Without one, nobody else may legally reuse the code |
| Description | "Recursive Language Model runtime in Lisp", but the README is about a smart-contract compiler. The repo also has `clojure-rlm` and agent folders, so the name may come from an AI side project |
| What it does | Write Lisp or TypeScript, compile to WASM, deploy to NEAR. Also builds for OutLayer (NEAR's off-chain compute) |
| Headline | A counter contract is 903 bytes vs about 35 KB with the normal NEAR SDK |
| Tools | `near-compile` (init, build, deploy, call, test, REPL) and `near-mock` (runs contracts locally, mocks 92 NEAR host functions) |
| Try it | [lisp-rlm.pages.dev](https://lisp-rlm.pages.dev), runs in the browser |
| Extras | A CLMM (Uniswap v3-style pool) ported from a machine-checked Isabelle/HOL model, plus token and pool contracts |
| Limits | Every value is a 64-bit integer. Lambdas are inlined at compile time, so no real closures |

## What it means for The ZAO

- **Wrong chain.** Our onchain work (hats, Respect, the 201 gate) is on Optimism and Base, in Solidity, using viem. NEAR is not in the stack.
- **No licence.** Even the good parts (the REPL that deploys from the terminal) cannot be copied.
- **The one idea worth keeping:** test a contract locally, then push it to testnet from the same REPL, with no switching tools.

## Verdict

**SKIP.** Nice engineering, wrong chain, no licence. No code to reuse.

## Sources

- [github.com/Kampouse/lisp-rlm](https://github.com/Kampouse/lisp-rlm) (README, file list and repo data read through the GitHub API)

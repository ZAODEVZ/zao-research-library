---
topic: farcaster
type: research
status: research-complete
last-validated: 2026-11-07
related-docs: 2435, 2433
original-query: "https://github.com/artlu99/seymour-wip Research"
tier: QUICK
---

# 2436 - Seymour (artlu99): a Farcaster feed that runs in your browser

> **One line:** A small, MIT-licensed Farcaster feed reader with no login and a do-almost-nothing server. Two parts are worth copying for ZAO. The sign-in is not: you paste a private key into the page, which breaks Zaal's no private keys rule.

## The repo

| Field | Value |
|---|---|
| Repo | github.com/artlu99/seymour-wip ("Feed Me, Seymour") |
| Live | seymour.artlu.xyz (Farcaster mini app) |
| Author | artlu99, started 7 June 2025, last push 7 Nov 2026 |
| Stack | Preact + TypeScript in the browser, a Cloudflare Worker back end, bun |
| Licence | MIT |
| Stars | 1 (a personal project, not a product) |

## How it works

1. **You pick the people.** The app shows a timeline of casts from accounts you choose, not an algorithm.
2. **The browser does the work.** Likes and replies are signed in the page. The server never sees them.
3. **The server is tiny.** A Cloudflare Worker that catches mini app webhooks and returns the app's name. It stores nothing.
4. **Feed data comes from elsewhere.** A separate API (`shim.artlu.xyz`, not in this repo) and a Farcaster hub.
5. **Spam pills.** Each cast and author gets a spam score from the free public API at spam.quilcast.com, fetched by the browser.

## The problem: the sign-in

`src/frontend/components/SignerPrivateKey.tsx` asks you to paste a Farcaster signer private key (`0x` plus 64 hex) and keeps it in the browser's local storage. It also has a "copy to clipboard" button for the key.

- It is a signer key, not the wallet that owns the account, so the damage is smaller. But anyone who gets it can post, like and reply as you until you revoke it.
- Local storage is readable by any script on the page. One bad dependency would be enough to steal it.
- Zaal's rule (4 Nov): users sign with their own wallet or a protocol module, never a pasted key. So ZAO should not ship this sign-in or send members to it.

## What ZAO can copy

| Part | Why it helps ZAO |
|---|---|
| **A feed of people you pick** | A "ZAO feed" of members only (from the Sparkz hats list) is the simplest Farcaster surface for ZAO Social and fits doc 2435's read-only protocol server. |
| **spam.quilcast.com pills** | Free, public and per cast. Useful for ZOE's link reader and any ZAO feed to hide spam replies. Note: lookups send the cast hashes to that service. |
| **A Worker that stores nothing** | The same shape as the read-only protocol server in doc 2435: no database, no keys, cheap to run. |

For sign-in, use what Farcaster already gives a mini app: Sign In With Farcaster and the mini app SDK's own signer flow, so the key never leaves the user's wallet app.

## Verdict

**SKIP as a tool, COPY two ideas:** a members-only feed and the spam pills. Do not adopt the paste-a-key sign-in.

## Sources

- https://github.com/artlu99/seymour-wip (README and `SignerPrivateKey.tsx` read 7 Nov 2026) [FULL]
- https://spam.quilcast.com (named in the README, not tested) [REFERENCED]

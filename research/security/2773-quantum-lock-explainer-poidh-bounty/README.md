---
doc: 2773
title: The quantum-lock explainer, statuette.eth's request for builders as a poidh bounty
date: 2026-12-07
source: https://x.com/cryptostatuette/status/2129686012431417598 (quoting vitalik.eth on whisper networks), sent by Zaal 6 Dec 2026 ("Deep dive this. Poidh coded?")
tags: [security, post-quantum, poidh, bounty, user-education]
related-docs: 1092, 2771, 2757
---

# 2773: The quantum-lock explainer, as a poidh bounty

> **One line:** statuette.eth asked builders for plain-words help for normal users while Ethereum moves to quantum-safe (hash-based) cryptography: how to tell a real warning from panic, what to do, where to get help. That request is exactly the shape of a ZAO poidh bounty (doc [1092](../../business/1092-web3media-poidh-bounty-options/): format-agnostic explainers for non-crypto people). **Verdict: yes, run it as a solo poidh bounty, "Explain the quantum lock problem to a musician in 60 seconds", and fold the winner into the ZAO security lessons.** Nothing in our own apps needs an emergency change today: the risk is at the chain's signature level, and our rule that users sign with their own wallet means we hold no keys to migrate.

## What the two posts say

- **vitalik.eth:** attack details on elliptic-curve and lattice cryptography travel through whisper networks, each source protecting their source, which is a bad basis for trustless systems. Ethereum's roadmap was reworked over about five weeks to move to hash-based security on both execution and consensus as fast as practical.
- **statuette.eth:** the other side of the coin is the normal user. Her analogy: experts say your house lock is weak and leave; social media is half doom, half locksmith exam; straight answers need a friend at the lock company; and fake locksmiths show up. Her ask: make everyone part of the defense. User education starts now, even while some details stay private: how to recognize a real warning, what to do, where to get help.

## Why it fits poidh

| poidh bounty rule (doc 1092) | This ask |
|---|---|
| Format-agnostic: meme, short reel, poster, thread, song | An explainer can be any of these |
| Aimed at a non-crypto creator | Her whole point is the non-technical user |
| Solo bounty first, one winner, fast | One clear brief, one pick |
| "Bounty is the pipeline": batch explainers | Becomes the security entry in the explainer series |

## The bounty, ready to post

- **Title:** Explain the quantum lock problem to a musician in 60 seconds
- **Type:** solo bounty, one winner picked by Zaal.
- **Brief:** A musician with a wallet hears "quantum computers could break crypto". Make something (reel, poster, thread, song, meme) that tells them in plain words: what is actually at risk, what a real warning looks like and where it comes from (official wallet and client teams, not a DM), what to do today (keep using a well-known wallet, update when it tells you, never move funds because a stranger says so, never share recovery words), and why the fix is coming at the chain level.
- **Judged on:** a non-crypto person gets it, it is correct, it does not cause panic, it warns about fake "locksmiths".
- **Prize:** same size as earlier ZAO solo bounties unless Zaal sets another.
- **Use of the winner:** posted by The ZAO, linked from the security track in doc [2771](../../dev-workflows/2771-beginner-to-builder-path-zao-devz/).

## What it means for ZAO code, honestly

- Every Ethereum wallet today signs with elliptic-curve keys; the move to hash-based signatures is a chain and wallet change. No app can fix it alone.
- Our apps never hold user keys (users sign with their own wallet or a protocol module), so there is no key store of ours to migrate. When wallets add quantum-safe accounts, our sign-in has to accept them: worth one check on Sign-In with Ethereum handling when that lands.
- Scam risk rises first: fake "migrate your wallet now" messages. The ZAO should say in its own channels that it will never ask anyone to move funds or share recovery words.

## Next steps

1. Zaal OKs the brief and the prize, then the bounty goes up on poidh.
2. A short "how The ZAO will warn you" line goes into the community channels.
3. The winner is linked from the security lessons.

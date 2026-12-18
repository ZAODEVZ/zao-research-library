---
topic: governance
type: research
status: research-complete
last-validated: 2026-10-19
superseded-by:
related-docs: "1914"
original-query: "Zaal ask: research Hats Protocol, that's how we do signatures, onchain"
tier: STANDARD
---
# 1916 - Hats Protocol: onchain signatures for ZAO agreements

From IMan, Mon 19 Oct 2026. Zaal (DM 21170 to 21172): "Please research hats protocol. That's how we gonna do signatures. Onchain." First use: the ZAO Play Rights agreement for artists (Jango UU first). Sources: github.com/Hats-Protocol (hats-protocol, agreement-eligibility, hats-module, read 19 Oct), ethereum.org developer tools page.

## What Hats is

- Roles as tokens. Each role is a "hat": a non-transferable ERC1155 token. A wallet that holds it "wears" the role and gets whatever the hat is wired to (a Safe signer seat, a gated channel, a vote).
- A wearer counts only if all three hold: the wallet has the token, the hat is switched on (toggle), and the wallet is eligible (eligibility module).
- Hats sit in a tree: a top hat (The ZAO) and branches under it. The hat above controls who can wear the ones below.
- Core contracts are open source (AGPL-3.0, audited), same address on every chain it is on, Base included. App: app.hatsprotocol.xyz.

## The part we need: Agreement Eligibility

A ready-made Hats module (Hats-Protocol/agreement-eligibility, MIT) that turns "sign this agreement" into "join this role":

- The agreement text goes on IPFS. Its CID is stored in the module as the current agreement.
- An artist calls `signAgreementAndClaimHat`: one transaction signs it and gives them the hat. The signature is an onchain event, with their wallet and the time, that anyone can check.
- The owner hat (Zaal) can publish a new version. Everyone wearing the hat must sign it within a grace period, or they stop being eligible.
- The arbitrator hat can revoke a hat (burns it, bad standing) and forgive it later.

## How ZAO would use it

| Hat | Who | What it means |
|---|---|---|
| ZAO top hat | Zaal | Controls the whole tree |
| Owner hat | Zaal | Publishes new agreement versions |
| Arbitrator hat | Zaal (or Zaal + IMan) | Revokes if a song or artist has to come off |
| **ZAO Play Rights artist** | Each artist who signs | Songs cleared for MixZ, streams, WaveWarZ, ZAOstock |

- MixZ and the music source can check "does this artist's wallet wear the Play Rights hat?" instead of a licence file we keep by hand.
- Cancel = the artist asks, the arbitrator revokes. Matches the "cancel any time in writing" line of the agreement.
- The same pattern works for later agreements: ZAOstock acts, DEVZ contributors, the WaveWarZ Africa wallets (desk #78).

## What it needs

1. The agreement text as a file on IPFS (the Play Rights text is ready, in the Google Form and the PDF).
2. A ZAO top hat on Base and the hats above, made in app.hatsprotocol.xyz from Zaal's wallet.
3. The Agreement Eligibility module deployed through the Hats Module Factory, plus a Multi Claims Hatter so artists can self-claim.
4. A simple sign page: connect wallet, read the agreement, sign. Artists without a wallet keep the Google Form until they have one.
5. Gas on Base for each artist's signature (small), or ZAO pays it.

## Watch-outs

- Every artist needs a wallet. Many do not yet, so the Google Form stays as the fallback.
- The agreement module repo is small (0 stars, last push Feb 2025); the core is the audited part. Test on Base Sepolia first.
- An onchain signature is public: wallet and date are visible. The agreement text on IPFS is public too, which is fine for Play Rights (no money figures in it).

## Verdict

USE for ZAO Play Rights. Next step: Zaal makes the ZAO top hat on Base; IMan builds the sign page and the MixZ check, tested on Base Sepolia first.

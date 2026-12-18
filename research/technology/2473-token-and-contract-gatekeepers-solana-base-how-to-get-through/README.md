---
topic: technology
type: research
status: research-complete
last-validated: 2026-11-12
related-docs: 2463, 2464, 743, 2457
original-query: "We are up against the battle already with everyone with our wavewarz and wavezstation smart contracts since we have to get approvals on everything on Solana slowly there too but valid point for sure @Imanafrikah research this would ya I'm curious to see what u find as good options to jump on or ways to mange this issue better" (Zaal, ZAO DEVZ #2334, 11 Nov 2026, in the token thread with Adrian of Pepperstone Crypto)
tier: STANDARD
---

# 2473 - The gatekeepers: who has to approve a token or a contract before people see it, on Solana and on Base, and how to get through faster

> **One line:** Adrian's point stands: cloning a contract is a day of work, getting *seen* is the slow part. On Solana there are five gates (Phantom's Blowfish check, Jupiter's verified list, DexScreener's token info, the explorers' verified build, and the wallets' metadata). None has a published rulebook, and all of them move faster for a team with a track record and a known vouch. The fastest way through is not to fight each gate: launch through a venue that is already inside the gates (Clanker or Doppler through Empire on Base for the ZAO token; a Jupiter or Meteora venue if a WaveWarZ token ever lands on Solana), and for the WaveWarZ program itself do the three free things that make reviewers say yes: a verified build, `signAndSendTransaction`, and one vouch from a known Solana developer. **Verdicts:** USE Empire plus Clanker for the ZAO token (already decided, docs 2463 and 2464). TEST the Phantom review path for WaveWarZ now, it is free. SKIP every paid "whitelist" service.

Read on 12 Nov 2026 from Solana, Jupiter and Phantom documentation, Phantom's developer discussion board, one developer write-up and the ZAO DEVZ thread. Where a number came only from a vendor blog it is marked **(vendor claim)**. Source numbers like [S2] point to the list at the end. The WaveWarZ team's own approval history is not in any repo we can read, so the Solana section describes the gates in general; Ikechi can say which ones bit.

## What Zaal is up against, in his words and in mine

Zaal: "we have to get approvals on everything on Solana slowly". WaveWarZ is an Anchor program on Solana mainnet with ephemeral bonding-curve battle tokens, settled in SOL, no platform token (doc 743). Every new thing it ships touches a gate someone else controls:

| Gate | Who controls it | What they decide | What happens if you are not through |
|---|---|---|---|
| Transaction warning in the wallet | Phantom, using Blowfish | Whether a dapp is "unverified" or "may be malicious" | Users see a red screen before every signature; most stop [S4] [S5] |
| Token verified tick | Jupiter (VRFD list) | Whether a token gets the green check in Jupiter and in partner wallets | Token shows as unverified or hidden in Phantom and Jupiter search [S1] [S2] |
| Token page and chart | DexScreener, Birdeye | Indexing is automatic once a pool trades; the logo, links and "enhanced info" need a form | A bare page with no logo and no socials **(vendor claim on the form fields)** [S6] |
| Verified build | Solana Explorer, Solscan via OtterSec | Whether the on-chain program matches public source | "Unverified program" label; auditors and partners ask why [S3] |
| Token metadata | Metaplex standard, read by wallets | Name, symbol, image | Wrong or missing image in wallets for hours **(vendor claim on the lag)** [S6] |

None of these is an approval in the legal sense. They are reputation checks run by five private teams, each with its own queue. That is why it feels slow and why it is slow for everyone: Adrian's own reason for using Clanker instead of a clone was "the indexers and visibility of the token" (ZAO DEVZ #2331).

## Gate by gate, what is actually asked

### 1. Phantom and Blowfish (the dapp warning)

- There is no public allowlist form. Developers who got through report two things that mattered: using Phantom's `signAndSendTransaction` instead of `signTransaction` plus their own send, and a manual review requested by email to Phantom's review mailbox (the address is in [S5]; the repo's PII scan keeps it out of this doc). [S5]
- Blowfish told one developer that new dapps get flagged when they "lack visibility, developer history, or community vouches", and that "proving ties to the Solana developer community" speeds it up. [S4]
- A dozen sites sell "Phantom whitelist" or "Blowfish vouch" services with "guaranteed approval" claims. No independent evidence, all marketing. **SKIP.** [S5]

### 2. Jupiter verification (the token tick)

- Submission is at verified.jup.ag/tokens. Jupiter calls the review holistic, with no single pass or fail number. What reviewers weigh: market cap, Organic Score (volume, holders, traders, buyers, 0 to 100, formula not public), holder distribution (more than the raw count), ticker uniqueness, on-chain liquidity and whether it is locked, and social support, which Jupiter's own page calls "the most important". [S1] [S2]
- The project's X account must be dedicated to the project, not a personal or KOL account. Every request includes the X link. [S2]
- Two lanes. Standard: free, no promised timeline, queue priority by submission age, trading volume and Smart Likes, one pending request per token. Express: 1,000 JUP (or the equivalent in SOL, USDC or JupUSD, swapped and burned), first review within 24 to 48 hours, up to three reviews in total, fee not refunded unless the window is missed. Express buys a fast review, not a yes. A standard request can be upgraded to express. [S2]
- There is also an API (April 2026) so launchpads and agents can file the same request programmatically. [S1]
- Older guides still describe a GitHub pull request to a token list and "21 days old, 500 holders" rules. Those are the previous system. [S1]
- Phantom reads Jupiter's list for which tokens to show by default, so this gate and gate 1 are linked. **(vendor claim)** [S6]

### 3. DexScreener and Birdeye (the chart)

- Both index a Solana pool automatically once it has liquidity and trades. Nothing to apply for. [S6]
- Logo, website, socials and "verified pool" come from each site's token info form; DexScreener's enhanced version is paid. Field lists here come from third-party guides. **(vendor claim)** [S6]

### 4. Verified build (the program)

- Solana's own docs: build with `solana-verify` in the Docker image, upload the verification PDA from the upgrade authority, submit the remote job to OtterSec, and the explorers show "verified". Anyone can re-run it locally from on-chain data. [S3]
- Warnings from the docs: the verify program is upgradable (not frozen), the old `--remote` flow is deprecated, and after a 2025 incident only PDAs uploaded by the upgrade authority or OtterSec's signer should be trusted. [S3]
- No published turnaround; the job status is polled with `solana-verify remote get-job`. [S3]
- For WaveWarZ this is the one gate that is fully in the team's hands and free. It also answers the question doc 743 left open (which program ID is production), because the verified build pins source to the deployed program.

### 5. Metadata

- Metaplex metadata on the mint, 512 by 512 PNG logo hosted somewhere stable. Wallet image caches lag by hours. **(vendor claim)** [S6]

## The options Zaal asked for

### A. For the ZAO token: stay on Base, go through Empire and Clanker (USE)

Already decided on 3 Nov (ZAO EMPIREZ call: launching through Clanker and Empire preserves the historical data and unlocks the full empire capabilities) and researched in 2463 and 2464. Clanker tokens are indexed by DexScreener, the Base app, Zora and the Farcaster clients on day one; the gates above are Solana gates and do not apply. Doppler is the second rail (doc 2463), and Zaal now has the link (ZAO DEVZ #2337). Nothing new to decide here; this doc confirms Adrian's reasoning is the same as ours.

### B. For WaveWarZ on Solana: get the program through the free gates (TEST, this month)

| Step | Who | Cost | Effect |
|---|---|---|---|
| Verified build of the production program, from the upgrade authority | Ikechi | an afternoon | Explorer shows verified; reviewers and partners stop asking |
| Switch the web app to `signAndSendTransaction` if it is not already | Ikechi | hours | Removes the most common Blowfish trigger |
| Email Phantom's review mailbox ([S5]) with the program ID, site, GitHub, the verified build link and the WaveWarZ numbers (1,289 battles, 878 SOL, doc 974) | Zaal | a message | Opens the manual review |
| One vouch from a known Solana developer who has used WaveWarZ (a Superteam member, an Audius engineer, a Solana Foundation contact) | Zaal | a favour | Blowfish said this is what moves a review |
| Dedicated WaveWarZ X account linked from the site | already | none | Needed later for any Jupiter review |

### C. If a WaveWarZ or wavezstation token ever launches on Solana: use a venue that is inside the gates (TEST later)

Jupiter Studio, Meteora's Dynamic Bonding Curve venues (Bags, Believe), Raydium LaunchLab and pump.fun all create the pool, the metadata and the DexScreener page in one step, and the first two sit next to Jupiter's own list. Fees and graduation rules differ by venue and the blogs disagree on every number, so the comparison is left for the day a Solana token is actually on the table. **(vendor claims throughout)** [S7] Doc 743's rule still holds: WaveWarZ has no platform token and does not need one to run.

### D. Clone the contracts yourself (SKIP for now)

Adrian is right that it is possible, and 2463 and 2464 already say what it costs: the owner key, the audits and the "operator" label become ours, and the indexers do not know us. Not before steps 1 to 3 of 2463 are done.

## Ways to manage the issue better, the short list

1. **One person owns the gates.** Today nobody at WaveWarZ has "get us through Phantom, Jupiter, OtterSec" as a job. Make it Ikechi's for the program and Zaal's for the vouches, and track the five gates on one line each in the WaveWarZ repo.
2. **Reputation is the currency.** Every gate asks the same question in different words: does a known person stand behind this? A verified build, a dedicated X account, a GitHub with history and one developer vouch answer it once for all five.
3. **Do not pay for approvals.** The paid whitelist services sell what Blowfish said is free: a vouch. The 1,000 JUP express lane buys speed, not a yes, and only matters once there is a token.
4. **Launch where the gates already are.** Base for ZAO through Clanker and Empire; a Jupiter-side venue if Solana ever needs a token.
5. **Ask Adrian one question.** Pepperstone chose Clanker over a clone for Empire for the same reason. He will know who to email at Phantom or Jupiter faster than any guide.

## Not verified

- Which gates the WaveWarZ team actually hit and when. Ikechi has that history.
- Whether the WaveWarZ web app already uses `signAndSendTransaction`.
- Every number from vendor blogs (Phantom lag, DexScreener fields, launchpad fees). Marked above.
- Whether Jupiter Studio launches get verification automatically; nothing official says so.

## Sources

- [S1] solana.com/docs/tokens/how-to-verify-a-token (Jupiter VRFD, verified.jup.ag/tokens, Explorer verifiers) and developers.jup.ag/docs/guides/how-to-get-token-information (isVerified, verified tag). Read 12 Nov 2026. Express API: news report of Jupiter's April 2026 launch.
- [S2] docs.jup.ag/user-docs/launch/vrfd/token-verification (holistic review, the six signals, dedicated X account, standard versus express lanes, fees and timing). Read 12 Nov 2026.
- [S3] solana.com/docs/programs/verified-builds and github.com/otter-sec/solana-verifiable-build; accretion.xyz "How we hacked Solana verified builds" for the 2025 incident and the fix. Read 12 Nov 2026.
- [S4] github.com/phantom/docs/discussions/426, "dApp - Request Blocked - dApp May Be Malicious": Blowfish's reply on visibility, developer history and vouches. Read 12 Nov 2026.
- [S5] dev.to, "How I resolved the malicious app warning on Phantom wallet extension" (signAndSendTransaction and the Phantom review mailbox); vendor sites phantompass.net, phantomverify.org, bytebardsol.com, ivrea for the paid-service claims. Read 12 Nov 2026.
- [S6] Vendor guides: soltokencreator.io (Birdeye), listing.help (DexScreener fields), alchemii.io (Phantom display and image lag). Read 12 Nov 2026. Operator claims, not platform documentation.
- [S7] Coin Bureau, Datawallet, madeonsol.com and others on 2026 Solana launchpads (pump.fun, Bags, Believe, Raydium LaunchLab, Jupiter Studio, Meteora DBC). Read 12 Nov 2026. Numbers conflict between sources.
- ZAO: ZAO DEVZ #2030 to #2338 (4 to 12 Nov 2026), ZAO EMPIREZ call notes 3 Nov 2026 (Google Doc shared in #2033), ZAOresearch 2463, 2464, 743, 974.

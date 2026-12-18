---
topic: technology
type: research
status: research-complete
last-validated: 2026-11-11
related-docs: 2463, 2462
original-query: "Can u research any security issues / data privacy and all that that may come with bringing those things in house including regulatory concerns from the us. Maybe better to do in Zambia lol or some other country" (Zaal, ZAO DEVZ, 11 Nov 2026)
tier: STANDARD
---

# 2464 - Running our own token launcher: security, data privacy and US rules

> **One line:** Bringing the launcher in house moves three kinds of risk onto us that Clanker carries today: the keys that control the factory, the website people sign from, and the legal label of "operator". None of them is a reason not to do steps 1 to 3 of doc 2463 (a launcher layer, a second rail, our own read of the chain), because those add almost no new exposure. An owned factory (step 4) is where the exposure starts. Moving it to Zambia or another country does not remove US exposure while the people running it and the users are in the US.

Read on 11 Nov 2026 from law firm notes, news reports and the repos. Source numbers like [S2] point to the list at the end. **This is research, not legal advice.** Several items below rest on secondary reports and are marked. Before an owned factory goes live, a US crypto lawyer should read this for an hour.

## What changes when it is ours

| | Using Clanker, Doppler or Flaunch through an SDK | Our own factory |
|---|---|---|
| Who holds the owner key | They do | We do |
| Who is blamed for a contract bug | They are, mostly | We are |
| Who takes a protocol fee | They do | We do, if we set one |
| Who looks like the "operator" to a regulator or a plaintiff | They do, we look like an integrator | We do |
| Who must keep it running | They do | We do |

## Security

1. **The owner key.** In Clanker's factory the owner can stop launches and choose which hooks, lockers and extensions are allowed. [S1] In our copy that power is ours. It must sit in a Safe with several signers, never one person's wallet and never a key on a server (the same rule as never holding users' keys).
2. **Changed code is unaudited code.** Clanker v4 was audited by Macro and Cantina as deployed. [S1] Any edit we make is outside those audits. Version one of a fork should change nothing.
3. **Hooks are the sharp part.** The Uniswap v4 hooks handle every trade's fee. A bug there touches every token launched through us, and liquidity is locked, so it cannot be pulled out to fix it.
4. **The website is the usual way people lose money.** A hijacked domain, a poisoned package or a swapped contract address makes users sign the wrong transaction. Needs: locked dependency versions, the contract addresses kept in our repo and checked at build, domain and registrar under two-factor, and a plain "what you are signing" line before each signature.
5. **Snipers and bots.** Clanker ships anti-sniper modules. A fork must deploy and configure them or launches are picked off in the first seconds.
6. **Fee money.** Collected fees sit in a locker contract until claimed. Who can change the recipient is a setting; it should be the project's own wallet or Safe, not ours.
7. **Copycat tokens.** An open launcher lets anyone launch a fake ZAO or artist token. Sparkz should launch only from an approved project page, not from a public form.

## Data privacy

- **What is on chain is public and permanent.** Wallet addresses, amounts and token details cannot be deleted. Nothing personal should ever be written there: no names, emails or handles in token metadata unless the person chose it.
- **What we store is ours to protect.** The risk is the link between a wallet and a person: email, Farcaster or X handle, IP address in logs. Keep the fewest fields that work, do not log IP addresses against wallets, and do not send wallet addresses to ad or analytics tools.
- **Laws that apply to stored personal data:** the EU's GDPR if we serve people in the EU, California's privacy law above its size limits, and Zambia's Data Protection Act for data handled there. All ask for the same basics: say what we collect, collect little, let people ask for deletion of what is off chain. A short privacy page covers the start.
- **If we ever check identity** (for a paid sale or a regulated offer), that data is the most sensitive we would hold. Use a provider and store only "passed or not".

## US rules

**Is the token a security?**
- In March 2026 the SEC and CFTC issued a joint, binding interpretation with five classes of crypto asset. Collectibles, which include meme coins and tokens tied to art, music and culture, are not securities in themselves. But any token can still be sold as an investment contract, which is a security, if buyers are led to expect profit from our work. [S2]
- So the words matter more than the code. "Buy this and the pool grows" is the risky sentence. "Join, vote, get in the room" is not. This matches the Sparkz order: free hat first, token last, no promises of return.
- A New York court in August 2026 threw out the claim that Pump.fun tokens were unregistered securities, for the coins named in that case, and let a racketeering claim against the operators go on. Whether launchpad tokens in general are securities is still open. [S3] The lesson: launchpad operators do get sued, and the fees they took are the target.

**Is the operator a money transmitter?**
- The developer of Tornado Cash was convicted in August 2025 of conspiring to run an unlicensed money transmitting business, although the software never held users' funds. A retrial on other counts was sought for October 2026; the result was not found. [S4]
- A launcher is not a mixer, and a user launching a token from their own wallet is a long way from that case. But "we never hold the money" is no longer a complete answer on its own. Taking a fee and controlling the contracts are the facts a prosecutor or plaintiff looks at.

**Is a law coming that settles this?**
- The CLARITY Act, which had a safe harbour for developers who do not hold funds, failed a Senate vote on 15 September 2026 (49 to 50). It is stalled, not law. [S5] Plan on today's rules.

**Sanctions.** US persons may not deal with sanctioned people or places. Front ends such as Uniswap's block by location for this reason. [S6] A front end we run should do the same basic screening. No 2026 rule was found that spells out exactly what a front end must do.

**Tax.** Fees we take are income. A US tax reporting rule can reach front ends that help trades happen. [S6] One more reason to let each project collect its own fees and for Sparkz to take none at the start.

## Would Zambia or another country be better?

Short answer: not while Zaal and most users are in the US.

- **US law follows US people and US users.** A company abroad does not take a US founder, US signers or US buyers out of reach.
- **Zambia is not a clear haven.** The Bank of Zambia required virtual asset service providers, including foreign ones serving people in Zambia, to register by 27 March 2026. Registration is not a licence, and a full licensing regime is expected but not in force. [S7] That is more uncertainty, not less, and it would put the legal weight on whoever is named there.
- **Where projects like this usually sit** (named for a lawyer to weigh, not checked in depth here): a Wyoming DAO non-profit or a US LLC for a US-led team; a Cayman or BVI foundation when the token is the main product; the EU under its MiCA rules or the UAE when a licence is wanted. Each costs money to set up and to keep.
- **The cheapest protection is structure, not geography:** users sign from their own wallets, each project owns its token and its fees, the factory owner is a Safe, we publish no promise of profit, and Sparkz takes no cut until a lawyer has looked.

## Recommendation

1. Do steps 1 to 3 of doc 2463 now. They do not make us an operator.
2. Hold the owned factory until three things exist: a Safe as owner, a lawyer's read, and a decision on which entity owns it.
3. Write the token rules into Sparkz itself: no return language on any project page, launch only from approved pages, fees to the project.
4. Add a short privacy page and stop logging IP addresses next to wallets.

## Open questions

1. Which entity would own a factory: the same one named for Fractured Atlas, or a new one?
2. Does Sparkz ever take a fee on trades? That one choice changes the legal picture most.
3. Is there a crypto lawyer in the ZAO network to read this before step 4?

## Sources

- [S1] clanker-devco/v4-contracts, src/Clanker.sol and audits folder, read 11 Nov 2026: https://github.com/clanker-devco/v4-contracts
- [S2] Jenner & Block, SEC and CFTC joint interpretation on crypto asset classification, 20 Mar 2026: https://www.jenner.com/en/news-insights/client-alerts/sec-and-cftc-issue-landmark-joint-interpretation-on-crypto-asset-classification ; Jones Day, March 2026: https://www.jonesday.com/en/insights/2026/03/a-longawaited-step-sec-and-cftc-provide-interpretation-for-crypto-asset-taxonomy
- [S3] Law360 case page, Aguilar v. Baton Corporation (Pump.fun): https://www.law360.com/cases/679bc4b7feda24fd1c127979/articles ; secondary summary: https://coinpaprika.com/education/launchpad-tokens-securities-pump/ (the court's order itself was not read)
- [S4] The Block, 9 Apr 2026: https://www.theblock.co/news/regulation/2026-04-09-tornado-cash-developer-roman-storms-fate-unclear-says-judge-failla-396922 ; CoinDesk, 10 Mar 2026: https://www.coindesk.com/business/2026/03/10/u-s-requests-october-retrial-for-tornado-cash-developer-roman-storm
- [S5] DLA Piper, Senate fails to advance the CLARITY Act, Sept 2026: https://www.dlapiper.com/en/insights/publications/2026/09/senate-fails-to-advance-the-clarity-act ; Orrick, Oct 2026: https://www.orrick.com/en/Insights/2026/10/The-CLARITY-Act-Stalls-in-the-Senate-Whats-Next-for-Digital-Asset-Regulation
- [S6] Blockworks, Uniswap Labs front end blocked by location: https://blockworks.co/news/uniswap-labs-blocked-ukraine ; DeFi Education Fund, Risley v. Uniswap and the reporting rule: https://www.defieducationfund.org/risley-v-uniswap-ruling-sec-drops-investigations-and-enforcement-actions-senate-banking-committee-hearing/
- [S7] IOL, virtual asset regulation in Africa, 11 Apr 2026: https://iol.co.za/sundayindependent/dispatch/2026-04-11-what-virtual-asset-regulation-means-for-africas-digital-markets/ ; Zambia crypto regulation monitor: https://cryptoassets.gi/jurisdictions/zambia/ (the Bank of Zambia notice itself was not read)

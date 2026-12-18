---
topic: business
type: research
status: research-complete
last-validated: 2026-10-20
superseded-by:
related-docs: "1916"
original-query: "Zaal ask: new thing I just added, ZAO DEVZ Splits org, let's start using this for spend, do ZAO research on splits"
tier: STANDARD
---
# 1917 - Splits: the ZAO spend account

From IMan, Tue 20 Oct 2026. Zaal (DM 21228) set up a Splits org for ZAO DEVZ, signed in as info@thezao.com with a passkey, and wants ZAO spend to run through it. Sources: splits.org, splits.org/pricing, github.com/0xSplits (read 20 Oct).

## What Splits is

Two things from one team:

1. **Treasury (the account).** A shared, self-custodial team account. Several signers, and a payment goes out only when the signers you set approve it. Subaccounts inside it, invoicing, accounting exports, one-off and recurring payments, swaps and bridges, and bank transfers between dollars and stablecoins. API, CLI and an MCP server for agents.
2. **The Splits protocol (the contracts).** Open-source, audited contracts that take money in and pay it out by fixed shares (Split), in order of priority (Waterfall), or after swapping to one token (Swapper). Live on Ethereum, Base, Optimism, Arbitrum and more. The protocol charges no fee.

## Cost (public price list, 20 Oct)

- Accounts, signers, accounting, invoicing, payments, swaps: no monthly fee, no markup.
- Bank transfers and paying someone in dollars: a small percentage per transfer.
- Yield on idle money: a performance fee only.

## How the ZAO uses it for spend

| Subaccount | What goes through it |
|---|---|
| Tools | Every monthly tool bill, as recurring payments. One place to see the tool line (desk #104 idea 7) |
| ZAOstock | Festival costs now; sponsor money in for 2027, invoiced from Splits |
| WaveWarZ Africa | Battle money in, paid to artists by a Split contract (desk #78) |
| BCZ Strategies | Client invoices in. Kept apart from the ZAO side, as in the zao-finance margin view |

**Signers:** Zaal plus one more, with two approvals for anything above a limit Zaal sets. A passkey on one Google account is a single point of failure: add a second signer before real money sits there.

**Bookkeeping:** export each month's transactions into zao-finance `data/`, so the plan and the real spend sit side by side.

## Split contracts: three ZAO uses

1. **WaveWarZ Africa battles (#78).** One Split per battle or per season: the artists' shares are fixed in the contract, money arrives once and every wallet is paid without anyone sending it by hand. Each artist needs a wallet first (the open half of #78).
2. **Collabs on WaveZStation and Play Rights songs.** A song with two artists (Jango UU, N3M3SIS x IMan) points its earnings at a Split, so each gets their share automatically. Fits the Hats Play Rights flow (doc 1916): the hat says who may play it, the Split says who gets paid.
3. **ZAOstock 2027 sponsor money.** A Waterfall pays the fixed costs first, then splits what is left between the ZAO and the festival fund.

## Steps

1. IMan signs in to the ZAO DEVZ org (passkey and the PIN Zaal sent on Discord; IMan's hands only).
2. Make the four subaccounts above.
3. Add the second signer and set the approval rule.
4. Move the first tool bill to a recurring payment and check it lands.
5. Test one Split on Base with a small amount between two ZAO wallets before using it for artists.

## Open questions for Zaal

- Which chain is home: Base (ZABAL, Hats) or Solana for WaveWarZ? Splits Treasury is EVM. WaveWarZ payouts on Solana would need a bridge or stay where they are.
- Who is the second signer?
- The approval limit.

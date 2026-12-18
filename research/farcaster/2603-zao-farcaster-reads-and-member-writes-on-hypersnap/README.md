---
topic: farcaster
type: research
status: research-complete
last-validated: 2026-11-29
superseded-by:
related-docs: "2750, 2485, 2418, 2498"
original-query: "(reconstructed) Order ORD-1099: write a follow-up to doc 2750 covering public Hypersnap node health and new-account sync, member signer and cast-write paths, public Neynar pricing comparison, and a step-by-step migration plan with rollback for each step; include everything, including member writes; plan only, migrate nothing."
tier: DEEP
---

# 2603 - The ZAO's Farcaster reads and member writes on Hypersnap

> Follow-up to [2750](../2750-hypersnap-vs-snapchain-vs-neynar-move-plan/). This document adds a current public-node check, traces what a member write entails, compares published prices, and lays out a gated migration. **Research and plan only. Nothing was migrated, configured, or written to Farcaster.**

## Decision in brief

Use Hypersnap as a candidate read source, but do not treat a responding `/v1/info` endpoint as proof that a newly registered member is present. The public haatz node answered on 29 November 2026, yet its reported FID registration count was still 3,358,375 and a direct registration-event lookup for FID 3,359,490 returned an empty event list. This reproduces the gap recorded in 2750. Until new-account parity passes, keep a second read path for new members.

Member casts can be submitted through the Farcaster protocol with a member-authorized Ed25519 app signer. Hypersnap's Neynar-shaped `POST /v2/farcaster/cast` endpoint is documented as unimplemented; the client must create and sign the protocol message and submit it to a node. Hypersnap docs describe signer records as on-chain `KeyRegistry` state and state that its managed-signer creation endpoints return 501. The ZAO must choose a member-controlled key custody and recovery design before enabling this for members.

Published-price comparison is incomplete by design: Hypersnap's public read surface requires no API key, but the fetched Hypersnap pages do not publish a per-request fee or service plan. Neynar's public developer page lists a free plan with 10M credits and Scale at $249/month for 60M credits. The dynamic Neynar pricing page itself returned no readable page text in this fetch. There is not enough public pricing evidence to calculate an equivalent workload cost or break-even point.

## Public node health and new-account sync

### Live check, 29 November 2026

I fetched `https://haatz.quilibrium.com/v1/info` directly. It returned HTTP success and JSON reporting version `0.17.22`, 914,828,389 messages, 3,358,375 FID registrations, about 800 GB, two shards, and `blockDelay: 1` on each reported shard. These are the node's own reported counters at one observation time, not an independent completeness check. The Hypersnap network page explicitly cautions that reachability does not prove archive completeness, consensus, fork agreement, or application readiness. Its displayed telemetry was itself labelled stale, with a last check on 7 November, so I use the direct endpoint response for the dated measurement and the network page for its limits. ([public node info](https://haatz.quilibrium.com/v1/info), [Hypersnap network observations](https://hypersnap.org/network))

I also fetched `https://haatz.quilibrium.com/v1/onChainEventsByFid?fid=3359490&event_type=EVENT_TYPE_ID_REGISTER`. It returned HTTP 200 with `{"events":[]}`. The number is the same sample used in 2750. That is direct evidence the node did not return that registration event on this check; it does not establish why, or prove whether the FID was registered on a different chain state. No sync SLA or per-account indexing delay was published in the pages fetched. ([registration-event endpoint](https://haatz.quilibrium.com/v1/onChainEventsByFid?fid=3359490&event_type=EVENT_TYPE_ID_REGISTER))

Hypersnap's docs describe an FID as an on-chain `IdRegistry` identity and say the node indexes custody and signer information from on-chain state. The public read API is unauthenticated and reads from local indexes. For a new member, therefore, the operational check is not merely “node is up”: create or identify the account through the existing Farcaster onboarding route, then query the FID, its identity-registration event, and its active signers on each read source. Keep fallback for a missing or empty result. The docs do not give a guaranteed time for a new registration to become visible. ([FID and index model](https://hypersnap.org/docs/concepts/fids), [public read API and node observations](https://hypersnap.org/network))

The operator guide recommends checking `docker compose ps`, `/v1/info`, and shard-height progression, then separately qualifying archive, reconciliation, indexes, and native application behavior. It states there is no fixed endpoint-start or full-readiness deadline. This is relevant if the ZAO later runs its own node; it is not a health check we performed on a ZAO machine. ([operator guide](https://hypersnap.org/run-a-node))

### Read path

The normal Hypersnap client surface is `https://haatz.quilibrium.com/v2/farcaster`. The docs show unauthenticated reads for profiles, feeds, notifications, casts, reactions, search, and channels. They also warn that some registered routes are placeholders or depend on optional indexes. Match each feature the ZAO uses against the live endpoint before switching it, and treat empty data as a parity failure where the feature expects results. ([network endpoint and API limits](https://hypersnap.org/network), [client API guide](https://hypersnap.org/docs/guides/build-a-client), [cast API reference](https://hypersnap.org/docs/reference/reads/casts))

## Member write path

Farcaster separates the custody address from the app signer. The custody address controls the FID; an Ed25519 key registered to that FID signs protocol messages such as casts, reactions, and follows. Hypersnap reads signer state from the on-chain `KeyRegistry`. Its signer creation and signed-key API routes return 501; the docs direct operators to register signers through the `KeyRegistry` and say the node will observe the key on a later block. ([FID and key model](https://hypersnap.org/docs/concepts/fids), [signer API and write limitations](https://hypersnap.org/docs/reference/reads/signers))

For a member cast, the intended client-side flow is:

1. The member connects an existing Farcaster FID using the ZAO's current sign-in flow. Sign-in and key custody are separate; this plan does not change sign-in.
2. The member explicitly authorizes an app signer for the ZAO client. The signer should be generated and stored under the member's control, with a reviewed recovery and revocation path. The app must not collect or store the member's custody private key.
3. The signer is registered to that member's FID in `KeyRegistry`. A gas-sponsored or “gasless” onboarding mechanism is not treated as available until its exact current flow, trust boundary, and revocation behavior are verified. The fetched signer reference describes direct on-chain registration; it does not document the precise ZAO-ready sponsored flow.
4. The client builds the Farcaster cast message in the protocol's protobuf format and signs it with the authorized Ed25519 signer.
5. The client submits the signed message to the node's protocol submission API, then checks the returned message and reads it back from the chosen node and an independent fallback. The prior ZAO research plan identifies `/v1/submitMessage` as the Hypersnap HTTP write route already used by ZOE; Hypersnap's current cast reference confirms that `POST /v2/farcaster/cast` is 501 and says protocol messages must be submitted to a node. Do not infer successful network propagation from an HTTP acceptance alone. ([cast write limitation](https://hypersnap.org/docs/reference/reads/casts), [client guide](https://hypersnap.org/docs/guides/build-a-client), [prior ZAO inventory and implementation findings](../2750-hypersnap-vs-snapchain-vs-neynar-move-plan/))

6. The member sees success only after read-after-write verification succeeds. If Hypersnap does not return the cast, leave the member's retry decision explicit and check the message hash on the fallback before resubmitting, to avoid duplicate or misleading success states.

This path is different from management actions such as creating a webhook or registering a mini app. Hypersnap authenticates those requests with an EIP-712 signature from the FID custody address; that does not mean the custody key should sign every cast. ([signed management operations](https://hypersnap.org/docs/concepts/authentication))

## Published cost comparison

| Option | Publicly published price fetched | What that buys | What remains unpriced or unknown |
|---|---|---|---|
| Hypersnap public reads | No per-request price was published in the fetched network/API pages. Reads are described as public and unauthenticated. | Public read API access without a Neynar API key. | No service commitment, published quota, or published per-call price found. The public node's write policy and write availability were not verified here. |
| Hypersnap self-run | No current provider quote was fetched. The operator guide gives a starting capacity requirement of 4 vCPU, 16 GB RAM, 1.5 TB storage and public IP. | Own node and control over its local copy and API. | Provider compute, storage, transfer, backup, power and operations cost. Do not reuse the old server quote in 2418 as current pricing. |
| Neynar Free | The public page labels it Free and lists 10M credits. | Read and write APIs, webhooks, hub endpoint and indexer-as-a-service are listed on the public developer page. | Per-endpoint credit burn, actual ZAO monthly usage, and overage behavior were not fetched from a readable current pricing table. |
| Neynar Scale | $249/month; 60M credits. | Higher published allowance; the page lists custom tables, data pipelines, globally distributed hub endpoints, and managed services in paid offerings. | Same workload-specific credit and overage details remain unverified. |

The Neynar figures above come from its public developer page, not an account-only estimate. I also fetched `https://dev.neynar.com/pricing`; it returned HTTP 200 but no readable text in the browser fetch, so I do not use it to claim plan terms. A numeric Hypersnap-versus-Neynar comparison would be false precision without ZAO request volumes, per-endpoint credit costs, and a current node hosting quote. ([Neynar developer plans](https://neynar.com/developer), [Neynar pricing page, unreadable in fetch](https://dev.neynar.com/pricing), [Hypersnap public endpoint](https://hypersnap.org/network), [Hypersnap operator requirements](https://hypersnap.org/run-a-node))

## Step-by-step migration plan

This is a proposal, not authorization to change production, sign transactions, or publish casts. Keep existing Neynar credentials and routes available until each read or write step has passed its acceptance gate. Record the source, timestamp, and result of every parity check.

| Step | Work and exit gate | Rollback |
|---|---|---|
| 0. Freeze the current baseline | Inventory production base URLs, read routes, write routes, sign-in flow, signer custody, quotas and error rates from authorized deployment access. Record test FIDs and cast hashes. No secrets are copied into this doc. | No production change is made. Stop the plan if the baseline cannot be measured. |
| 1. Close the new-FID parity gap | Repeat `IdRegistry` registration and user lookups on haatz and an independent current Farcaster source for several known recent FIDs. Require identity and signer results to agree before routing new-member reads to Hypersnap. The existing 3,359,490 sample currently fails on haatz. | Keep new-member reads on the existing source. Remove only any shadow-read flag added for this step. |
| 2. Shadow reads without serving them | For a narrow, read-only set of ZAO profile, feed, cast and notification requests, query Hypersnap in parallel while continuing to return Neynar results. Compare missing records, empty results, ordering, pagination and freshness. Do not log private data or API keys. | Disable shadow requests. User-facing responses remain on the previous path throughout this step. |
| 3. Canary low-risk read routes | Route one low-risk read surface at a time to Hypersnap, retaining an immediate Neynar fallback on errors, missing expected data, or parity failures. Keep a measured observation window per route; 2750 recommends seven clean days before retiring a fallback, but the fallback should remain available afterward. | Flip that route's base URL or feature flag back to Neynar. No stored Farcaster data has moved. |
| 4. Extend reads by feature | Move the remaining verified read endpoints individually. Leave unimplemented, placeholder, or index-dependent features on their current implementation until a named test demonstrates parity. Keep sign-in and notification infrastructure unchanged. | Revert only the affected endpoint/feature flag to its previous provider. |
| 5. Prove a bot write path in a test FID | Use an existing bot signer in a non-member test, submit one approved test cast through the protocol write path, and verify the hash on Hypersnap plus an independent source. Measure rejections, propagation and duplicate handling. This step does not post publicly from a member account. | Disable Hypersnap submission and return the bot to its prior writer. Keep the test cast/hash in the audit record; do not claim deletion if the protocol does not support it. |
| 6. Approve a member signer design | Before implementation, settle member consent, signer generation/storage, scope, revocation, recovery, device loss, support, and whether any sponsored `KEY_ADD` path is acceptable. Review the exact implementation and threat model. No custody key enters ZAO servers. | Do not create a signer. Continue using the existing member write route. If approval is withheld, stop at reads. |
| 7. Pilot member writes opt-in | On a small, explicitly consenting member cohort, let each member authorize an app signer, submit a clearly labelled test cast, and verify its propagation. Keep existing writes available and do not silently retry through two providers. Expand only after member-visible success and revocation drills pass. | Stop offering new signer authorizations; route future writes through the existing path. Revoke the pilot signer through the member-approved KeyRegistry flow if needed. If the signer is compromised, follow the reviewed revocation procedure immediately. |
| 8. Broaden member writes and review costs | Add members in measured cohorts. Reconcile published Neynar credits against actual ZAO request volume and collect a current self-hosting quote before deciding whether to reduce or cancel Neynar. Keep a tested fallback for new-FID lookup and write verification. | Turn off Hypersnap member-write eligibility for new sessions and use the prior writer. Existing registered app keys remain under the member's revocation controls; do not assume changing an app setting revokes them. |

## Unverified and not fetched

- Why the public haatz node omits the sampled FID 3,359,490 registration event, and the time required for a genuinely new account to appear.
- Current Hypersnap public-node write acceptance policy, service limits, SLA, and any operator-side request quota.
- The exact current gas-sponsored signer-registration flow, who pays any transaction costs, and the complete revoke/recovery UX for members.
- Neynar per-endpoint credit costs, the ZAO's actual monthly credits, and overage behavior. The public pricing page was not readable in the fetch.
- Current compute, disk, bandwidth and backup prices for a self-run node. No hosting quote is included.
- Member consent and custody design for ZAO app signers. No member write was attempted.
- Current production configuration or provider settings. No secrets, live app configuration, deployment dashboard, or member account was inspected.

## Sources and fetch record

- [Hypersnap public network observations](https://hypersnap.org/network) and [public `/v1/info` endpoint](https://haatz.quilibrium.com/v1/info), fetched 2026-11-29. The endpoint returned the JSON counters cited above; the web page's embedded observation was marked stale.
- [Hypersnap documentation hub](https://hypersnap.org/docs), fetched 2026-11-29 to locate the identity, signer, cast, and client reference pages cited above.
- [Sample FID registration-event endpoint](https://haatz.quilibrium.com/v1/onChainEventsByFid?fid=3359490&event_type=EVENT_TYPE_ID_REGISTER), fetched 2026-11-29; HTTP 200, empty events array.
- [Hypersnap FID identity and index model](https://hypersnap.org/docs/concepts/fids), [signed operations](https://hypersnap.org/docs/concepts/authentication), [signer API](https://hypersnap.org/docs/reference/reads/signers), [cast API](https://hypersnap.org/docs/reference/reads/casts), and [client guide](https://hypersnap.org/docs/guides/build-a-client), fetched 2026-11-29.
- [Hypersnap run-a-node guide](https://hypersnap.org/run-a-node), fetched 2026-11-29; operator requirements and health/readiness caveats used above.
- [Neynar public developer plans](https://neynar.com/developer), fetched 2026-11-29; Free and Scale plan figures used above.
- [Neynar public pricing page](https://dev.neynar.com/pricing), fetched 2026-11-29; HTTP 200 but no readable text, so details are UNVERIFIED.
- [Neynar public products page](https://neynar.com/products) and [Neynar API rate-limits reference](https://neynar.readme.io/reference/what-are-the-rate-limits-on-neynar-apis) were fetched during discovery; neither was used for a price claim in this document.
- The following guessed documentation paths were attempted but not accessible in the fetch tool, so no claims rely on them: `https://hypersnap.org/docs/operations/health-and-sync`, `https://hypersnap.org/docs/api/hub-api`, `https://hypersnap.org/docs/guides/signers`, and `https://hypersnap.org/docs/guides/agent`.
- [ZAO research doc 2750](../2750-hypersnap-vs-snapchain-vs-neynar-move-plan/) was read as the requested baseline; its repo inventory and previously measured implementation details are attributed to it, not re-fetched from production here.

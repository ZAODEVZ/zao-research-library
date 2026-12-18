---
topic: infrastructure
type: research
status: research-complete
last-validated: 2026-11-09
related-docs: 2440
original-query: "Deep research" + "research q storage" (Zaal DM 25088-90): techtree.qstorage.quilibrium.com
tier: STANDARD
---

# 2444 - Q Storage and the Quilibrium tech tree

> **One line:** Q Storage is Quilibrium's S3-compatible object storage. Data is encrypted and private by default, it works with the normal AWS tools, and you pay in USD terms with QUIL, wQUIL or USDC. The tech tree is a map of 304 parts of the Quilibrium stack: 73 built, 8 in progress, 223 planned, most of them copies of AWS services. Verdict: TRY one small test bucket for a public archive (e.g. ZAOstock recordings) once we see the price; SKIP moving anything core.

## What Q Storage is

| Item | Detail |
|---|---|
| What | Object storage (buckets, objects, keys), built on the Quilibrium network |
| Compatible with | Amazon S3, "highly compatible ... but not 1:1" (their docs). Works with AWS CLI, boto3, AWS SDK for JavaScript |
| Endpoint | `https://qstorage.quilibrium.com`, e.g. `aws s3 ls --endpoint-url https://qstorage.quilibrium.com` |
| Regions | One global region |
| Privacy | Encrypted in transit and at rest; buckets and objects private by default. A public bucket hands the network a key so a proxy can serve it |
| Extra | Static website hosting from a bucket |
| Ways in | QConsole (console.quilibrium.com), `qcli s3`, or any S3 client |
| Pricing | Per GB stored, per request (PUT/COPY/POST/LIST one rate, GET another), data out may cost. **No numbers in the docs**: rates only show inside QConsole |
| Pay with | $QUIL, $wQUIL or $USDC (USDC is converted to QUIL). Prices are set in USD |

## The tech tree (what the link shows)

An interactive map of every Quilibrium component and its status. We pulled the full list from the page: 304 nodes.

| Area | Built | In progress | Planned |
|---|---|---|---|
| Protocol (consensus, libp2p, hypergraph, node) | 25 | 3 (EVM shard, KLEARU encrypted ML, MetaVM RISC-V) | - |
| Cryptography (BLS48-581, bulletproofs, MPC, VDF, KZG) | 22 | - | - |
| Consumer: Quorum app (messaging, spaces, contacts) | 16 | 3 (group wallet, voice calls, video calls) | - |
| Web services | 10 | 2 | 223 |

Web services that are **built**, and the AWS service each copies:

| Quilibrium | Same as AWS |
|---|---|
| QStorage | S3 |
| QKMS | KMS (keys, backed by MPC) |
| QName | Route 53 (DNS / naming) |
| QNZM | IAM (permissions) |
| QQ | SQS (queues) |
| QPing | SNS (notifications) |

In progress: F(x) (Lambda) and Relational (RDS / Cassandra). The 223 planned ones are the rest of the AWS catalogue under codenames (EC2 as "Silent Torrent", Batch, Beanstalk and so on). That is a roadmap, not a product.

## What it means for The ZAO

- **We already pay for storage in three places** (Supabase, Vercel, Google Drive). Q Storage is only worth it if it is cheaper or gives us something those do not.
- **What it gives:** private-by-default, encrypted storage nobody can switch off, and S3 compatibility, so moving files is a config change, not a rewrite.
- **What it lacks:** published prices. Paying in QUIL also means a token on the bill.
- **Backups (doc 2440):** a second copy off Google and off our main hosts is the one place this fits naturally.

## Verdict

| # | Do | Owner |
|---|---|---|
| 1 | **TRY:** open QConsole, read the real per-GB price, and if it is fair put one archive bucket there (ZAOstock recordings or the 2440 backup copy) | IMan, after Zaal says yes to the spend |
| 2 | **SKIP:** moving app data (Supabase) or the sites (Vercel). F(x) and Relational are not finished | - |
| 3 | **WATCH:** QKMS (MPC keys) for wallet work, since we never hold private keys | - |

## Sources

- [Q Tech Tree](https://techtree.qstorage.quilibrium.com/) (node list read from the page)
- [QStorage overview](https://docs.quilibrium.com/docs/api/q-storage/overview/), [getting started](https://docs.quilibrium.com/docs/api/q-storage/user-manual/getting-started/), [pricing](https://docs.quilibrium.com/docs/api/q-storage/user-manual/pricing/), [privacy](https://docs.quilibrium.com/docs/api/q-storage/user-manual/privacy/)

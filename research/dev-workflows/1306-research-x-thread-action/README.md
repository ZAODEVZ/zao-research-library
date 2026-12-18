---
topic: dev-workflows
type: decision
status: research-complete
last-validated: 2026-10-19
superseded-by:
related-docs: ""
original-query: "GitHub Action: post a 2-part X thread when a new doc lands on main (IMan, approved by Zaal 2026-10-19)"
tier: STANDARD
---

# 1306 - X thread for new research docs: design, cost, and what X now blocks

> **Goal:** A GitHub Action in this repo that posts a two-part X thread when a new doc
> lands on main. Post 1 says a doc was added, with its title and a link. Post 2 replies
> and asks @bettercallzaal what he thinks. This is a new autonomous outbound loop, so it
> needs this doc and Zaal's approval before it posts anything.

## Decision

Ship it print-only. It goes live only when Zaal adds four repo secrets, and even then it
announces a doc only once that doc has a public copy.

| Question | Answer |
|---|---|
| Trigger | Push to `main` touching `research/**`. Only a doc `README.md` **added** in the pushed range counts (`git diff -M --diff-filter=A before..after`). Edits, renames and moves never post. |
| Which paths | `research/<topic>/<number>-<slug>/README.md`. Underscore folders (`_archive`, `_handoffs`, ...) are skipped, the same rule the collision guard uses. |
| Dedupe | A git tag `xthread/<topic>/<number>-<slug>` is pushed **before** posting. A re-run, or a second run racing the first, cannot push the tag and skips the doc. This is at-most-once delivery, the safe side for anything public. Print-only runs never create a tag, so a doc previewed now can still post later. |
| Link | Never this repo. The link is the doc's **public** page, `PUBLIC_BASE/<topic>/<number>-<slug>` (default `https://github.com/bettercallzaal/ZAOOS/tree/main/research`). The job fetches that page first. 404 = the doc is not announced. |
| Keys | `X_API_KEY`, `X_API_SECRET`, `X_ACCESS_TOKEN`, `X_ACCESS_SECRET` (OAuth 1.0a user context). If any is missing the job prints both posts and exits 0. Zaal adds them; no agent handles them. |
| Cap | At most 3 threads a run (`X_THREAD_MAX_PER_RUN` repo variable). Extra docs are listed in the log, with the `workflow_dispatch` command that posts each later. |
| PRs | A `preview` job prints the thread for docs a PR adds. It gets no secrets and a read-only token. |
| Manual | `workflow_dispatch` with `doc=<path>`, `print_only` defaulting to **true**. |

Files: `.github/workflows/x-thread.yml`, `scripts/x-thread-new-docs.py` (stdlib Python, no
install step).

## The format

```
New in ZAO Research, doc 1900: Three X posts, read for The ZAO

https://github.com/bettercallzaal/ZAOOS/tree/main/research/agents/1900-three-x-posts-second-brain-trading-repos
```

Reply:

```
@bettercallzaal what do you think?
```

The title is the doc's first `# ` heading, without its leading `NNNN - `. A long title is
cut with `...` so post 1 stays within 280 characters, with the URL counted as 23 (X wraps
every URL in t.co).

## Where the public page lives

This repo is private, so every link into it 404s for the public. Three options were weighed.

**Do the docs carry private content? Yes, some do.** Of the 15 docs added here
since 2026-08-11, the day after the library graduated (`git log --diff-filter=A` on main, read 2026-10-19):

- 1912 is a list of sales leads, and says it is "Blocked on Zaal before anyone is pitched".
- 2300 is a sponsor-target board for ZAOstock.

So announcing every new doc automatically would publish things that were not cleared to go
public. Someone has to choose to publish each doc, and that choice cannot come from this
workflow.

| Option | What exists today | Safe? | Verdict |
|---|---|---|---|
| thezao.xyz/research/slug | `https://thezao.xyz/research` returns 200, but the page is a sign-in form for the co-work tracker ("Team workspace - sign in with your password"). `/research/<slug>` returns 307. Nothing public is there. | Would need a new route, plus a way to get private-repo content to a public site, plus the same per-doc choice. | Not now. Most to build, and it collides with a route that is already in use. |
| GitHub Pages from this repo | Nothing set up. Whether Pages works on a private repo on this org's plan is UNVERIFIED (the page fetched did not say). | It publishes from the private repo, so it still needs a per-doc filter. A mistake in that filter publishes everything at once. | No. |
| **ZAOOS `research/`** | Public repo (`gh repo view`: PUBLIC). GitHub renders each doc's README at its tree URL. It already holds the pre-graduation library and still takes new docs (2681 to 2686 landed there on 2026-10-17 and 18). | Publishing a doc is a reviewed PR into ZAOOS, which runs its own secret and PII hooks. | **Pick this.** |

**How it works:** to publish a doc, open a PR in ZAOOS that copies it to the same
`research/<topic>/<number>-<slug>/` path. After that merges, the thread can link to it.

**The cost of that choice, said plainly:** today none of those 15 docs has a
public copy (each returned 404 on 2026-10-19), so the push trigger will announce nothing
until docs start being mirrored. In practice a doc that goes public after its push gets
posted with `workflow_dispatch doc=<path>`. If Zaal would rather docs go public by default,
that is a separate decision, and every doc's author would then have to write for the
public.

Because `PUBLIC_BASE` is a repo variable, a later public site (for example a public route
on thezao.xyz) only needs that variable changed. The workflow stays the same.

## What X allows now (fetched 2026-10-19)

**Endpoint and auth.** `POST https://api.x.com/2/tweets` with a JSON body `{"text": ...}`.
A reply adds `"reply": {"in_reply_to_tweet_id": "<id>"}`. The OpenAPI block on the
create-post page lists the security as `OAuth2UserToken` (scopes `tweet.read`,
`tweet.write`, `users.read`) or `UserToken` (OAuth 1.0a user context). The four secret
names above are the OAuth 1.0a set. The script signs requests with HMAC-SHA1. Its
selftest reproduces X's own worked example exactly (`Ls93hJiZbQ3akF3HF3x1Bz8/zU4=`), and
that selftest runs before every post.

**Price: posting needs paid credits.** X is pay-per-use now: "The X API uses pay-per-usage
pricing. No subscriptions". The write table:

| Action | Unit cost |
|---|---|
| Post: Create | $0.015 per request |
| Post: Create (with URL) | $0.200 per request |
| Post: Create (summoned) | $0.010 per request |

The changelog (Apr 16, 2026) gives the date: "Posts containing a URL are **$0.20** per Post
(summoned replies remain **$0.01**)".

One thread is post 1 (has a URL, $0.20) plus post 2 (no URL, $0.015, or $0.01 if X counts
it as summoned). That is **about $0.21 to $0.22 a doc**. The cap of 3 a run puts the most
one run can spend at about $0.65. 15 docs were added here between 2026-08-11 and 2026-10-19, about 10 weeks. If every one of those had been public, that would be about $3.20 in total.

Credits are bought in advance in the Developer Console (console.x.com). A first purchase on
a new account earns a one-time $20 in free credits, and the first auto-recharge is matched
up to $50 (free-credits page; "Adding a card on its own no longer qualifies (updated
October 13, 2026)"). The **minimum purchase amount is UNVERIFIED**: it was not on any page
fetched. The money decision is Zaal's.

Rate limit: `POST /2/tweets` is 10,000 per 24 hours per app and 100 per 15 minutes per user
(rate-limits page). This workflow posts at most 6 times a run.

**The big risk: X restricts programmatic replies and @mentions.** From the changelog
(Feb 23, 2026) and X's announcement "X API v2 Update: Addressing LLM-Generated Spam":

> replies via the API will only be permitted if the replier has been explicitly summoned
> by the original post's author

> In replies to conversations you are part of, you may only @mention and quote users who
> are already participants in the thread.

These rules apply to "legacy Free, Basic, Pro subscriptions, and Pay-per-use packages", so
to every tier short of Enterprise. A developer forum thread (devcommunity.x.com topic
258356) shows the error text, "Creating posts with @mentions is not allowed for your access
package." An X staff reply there on 2026-03-02 says the team "has chosen to temporarily
relax some of the recent changes (specifically around @mentions in normal posts)". That
covers mentions in normal posts. It does not cover mentions in replies.

What this means for post 2:

- **A reply to the account's own post.** Whether X counts this as "summoned" is UNVERIFIED.
  Neither the announcement nor the docs mention self-replies, and the announcement thread
  has no answers.
- **`@bettercallzaal` in the reply.** This is allowed only if he already takes part in the
  thread. If the posting account is not @bettercallzaal, and post 1 does not mention him,
  X's rule as written blocks it.

So **the account that posts is a decision, and it decides whether post 2 works.** If the
account is @bettercallzaal, he is in the thread and the mention rule is met. If it is
another ZAO account, the likely fix is to put @bettercallzaal in post 1, which is a normal
post where mentions are relaxed for now. The script treats a failed post 2 as a loud
failure: the job goes red, and the log keeps post 1's URL so nobody has to guess what went
out. Until the first live run, this whole risk is a prediction from X's published rules,
not something we have measured.

## Failure modes

| Failure | What happens |
|---|---|
| Any secret missing | Print-only: both posts go to the log, exit 0, no tag. |
| Doc has no public page (404) | Not announced. The log says "LIVE WOULD SKIP". |
| Public-page check cannot run (network) | Not announced, same as a 404 (fail closed). |
| Same doc pushed twice, re-run, or racing runs | The tag already exists, so the doc is skipped. The `concurrency` group also runs jobs one at a time. |
| X rejects post 1 with a 4xx | X refused it, so nothing was created. The tag is released so a re-run can try again. The job goes red. |
| Post 1 gets a 5xx, or no response (timeout) | A 5xx can be a gateway timeout in front of a post that went out, so a post may exist. The tag is **kept**, so nothing double-posts. The log says to check the account and delete the tag before retrying. The job goes red. |
| Post 2 (reply) fails | Post 1 stays up. The job goes red and logs post 1's URL. No automatic retry. |
| Big batch push (IMan's PR #2 added 14 docs in one push) | The first 3 public docs post. The rest are listed with their dispatch command. |
| Index-bot commits | They carry `[skip ci]` and only edit existing files, so they never trigger this. |
| Workflow edited on a PR | The PR's own copy runs only in `preview`, with no secrets and a read-only token. |
| Out of X credits | X returns an error on post 1, which is handled like any other rejection. |

**Not covered:** `workflow_dispatch` only works once the workflow file is on the default
branch ("This event will only trigger a workflow run if the workflow file exists on the
default branch", GitHub Actions events reference). So this PR is tested through its
`preview` job. The dispatch test runs after merge.

## Cost besides X

The job takes well under a minute of Actions time each time a docs push lands on main.
This repo is private, so those minutes count against the org's allowance. The hygiene,
index and collision workflows already run on every PR here.

## Sources

All fetched 2026-10-19 with `curl` as raw markdown (docs.x.com serves `<page>.md`) or as
raw JSON. No WebFetch summaries were used.

| Source | Method | Result |
|---|---|---|
| https://docs.x.com/x-api/posts/create-post.md | curl raw markdown (OpenAPI block) | FULL |
| https://docs.x.com/x-api/posts/manage-tweets/introduction.md | curl raw markdown | FULL |
| https://docs.x.com/x-api/getting-started/pricing.md | curl raw markdown | FULL |
| https://docs.x.com/x-api/getting-started/free-credits.md | curl raw markdown | FULL |
| https://docs.x.com/x-api/fundamentals/rate-limits.md | curl raw markdown | FULL |
| https://docs.x.com/fundamentals/authentication/oauth-1-0a/creating-a-signature.md | curl raw markdown; worked example reproduced in the selftest | FULL |
| https://docs.x.com/changelog.md | curl raw markdown (Feb 23 and Apr 16, 2026 entries) | FULL |
| https://devcommunity.x.com/t/257909.json | Discourse JSON, the announcement | FULL |
| https://devcommunity.x.com/t/258356.json | Discourse JSON, the mention-error thread with staff replies | FULL |
| https://docs.github.com/.../events-that-trigger-workflows | docs.github.com article API, raw | FULL |
| https://docs.github.com/.../what-is-github-pages | docs.github.com article API | PARTIAL: private-repo plan rules not in the body |
| https://thezao.xyz/research | curl, tags stripped | FULL: sign-in page |

## Open for Zaal

1. **Which X account posts?** The answer decides whether post 2's @mention is allowed (see
   above).
2. **Buy X credits?** About $0.21 a doc. The minimum purchase is UNVERIFIED.
3. **Add the four secrets** in repo Settings, Secrets, Actions. Until then it stays
   print-only.
4. **Public by mirror** (this doc's pick) **or public by default?**

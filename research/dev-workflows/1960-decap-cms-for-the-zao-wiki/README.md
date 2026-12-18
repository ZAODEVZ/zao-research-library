---
topic: dev-workflows
type: research
status: research-complete
last-validated: 2026-10-27
superseded-by:
related-docs: "1950, 1954"
original-query: "Zaal, DM 22476-22477: 'Research' + 'just thinking of ease of use, first. Decap CMS maybe https://decapcms.org/' (for the ZAO Wiki)"
tier: STANDARD
---
# 1960 - Decap CMS for the ZAO Wiki: does it make editing easier?

**Verdict: WAIT. Who: IMan, if the trigger below happens. Decap fits the wiki technically, but today it adds a website, a login server and a GitHub app to set up and keep alive, and it gives Zaal nothing GitHub's own editor and Muse don't already give him. Revisit the day someone who is not on GitHub needs to edit the wiki, or the day the wiki becomes a public website.**

From IMan, Tue 27 Oct 2026.

## What Decap is

A free, open-source (MIT) editing screen for content that lives in a Git repo. You add one `admin/` page and one `config.yml` to a website; editors open `yoursite.com/admin`, log in, and get a list of pages and a word-processor-style editor. Saving makes a commit (or, with "editorial workflow", a draft pull request that is merged when approved). Active project: about 19.4k GitHub stars, release 3.17.3 on 26 Oct 2026.

## How the ZAO Wiki is set up today

`ZAODEVZ/zao-wiki` is a **private repo of plain Markdown files**, no website: `01-the-zao/`, `02-lanes/`, `03-bots-and-ai/`, `04-people/`, `05-where-things-live/`, plus `_templates/page.md`. Zaal pairs it with his Notion through Muse.

## What editing would look like for Zaal with Decap

1. Open the wiki's admin page in the browser and log in with GitHub.
2. Pick a section (for example "Bots and AI"), pick a page or press "New".
3. Type in a rich-text box with a live preview, press Publish (or "Save draft" for review).

That is easier than editing Markdown by hand. The catch is everything that has to exist first.

## What we would have to build and keep running

| Needed | Why | Effort |
|---|---|---|
| A website that serves `/admin` | Decap is a web page; the wiki has no site today | Small (a Vercel project) |
| A GitHub OAuth app + a small auth server | GitHub logins need a server. Decap's docs point to Netlify's service, a community serverless function (one runs on Vercel), or the paid hosted "Decap Turbo" | Medium, and one more thing that can break |
| Every editor with push access to the repo | The GitHub backend only lets people in who can push | Fine for Zaal and IMan; blocks anyone without a GitHub account |
| A `config.yml` listing each section and its fields | So Decap knows the folders | Small |

The way to let people edit **without** GitHub accounts is Git Gateway with Netlify Identity, which means moving the wiki's hosting onto Netlify. Not worth it for a two-editor wiki.

## The lowest-overhead check (Zaal, 26 Oct; doc 1950)

What does Decap do that we can't already do? For Zaal today: almost nothing.

- **GitHub's own editor:** open any page on github.com, press the pencil, edit, commit. No setup, Zaal already has access.
- **Muse and our agents** write and update pages from Zaal's Notion and from chat, which is the edit path he is already using.

Decap only wins when non-technical people need a friendly editor, or when the wiki is published as a site anyway (then `/admin` is one folder on top).

## If the trigger happens: the plan

1. Publish the wiki as a small static site on Vercel (it is Markdown already).
2. Add `admin/index.html` and `admin/config.yml` with one folder collection per section and `publish_mode: editorial_workflow`, so every edit arrives as a PR we can check.
3. Deploy a community Vercel OAuth function for GitHub login.
4. Test with Zaal: one new page, one edit, one draft approved.

## Sources

- Decap CMS: https://decapcms.org/
- GitHub backend (push access, auth server): https://decapcms.org/docs/github-backend/
- Git Gateway (editors without repo access, via Netlify Identity): https://decapcms.org/docs/git-gateway-backend/
- External OAuth clients (community auth servers, incl. Vercel serverless): https://decapcms.org/docs/external-oauth-clients/
- Editorial workflow (drafts as pull requests): https://decapcms.org/docs/editorial-workflows/
- Releases: https://github.com/decaporg/decap-cms/releases

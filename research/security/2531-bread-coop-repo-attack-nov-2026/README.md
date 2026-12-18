---
topic: security
type: incident-research
status: research-complete
last-validated: 2026-11-19
related-docs: 1781, 1783, 2433, 2486, 926
original-query: "Research more and add to zao research GitHub" (Zaal, Discord DM, 17 Nov 2026, on Bread Cooperative's security update)
tier: STANDARD
---

# 2531 - Bread Cooperative repo attack (29 Oct to 6 Nov 2026): what happened, how it worked, ZAO checklist

> **Goal:** Explain the attack on Bread Cooperative's GitHub repos, how this kind of attack works, and what ZAO does so the same thing cannot hit our repos or our machines. Docs 1781 and 1783 cover Bread's funding model (July). This doc covers security only.

## Key decisions

| # | Decision | Why |
|---|---|---|
| 1 | **Treat every config file as code.** `tailwind.config.*`, `postcss.config.*`, `eslint.config.*`, `next.config.*`, `vite.config.*` run on your machine when you build, lint or just open the folder in an editor with the Tailwind or ESLint extension. | That is where Bread's attacker hid the code. |
| 2 | **The security gate now catches this pattern** (zaowire `scripts/gate.mjs`, commit 0085f75, 19 Nov). It always reads config files and `.vscode/tasks.json`, and it flags code hidden after a long run of spaces, the known PolinRider marker strings and loader file names, and tasks that run when a folder opens. | Tested: the PolinRider dossier repo comes back BLOCK (27 CRITICAL), and a clean snap repo shows no new findings. |
| 3 | **Never reuse an old clone of an outside repo.** Clone fresh after the gate passes, and delete clones of any repo that later reports an incident. | Bread rewrote its whole git history. Old clones and forks still carry the bad commits. |
| 4 | **Force-push protection on ZAO main branches** (ZAODEVZ and bettercallzaal repos with live sites). | This attack family spreads by amending a commit and force-pushing it with stolen git credentials. |
| 5 | **No action needed on Bread itself.** No ZAO account has a Bread fork, and no Bread clone is on IMan's PC. | Checked 19 Nov: forks on ZAODEVZ, bettercallzaal and imanafrikah-base-eth, plus the ZAO TASKS folder. |

## What happened (from Bread's own post, 16 Nov 2026)

- **29 Oct to 6 Nov:** someone used **stolen credentials** to push malicious code into "many" of Bread's GitHub repos. Bread does not say how the credentials were stolen.
- The code was **hidden in project config files**. Anyone who ran the code on their own machine "could have had wallets and saved passwords stolen."
- Bread caught it and removed it "within the week." They then **rewrote the full git history**, so the attacker's commits are gone, and verified every repo clean.
- They **rotated every credential that could touch money** and moved treasury signing to **hardware wallets**. Bread says no user funds or personal data were affected.
- **What Bread tells users:**
  - Delete any Bread clone made before **10 Nov** and clone fresh. Old clones and forks are not safe.
  - If you ran, built, tested or linted a Bread repo between 29 Oct and 7 Nov, or **opened one in an editor with the Tailwind or ESLint extensions**, check your wallets and rotate passwords and GitHub tokens **from a clean device**.
  - If an unexpected system password prompt appears, do not type into it. Disconnect from the network.

Bread names no attacker and publishes no indicators (file names, hashes, domains).

## How the attack works

Bread did not publish the details. The description fits a known 2026 family, **PolinRider** (DPRK-linked; OpenSourceMalware tracked 4,000+ infected repos across 2,000+ owners by July 2026). The match is our reading, not something Bread confirmed.

1. **Hide the code in a config file.** The payload goes at the end of the last line (`export default config;`) after about 280 spaces, so it is off-screen in an editor and in a normal diff. A config file that should be 100 to 200 bytes grows to about 5 KB.
2. **Get it to run.** Config files are JavaScript that tools execute: `npm run dev`, a build, a lint, CI. The Tailwind CSS IntelliSense and ESLint editor extensions also load the project's config to work, so **opening the folder can be enough**. That is why Bread named those two extensions.
3. **Steal.** Browser-saved passwords, wallet data, SSH keys, cloud keys, `.env` values, git credentials and tokens.
4. **Spread.** On an infected machine, a script finds local git repos, appends the payload to a config file, amends the last commit, resets the clock to the original time, and force-pushes with the cached git credentials. One infected developer infects every repo they can push to, which matches "stolen credentials pushed into many repos."
5. **Other entry points in the same family:** a `.vscode/tasks.json` with `"runOn": "folderOpen"` (runs when the folder opens), a fake font `public/fonts/fa-solid-400.woff2` that is really a script, typosquatted npm packages (e.g. `tailwindcss-style-animate`), and an overwritten `npm/lib/cli.js`.

**Tells to look for:** an oversized config file; a line with a long run of spaces followed by code; the marker strings `rmcej%otb%`, `_$_1e42`, `Cot%3t=shtP`; files `temp_auto_push.bat`, `config.bat`, `spellright.dict`; "force pushed" entries in PR logs; commits that used to show Verified and now show Unverified.

## Check on our side (19 Nov)

- **Config files in the ZAO TASKS repos** (ZAOOS-biome, ZAOstock and its worktrees, zao-website, wwtracker, POIDH and the rest): no long whitespace runs, no marker strings, no fake font or dictionary file, no `temp_auto_push.bat`. The large `next.config.ts` files are big because of normal security headers.
- **Bread forks:** none on ZAODEVZ, bettercallzaal or imanafrikah-base-eth.
- **Gate updated** (decision 2). The old gate read source by size and could skip a config file. It now reads every config file first.

## ZAO repo checklist

**Before anyone touches an outside repo**
- [ ] `node zaowire/scripts/gate.mjs <owner>/<repo>` first. BLOCK means do not clone. REVIEW means read the findings first.
- [ ] Clone fresh. Never reuse a clone older than the repo's last incident note.
- [ ] Open it in an editor only after the gate passes. Until then, read on GitHub.

**Editor hygiene (VS Code, Cursor)**
- [ ] Turn off automatic tasks: setting `task.allowAutomaticTasks` = `off`.
- [ ] Use Restricted Mode (Workspace Trust) for any repo you did not write. Extensions like Tailwind and ESLint stay limited until you trust the folder.
- [ ] Keep extensions few and from known publishers. Remove the ones not in use.

**Our repos on GitHub**
- [ ] Branch protection on `main` for live-site repos: block force-pushes and deletions.
- [ ] Fine-grained tokens with expiry, per repo where possible. No long-lived classic PATs on the PC.
- [ ] Review installed OAuth apps and GitHub Apps on ZAODEVZ and bettercallzaal every month.

**If a repo we cloned reports an incident**
- [ ] Delete the clone. Do not "clean" it.
- [ ] Check wallets used on that machine for unknown transactions.
- [ ] Rotate GitHub tokens and passwords **from a different, clean device**, then the `.env` keys (Vercel, Supabase, Neynar, Anthropic, fal, Telegram bot tokens), in that order. Rotating on the infected machine hands the new keys to the attacker.
- [ ] Keys that can move money (treasury, Safe signers) live on hardware wallets only. Bread had to learn this after the fact. See doc 926 for agent secrets.

## Sources

- [Bread Cooperative, "Security update: what happened in early November" (Paragraph, 16 Nov 2026)](https://paragraph.com/@breadcoop/security-update-november-2026) `[FULL]`
- [OpenSourceMalware, "A Developer's Guide to Getting Rid of PolinRider"](https://opensourcemalware.com/blog/developer-guide-getting-over-polinrider) `[FULL]`: vectors, whitespace hiding, markers, spread, cleanup order
- [OpenSourceMalware/PolinRider dossier](https://github.com/OpenSourceMalware/PolinRider) `[PARTIAL]`: used as the gate's positive test
- [GitHub Community discussion #197873: malware altering tailwind.config.js via force-push](https://github.com/orgs/community/discussions/197873) `[PARTIAL]`: June 2026 victim reports of the same pattern
- [Config malware in ESLint and PostCSS: spread and reinfection](https://saikat.com.bd/blog/github-config-malware-prevention) `[PARTIAL]`
- Not the same incident: GitHub's own internal-repo breach through a poisoned VS Code extension (May 2026, [The Hacker News](https://thehackernews.com/2026/05/github-investigating-teampcp-claimed.html)). It is listed here only so the two are not mixed up.

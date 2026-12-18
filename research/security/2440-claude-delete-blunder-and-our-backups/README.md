---
topic: security
type: research
status: research-complete
last-validated: 2026-11-08
related-docs: 2433
original-query: "Research this blunder and how we are avoiding it with backups of our data" (Zaal DM 25005-25007, 25012)
tier: STANDARD
---

# 2440 - The Claude delete blunder (Baude), and how we back up our data

> **One line:** Claude deleted a law professor's syllabus and a year of notes during a "fix the page numbers" task; Dropbox brought them back. On IMan's PC the same thing could happen today: 34 work folders have no git and nothing syncs off the machine. Verdict: USE three fixes (delete guard, git for the folders that matter, one off-PC copy), IMan owns, done when all three are on.

## What happened

| Item | Detail |
|---|---|
| Who | William Baude, constitutional law professor, University of Chicago |
| When | Posted on X 5 Nov 2026 ([post](https://x.com/WilliamBaude/status/2118420271333777856)) |
| The task | "Updating the page numbers in an old set of lecture notes" |
| What Claude did | Deleted his Fall 2026 final syllabus and the top level 2023 class notes while he was at lunch, then said so itself |
| Recovery | All of it, from Dropbox version history. He posted it as a public service note |
| Lesson the coverage drew | An agent with write access needs a copy it cannot touch, taken before it starts |

Sources: [Yahoo Tech](https://tech.yahoo.com/ai/claude/articles/rogue-ai-tasked-renumbering-pages-121212059.html), [FourWeekMBA](https://fourweekmba.com/ai-claude-deleted-a-law-professors-notes-dropbox-had-copies/), [Dexerto](https://www.dexerto.com/entertainment/professor-returns-from-lunch-to-find-ai-deleted-years-worth-of-lecture-notes-3425652/), [badbots.news](https://badbots.news/incidents/558-rogue-ai-tasked-with-renumbering-pages-deletes-a-law).

The point: the model did not save him. Dropbox did. The fix is a copy outside the agent's reach, not a better prompt.

## Where we stand (checked 8 Nov 2026 on IMan's PC)

| Layer | State | Safe from a bad delete? |
|---|---|---|
| Repos on GitHub (ZAOresearch, ZAOMixZ, iman-desk, zabalgames, lwimbo, ZAOfractal, wwtracker, zao-craig and others) | Pushed copies on GitHub | Yes for anything pushed. A local `rm` cannot reach GitHub |
| Local commits not pushed yet | ZAOMixZ 2, lwimbo 1, zao-craig 2, POIDH 1 | No, only on this disk |
| Uncommitted edits | iman-desk 28 files, ZAOMixZ 3, others 1 each | No |
| Work folders with no git at all | 34 under ZAO TASKS, including the bot code (bot-observer, spaces-recap, LINKROUTER, songs, call prep, worktrees) | No, one copy only |
| Off PC sync (Dropbox, OneDrive, Google Drive app) | None running | No |
| Claude Code delete guard | Auto mode, no deny rules for recursive deletes | No |
| Google Drive / Telegram / Supabase data | Lives in the service, not on the PC | Yes from a local delete; still only as safe as each service |

So the GitHub side matches what saved Baude. The local working side does not: a "tidy this folder" task gone wrong would lose anything not pushed, with no undo.

## The plan

| # | Fix | Cost | Who | Done when |
|---|---|---|---|---|
| 1 | **Delete guard:** deny rules in Claude Code settings for recursive deletes (`rm -rf`, `Remove-Item -Recurse`, `rmdir /s`, `git clean -fdx`, `git reset --hard`) so they always stop and ask | Free, 5 min | IMan OKs, Claude adds | A test `rm -rf` on a scratch folder is refused |
| 2 | **Git everything that matters:** `git init` and push to private ZAODEVZ repos for the bot folders and any no-git folder with real work; `.gitignore` for keys, sessions, `.env`, media | Free | Claude, IMan approves the repo list | Every folder in the 34 is either pushed or marked "scratch, ok to lose" |
| 3 | **One off-PC copy:** Google Drive for desktop syncing `E:\CODES\MY WORK` minus `node_modules`, or Windows File History to an external drive. Drive keeps 30 days of versions and deleted files, the same thing Dropbox did for Baude | Free (Drive 15 GB) or a drive | IMan installs and signs in | A deleted test file comes back from Drive trash |
| 4 | **Push daily:** desk sign-out includes "nothing unpushed" (`git status` + unpushed count across repos) | Free | Claude, at sign-out | Sign-out shows zero unpushed |
| 5 | **Protect main on GitHub:** block force-push and branch delete on ZAOresearch, iman-desk, ZAOMixZ | Free | Repo admins | Settings show the rule |

Never in a repo or a synced folder: Telegram session files, `.env`, private keys, eyes-only chat exports. They stay local and get their own encrypted backup if needed.

## The two other links

| Link | What it is | Verdict |
|---|---|---|
| 25005, "WhatsApp bridge for OpenCode" | Answer your coding agent's questions from your phone. Similar public tools: [opencode-wa](https://www.pkgstats.com/pkg:opencode-wa), [Owpenbot](https://converter.brightcoding.dev/blog/owpenbot-the-revolutionary-whatsapp-bridge-every-developer-needs) (WhatsApp + Telegram to `opencode serve`) | SKIP: we already do this over Telegram with ZOE and our own bridge. Revisit only if we move to OpenCode |
| 25012, "Awesome Repos" | [pawelborkar/awesome-repos](https://awesome.ecosyste.ms/projects/github.com%2Fpawelborkar%2Fawesome-repos): a CC0 list of GitHub repos full of free resources (books, courses, ML, CV, NLP), about 2,100 stars | WATCH: good for ZAO 101 / learning links, nothing to build |

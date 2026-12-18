---
topic: zaal-links-1-2-nov-snapdiff-video-to-skill-defi-notion
type: research
status: draft
last-validated: 2026-11-02
related-docs: [1991, 1992, 1998]
original-query: "Zaal DM 23308-23311 (Notion), 23314-23315 (snapdiff), 23326 (X: video-to-skill), 23329 (Reddit: Defi)"
tier: standard
---
# 1999 - Zaal's links, 1 to 2 Nov: snapdiff, video-to-skill, Defi, and where we stand on Notion
**Verdict:** Test video-to-skill on one tutorial. Watch snapdiff until the Hypersnap fork is live, then run it on ZAO's FIDs. Skip Defi for ZAO work. Notion: Zaal's workspace with Muse is the record, the ZAO Wiki repo is up, and info@thezao.com already has a Notion login.
From IMan, 2 Nov 2026

Stars and licenses from `gh api` on 2 Nov 2026. Calls: USE, TEST, WATCH, SKIP, as in docs 1991 and 1992.

## DM 23315: schmrdty/snapdiff
- https://github.com/schmrdty/snapdiff. 2 stars, MIT, TypeScript, last push 30 Oct 2026.
- What it is: a read-only comparator for two Farcaster nodes, Snapchain and Hypersnap. It asks both for the same casts, diffs them by message hash, and tags every gap with a cause: sync lag, relay filtered, version rule, pending, or unexplained. Only "unexplained" means a cast that both networks accept but one never got. It also records shard stalls (one shard of one node stops advancing, so those users' posts vanish from that node).
- Why it exists: Hypersnap is forking off Snapchain with its own validators. After the fork, casts cross only through a relay, and the relay filters by message type and by where the FID is registered.
- Runs without your own node: public endpoints are listed (Neynar for Snapchain with an API key, haatz.quilibrium.com for Hypersnap). Dashboard on localhost:8787, daily report hashed for attestation.
- **WATCH, then TEST.** ZAO posts to Farcaster (the /zao channel, ZAOOS auto-casts, Fractal results). After the fork we need to know whether ZAO casts land on both networks. The test is small: ZAO's FIDs in `watch-fids.txt`, the two public endpoints, run for a day, read the "unexplained" count. Nothing to do before the fork; today both nodes follow the same validators and the tool reports zero diffs.

## DM 23326: X post from CY160909, brenoepics/video-to-skill
- Post (in Chinese): "AI can now learn operations from watching video", pointing at https://github.com/brenoepics/video-to-skill. 109 stars, MIT, last push 2 Nov 2026, site https://v2s.dev.
- What it does: give it a YouTube link or a video file; it transcribes the narration, reads the screen frames, writes the steps in order with timestamps and the frame as evidence, tries the steps in a sandbox, and installs the result as a skill for Claude Code, Codex, Cursor and Copilot. Steps it could not verify are marked, not guessed. Feed it a second video on the same task and the skill merges instead of being replaced.
- Install is one line, `npx skills@latest add brenoepics/video-to-skill`. First run downloads ffmpeg, yt-dlp and the speech models, shows the list first, and checks fingerprints. Windows 10 is supported. No account or API key.
- Limits: 109 stars and a week old; it executes downloaded binaries; the sandbox step needs a sandbox on the machine or the skill is marked unverified. Test on the PC, never on a bot box.
- **TEST.** First video: the Thomas Frank "Notion Databases" course Zaal sent on 31 Oct (doc 1992), since Zaal asked about Notion again this week. Second: one FL Studio tutorial, so the FL Studio course app (doc chain for Zaal's lessons) gets real steps. Keep it if the first skill's steps are usable without rewriting.

## DM 23329: Reddit r/MacStack, "Meet Defi, a fast scrolling window manager for Mac"
- Reddit could not be opened from this machine (blocked three ways), so this is from the repo and its releases. https://github.com/qeude/Defi. 113 stars, MIT, created 1 Aug 2026, last push 2 Nov 2026, latest release v0.7.0.
- What it is: a scrolling, tiling window manager for macOS in the style of Niri. Windows sit on one horizontal strip, columns stack and resize, it keeps its own virtual workspaces, and it has a Unix-socket CLI. Apple silicon only, the newest releases say macOS 26 or later, installs with `brew install --cask qeude/tap/defi`, needs Accessibility permission, still alpha.
- **SKIP for ZAO.** A personal desktop tool for Zaal's Mac, nothing for the team or the apps. IMan is on Windows. If Zaal tries it: alpha software that holds Accessibility permission over every window, so not on the machine that runs the stream or the wallets.

## DM 23308-23311: Notion, what we have and what we do not
Zaal asked three things: what our research on Notion is, whether IMan can log in, and (23307) to fold it into the database work.

**The record**
- 28 May 2026 (DM 9052-9076): Zaal shared the ZABAL Games Command Center Notion page and said he was getting the Notion MCP up "so we can just put all the info on Notion".
- 27 Oct 2026 (DM 22454-22461): Zaal: "we should make a ZAO Wiki in Notion", "I also have a Notion already going and working with Muse on", "I'll have Muse take over once repo is up and it's paired with Notion". IMan: the repo is the center, the wiki goes to Zaal's Notion through Muse.
- 27 Oct 14:15Z: https://github.com/ZAODEVZ/zao-wiki created (private), five sections: the ZAO, lanes, bots and AI, people, where things live, plus templates. Nothing pushed since the same day.
- 31 Oct (DM 23100, doc 1992): the Thomas Frank "Notion Databases" course, 49 minutes; the useful parts are relations and rollups, linked databases and the dashboard view. Call was WATCH, then decide.
- No numbered research doc is about Notion itself. The 20 grep hits in the library are passing mentions.

**The login**
- info@thezao.com already has a Notion account: the inbox holds a signup code, a "Join your team on Notion" invite, and two "new device logged in" notices. So Zaal's workspace invited the ZAO address at some point.
- Signing in is "Continue with Google" with the ZAO Google account on https://app.notion.com/login. IMan does that click himself; the agent does not hand a Google login to a third-party site.

**Notion plans, read 2 Nov 2026 (https://www.notion.com/pricing)**
- Free: unlimited pages and blocks for one member, a block cap once a second member joins, 5 MB per upload, 7 days of page history, up to 10 guests. Notion AI is only a trial on Free and Plus.
- Plus $10 per member, Business $20 per member (annual billing saves up to 20 percent), Enterprise custom. Custom Agents cost $10 per 1,000 credits after a free trial.
- For a two-person ZAO workspace with Muse writing into it, that is Plus or Business for two seats, so $20 to $40 a month. By the lowest-overhead rule (Zaal, 26 Oct) that only makes sense if Notion does something the repo plus Muse cannot.

**Call: USE Zaal's existing workspace, do not build a second one.** The wiki content lives in zao-wiki (GitHub, free, versioned); Muse mirrors it into Zaal's Notion. The database research in doc 1998 is about app data (Postgres), not team notes, so Notion is not a candidate there. Next step on Notion is one: IMan signs in with info@thezao.com and confirms which workspace the invite belongs to.

## Sources
- gh api repos/schmrdty/snapdiff, repos/brenoepics/video-to-skill, repos/qeude/Defi (2 Nov 2026)
- snapdiff README; video-to-skill README and v2s.dev; qeude/Defi releases v0.2.0 to v0.7.0
- X post https://x.com/cy160909/status/2116820754734170427 (text via fxtwitter)
- Zaal DM 9052-9076, 22454-22461, 23100-23103, 23302-23329; info@thezao.com inbox (Notion's own sign-up and device emails)
- Notion pricing https://www.notion.com/pricing (2 Nov 2026)

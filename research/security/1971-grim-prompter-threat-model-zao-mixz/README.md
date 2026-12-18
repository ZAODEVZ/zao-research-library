---
topic: security
type: research
status: research-complete
last-validated: 2026-10-29
superseded-by:
related-docs: "1956, 1961, 1968"
original-query: "Zaal, DM 22807-22808 (29 Oct 2026): Grim Prompter (jmanico/grim-prompter, free threat-modeling skills), 'Point this at our githubs'"
tier: STANDARD
---
# 1971 - Grim Prompter on our GitHubs: ZAO MixZ first

**Verdict: USE Grim Prompter (MIT, prompts only, no code to run). First run, ZAO MixZ: 1 thing to fix before the next stream, 2 to fix this week, 1 to watch. The other ZAO repos come next, one per doc.**

From IMan, Thu 29 Oct 2026.

## The tool
- **jmanico/grim-prompter** by Jim Manico (OWASP): 113 stars, MIT, updated 28 Oct. Plain Markdown prompts: 36 architecture checklists (web, API, payments, smart contracts, agentic AI...), 29 methods (STRIDE, PASTA, LINDDUN...), and a Claude Code skill (`/threat-model`).
- Nothing to install or run. The agent reads your repo read-only and writes a report.
- Its full output is a big JSON model. This run used its **quick web** checklist (its 8 web checks plus the STRIDE-style lenses) against the code by hand, and writes the result in plain words. The full JSON run and its deep six-stage mode were **not** done.

## ZAO MixZ, reviewed at main 07ca0f0 (bettercallzaal/ZAOMixZ)

### 1. Fix before the next stream: the control link can end up on the broadcast
- On **/stream**, pressing **A** shows the phone panel on top of the stream page (StreamView.js, mixz.css `body.stream-view.stream-admin #remote-panel`). That panel draws a **QR code of the full control link** (RemoteLink.js, `remoteUrl` + `remote-qr`).
- /stream is the page that gets screen-shared to Restream, YouTube and Twitch. If A is pressed while live, every viewer can scan it.
- What a stranger gets: they join as a **viewer at once with no approval** (watch + listen to the mix). To DJ they must be allowed at the desk, but **they choose the name the desk shows** (`msg.name`, up to 40 characters), so the request can read "Zaal iPhone". One tap on allow and that phone is remembered for good (`mixz-remote-allowed`). The link token never changes unless a new link is made.
- Harm: someone else plays anything on Zaal's stream, including songs YouTube will claim, or stops the music.
- Fix (proposed): never draw the link or QR inside stream view, show only "admin: N phones"; mark every allow request "unverified name" with its device id; a one-tap NEW LINK that also clears the allowed list.

### 2. This week: outside scripts with full page access
- index.html loads wavesurfer (4 files) from unpkg as **`wavesurfer.js@7`**, a moving version with no integrity check. RemoteLink also loads qrcode-generator from unpkg (that one is pinned, 1.4.4).
- Any script on the page can read localStorage, where the **phone link token and the Spotify tokens** live (AgentSecrets.js lists them).
- If that npm package or unpkg is ever hijacked, the attacker owns the desk and those tokens.
- Fix (proposed): copy the 5 files into web/vendor (the service worker caches them anyway), or pin exact versions with integrity hashes.

### 3. This week: the feedback form has no rate limit
- /api/feedback forwards every POST to Zaal's Telegram and/or opens a GitHub issue. The only guard is a hidden honeypot field (api/feedback.js); there is no per-sender limit.
- Harm: a script can flood Zaal's Telegram and the repo's issues.
- Fix (proposed): a per-IP limit (a Vercel firewall rate-limit rule needs no code) and a cap per hour.

### 4. Watch: chat words the filter blocks still show in the CHAT panel
- player.js `_onStreamChatMessage`: the block list only stops a line becoming a stream event. The CHAT panel itself prints every line as typed (safely, as text, so no script runs).
- Only matters if the CHAT panel is ever on screen during a stream.

### What held up
- The phone link: a 128-bit random token, every message sealed with AES-GCM from a key made from it; the relay only sees scrambled bytes (RemoteLink.js).
- Chat, song titles and artist names are put on the page as text or escaped (`esc()`), so a song title cannot run code.
- Agent messages are checked for anything shaped like a token before they leave (AgentSecrets.js).
- Secrets (Telegram and GitHub tokens) live in Vercel env, not in git.

## Not done in this run
- The full Grim Prompter JSON model, its deep mode, and any live test. Fixes 1-3 are proposals; none were tested against the running site.
- The other ZAO repos. Next, in this order: iman-desk, ZAOstock, the bots (RewindZ, PlugZ, ZOE link), ZAO website.

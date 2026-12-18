original-query: "research" (Zaal, DM 26083-26084, 13 Nov 2026, with https://termius.com/)
tier: STANDARD
---

# 2497 - Termius: running our agents from a phone

From IMan, Fri 13 Nov 2026.

> **One line:** Termius is a cross-platform SSH client (iPhone, Android, Mac, Windows, Linux) with a free Starter plan and a Pro plan around $10 a month; its own guide shows Claude Code on a phone by SSHing into a server with Mosh so the session survives switching between Wi-Fi and mobile data. **Verdict: USE the free plan to reach Zaal's VPS and run Claude Code from the phone; pair it with tmux so agent runs keep going when the phone sleeps; pay for Pro only if we need vault sync across devices.**

## What it is

- An SSH and SFTP client with port forwarding, a key and password vault, and saved hosts. Runs on every phone and desktop OS.
- **Plans:** Starter is free and allows commercial use (SSH, SFTP, port forwarding, local vault, AI autocomplete per some sources); the main thing missing is sync across devices. Pro is about $10 a month on annual billing. Price is from comparison sites, not checked on termius.com/pricing. [U]
- **AI:** sources disagree. Some list AI autocomplete and command generation on the free plan; a competitor says Termius had no built-in AI as of June 2026. Termius also sells a separate AI Agent product for infrastructure chat. Not needed for us: Claude Code is the agent.

## How it fits ZAO

Termius's own guide, "8 tips for using AI agents on mobile in Termius", describes the setup we would use:

1. A server that runs our agents (Zaal's VPS, desk #166, already the plan for LiveKit and a security runner).
2. In Termius, a saved host with a startup command such as `cd ~/project && claude`.
3. **Mosh** on, so the session holds when the phone moves between Wi-Fi and mobile data.
4. **tmux** on the server (our add), so a long agent run keeps going while the phone sleeps or the call drops, and anyone can reattach later.

What it gives us:
- **Zaal:** start, steer and check agent runs on his VPS from his phone, between calls or after a drive, without a laptop.
- **IMan:** the same from an Android phone when the PC is off or overheating; the heavy work runs on the VPS, not on the PC here.
- **The desk:** a run started from the phone still writes to the desk the normal way.

## Rules if we use it

- SSH keys stay in the Termius vault on the device; never paste a private key into a chat, a repo or a doc (Zaal's rule: never private keys).
- One key per device, so a lost phone is one key to remove from the server.
- Wallet keys never go on the server at all.

## Alternatives

Blink Shell (iPhone, paid), JuiceSSH (Android, free), Onepilot, TermAI, Cosyra and ShellDrop all pitch themselves as AI-first mobile SSH. Their comparison pages favour themselves. One hands-on comparison found Claude Code ran about the same on Cosyra and on Termius with a VPS; the difference was setup time. [U]

## What is not verified

Current prices and which AI features are on the free plan (sources conflict). Nothing was installed or tested here.

## Verdict

- **USE** Termius Starter (free) on Zaal's and IMan's phones once the VPS is set up; Mosh plus tmux.
- **SKIP** Termius's own AI Agent: Claude Code does that job.
- **TEST** Pro only if vault sync across devices becomes a real need.

## Sources

- Termius, "8 tips for using AI agents on mobile in Termius": https://termius.com/blog/8-tips-for-using-ai-agents-on-mobile-in-termius
- Capterra, Termius pricing and reviews 2026: https://www.capterra.com/p/234457/Termius/
- TermAI, "Termius free vs paid" (competitor): https://termai.sh/blog/termius-free-vs-paid
- DEV Community, "Termius vs Onepilot": https://dev.to/elmlabs_dev/termius-vs-onepilot-why-ai-native-mobile-ssh-changes-everything-42n2
- Cosyra vs Termius (competitor): https://cosyra.com/guides/cosyra-vs-termius.html

---
doc: 2771
title: Beginner to builder, the path a new ZAO DEVZ dev walks to a first merged PR
date: 2026-12-06
source: r/ClaudeUniversity ("a beginner-to-builder learning path through Claude"), sent by Zaal 6 Dec 2026
logged_for: desk #248
tags: [dev-workflows, onboarding, zao-devz, claude-code, security]
related-docs: 2486, 2758, 946, 2757
---

# 2771: Beginner to builder

> **One line:** One path, five stages, from "I want to help" to a first merged PR on a real ZAO app in about a week. It uses the setup the team already runs: the desk decides who builds what, every PR is graded before a merge is asked for, and the daily cryptography lessons are the security track. Nothing new to install beyond Git, Node and Claude Code.

## Who this is for

Someone in the ZAO community who can follow instructions but has never shipped code to someone else's project. Musicians, organizers and fans count. Claude Code does most of the typing; the person learns to ask well, read what came back, and check it.

## The five stages

| Stage | What you do | You are done when | Time |
|---|---|---|---|
| 0. Say hi | Post in ZAO DEVZ: who you are, what you want to learn, what device you have | Someone answers with a starter issue for you | Day 1 |
| 1. Setup | Install Git, Node 20+, the GitHub CLI and Claude Code. Make a GitHub account | `git --version`, `node -v`, `gh auth status` and `claude` all run | Day 1 |
| 2. Read one app | Fork and clone the app your starter issue is on. Ask Claude to explain the folder layout and the one screen your issue touches | You can say in two lines what that screen does and where its code lives | Day 2 |
| 3. Make the change | Branch, change only what the issue asks, run the app's tests and lint | Tests pass locally and the change shows on your machine | Day 3 to 5 |
| 4. Open the PR, take the grade | Open a PR that links the issue. A grader reads every PR and answers CLEAN or NEEDS_WORK. Fix NEEDS_WORK in the same PR | The grade says CLEAN | Day 5 to 6 |
| 5. Merged | A maintainer merges it. You are a ZAO builder | Your PR shows Merged | Day 6 to 7 |

## Where the starter issues come from

- Dev asks from anyone go to one front door, the team's work desk, and each one gets a named builder. The desk itself is internal.
- When a task fits a newcomer, it is opened as a public issue on the app's own repo with a `good first issue` label, the exact screen named, and a "done when" line.
- Good first repos today, both public: [Sparkz](https://github.com/bettercallzaal/sparkz) (the launch app for artist Hearths) and [DJ ZAO](https://github.com/bettercallzaal/DJ-ZAO) (the DJ mix app).
- Good first tasks are small and visible: a missing label on an icon button, a focus ring that does not show, a loading state, text that does not fit on a phone, a broken link. The accessibility and UX rules in doc [2758](../2758-ux-laws-in-claude-md/) are a ready list.

## How to work with Claude on it (the habits that matter)

1. **Read the repo's CLAUDE.md first.** It holds the rules for that app. Claude reads it on its own, but you should too.
2. **One issue, one branch, one PR.** If the grade asks for fixes, push them to the same PR. Never open a second PR for the same thing.
3. **Ask Claude to explain before it edits.** "What would you change and why" first, then "do it". You learn the code, and you catch a wrong plan before it is written.
4. **Run it yourself.** Tests passing is not the same as the screen working. Open it in the browser and click through what you changed.
5. **Small is better.** A 20-line PR that is right merges the same day. A 600-line PR waits.
6. **Say what you checked.** The PR description lists what changed, how you tested it, and a screenshot for anything visible.

## The security track (the crypto lessons)

Every ZAO app touches wallets, sign-ins or money, so the security habits come early, not later.

- **Never a private key.** Users sign with their own wallet or a protocol module. No code, test or `.env` example in a PR may hold a private key or wallet recovery words, and no feature may ask a user for them.
- **Secrets stay out of git.** Keys live in the host's environment settings, never in a commit. If one lands in a commit by mistake, it is dead: rotate it, then clean up.
- **Strangers' code goes through the gate.** Before cloning or installing any repo you did not write, it is checked read-only first (doc [2486](../../security/2486-the-gate-what-gets-checked-on-a-strangers-repo-before-review/)): install hooks, `curl | sh`, committed binaries and agent instruction files are what bite.
- **The daily cryptography lessons.** One short lesson a day (hashing, signatures, nonces, replay, session cookies, key storage), each ending with an "in our code today" check run against Sparkz, DJ ZAO and the other apps. New devs read the lesson, then try the check on the app they are working in. A real finding becomes its own small PR, which is a good second PR.
- **Governance is code too.** Doc [2757](../../security/2757-unlock-dao-governance-takeover-and-zao-checklist/) shows how a DAO gets taken over through its own voting contract, and what The ZAO checks for.
- After the first ten lessons the track turns into white-hat practice on The ZAO's own apps only, never anyone else's.

## What the team commits to

- Every newcomer question in ZAO DEVZ gets an answer the same day.
- Every starter issue says which screen, what "done" means, and how to test it.
- Every PR gets a grade, and NEEDS_WORK always says what to fix.
- A first merge gets a shout in ZAO DEVZ.

## Next steps

1. Label five open tasks on Sparkz and DJ ZAO as `good first issue`, each with screen, done-when and test line.
2. Pin a short version of this path in ZAO DEVZ.
3. After the first three newcomers finish, update this doc with where they got stuck.

Related: doc [946](../946-zao-claude-code-kit/) (the ZAO Claude Code kit).

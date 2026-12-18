---
topic: infrastructure
type: research
status: research-complete
last-validated: 2026-11-09
related-docs: 2440
original-query: Cowork cards #10590, #10591, #10602 (IMan's morning list, 9 Nov): draft them from the ZAOOS docs
tier: STANDARD
---

# 2449 - Three cowork cards drafted: VPS autodeploy check, pr-auto auto-close, migration apply sheet

> **One line:** Ready-to-run drafts for three cards that need Zaal's access (VPS, board, database). Each one is read-only until Zaal decides. Card 10591's cause is now confirmed in code: `planAutoCloses` closes every `pr-auto` card when its PR merges, verification cards included.

Sources: ZAOOS #4066, #4191, `bot/src/zoe/done-work-detector.ts`, `scripts/*.sql`, daily task files 26-28 Oct.

---

## Card 10590 - Is zoe-autodeploy v5 live on the VPS? (read-only)

**Why:** ZAOOS #4066 (v5: self-refresh, non-bot skip on) merged, but installing it was a by-hand step for Zaal. Before v5, ZOE restarted on 22 of 23 merges, including research-only ones, and the meetings clone was 355 commits behind main. Card 10582 was the same check and was closed by automation without being run (see card 10591).

**Done when:** a VPS-owner read names the running script version and the live commit, compared with `6586d91f`.

**Run on the VPS (all read-only, nothing installs, pulls or restarts):**

```bash
# 1. Is the installed script v5? (v5 carries this marker)
grep -c ZOE_AUTODEPLOY_SELF_REFRESH ~/bin/zoe-autodeploy.sh
ls -l ~/bin/zoe-autodeploy.sh ~/bin/vps-staleness-check.sh

# 2. Does it match main's copy?
git -C /home/zaal/zao-bot-live fetch -q origin
git -C /home/zaal/zao-bot-live show origin/main:scripts/zoe-autodeploy.sh | diff -q - ~/bin/zoe-autodeploy.sh && echo SCRIPT_OK

# 3. Which commit is live, and is 6586d91f in it?
git -C /home/zaal/zao-bot-live log -1 --format='%h %cd %s'
git -C /home/zaal/zao-bot-live merge-base --is-ancestor 6586d91f HEAD && echo HAS_6586d91f

# 4. How far behind are the two clones?
git -C /home/zaal/zao-bot-live rev-list --count HEAD..origin/main
git -C /home/zaal/zao-os fetch -q origin && git -C /home/zaal/zao-os rev-list --count HEAD..origin/main

# 5. If the staleness check is installed, it does all of the above in one line
~/bin/vps-staleness-check.sh; echo "exit $?"

# 6. Is the non-bot skip working? Restarts since the last docs-only merge
journalctl -u zoe-bot --since "24 hours ago" | grep -c "Started zoe-bot"   # add --user if it runs as a user service
```

**Reading the result:**

| Result | Means | Next step (Zaal's) |
|---|---|---|
| Marker count 1, SCRIPT_OK, HAS_6586d91f | v5 is live | Close the card with the output pasted |
| Marker count 0 | Still the old script | Step 2 of #4066: `cp /home/zaal/zao-bot-live/scripts/zoe-autodeploy.sh ~/bin/` |
| `zao-os` more than 20 behind | Meetings index is stale | `git -C /home/zaal/zao-os pull --ff-only` (#4063 part b) |
| Many restarts after docs-only merges | Non-bot skip is off | Check `ZOE_AUTODEPLOY_SKIP_NONBOT` is not set to 0 |

---

## Card 10591 - pr-auto "test plan" cards close when their PR merges

**Confirmed in code** (ZAOOS #4191 still says UNVERIFIED). `bot/src/zoe/done-work-detector.ts`, `planAutoCloses()`:

- Any task whose `legacy_source` is `pr-auto:NNNN` is closed as soon as PR NNNN is on main, with the reason "this task tracked only that PR, which has concluded".
- The file's own comment says it trusts `legacy_source` because a pr-auto task tracks "exactly one PR". That holds for a reminder to merge. It does not hold for a test-plan step that can only start **after** the merge ("verify live", "check on the VPS", "after deploy").
- Odd detail worth a look: this closer writes a reason into the notes, but card 10582 had no note and no `completed_by`. Either the note write failed, or a second path also closes pr-auto cards. `team-tracker.ts` is the caller to read next.

**Proposed fix (one small PR, Zaal's repo):**

1. At creation, the PR-test-plan writer tags post-merge steps with their own source, `pr-verify:NNNN`, instead of `pr-auto:NNNN`. `trackedPrNum()` only matches `pr-auto:`, so these are never auto-closed.
2. As a safety net for cards already on the board, `planAutoCloses()` skips a pr-auto task whose title matches post-merge wording. Using the title to **keep a card open** is the safe direction; the file's rule against title text is about closing:
   ```ts
   const POST_MERGE = /\b(verify|confirm|check)\b.*\b(live|deploy|vps|prod|after merge|post-merge)\b|\btest plan\b/i;
   if (POST_MERGE.test(t.title)) continue; // starts at the merge; a human closes it
   ```
3. Test: a `pr-auto:4066` task titled "Read-only VPS check that #4066 is live" stays open when 4066 is merged. Plus a red control on the current code.

**Count the damage (read-only, board database):**

```sql
select id, title, legacy_source, status, completed_at, completed_by
from tasks
where legacy_source like 'pr-auto:%'
  and status = 'done'
  and completed_by is null
order by id desc;
```

Re-open only the rows whose title is a post-merge check. Table and column names are as the detector uses them (`legacy_source`); check them against the board schema first.

---

## Card 10602 - Migration prep: backup check and a one-page apply sheet

**What is waiting (from the daily files, 26-28 Oct: "Migration not applied"):**

| File | What it does | Risk | Rollback |
|---|---|---|---|
| `scripts/20261009-farcaster-signer-provenance.sql` | 2 new tables (`cast_signer_provenance`, `farcaster_signer_authority`), RLS on with no policies, so server only | Low: nothing existing changes | `DROP TABLE IF EXISTS` both (in the file and in `.down.sql`) |
| `scripts/2030-dreamnet-receipt-envelope.sql` | 2 nullable columns on `receipts` (`content_sha256`, `dreamnet_envelope`) and a guarded 64-hex check | Low: additive, no row rewrite | Drop the 2 columns and the constraint |
| `scripts/20261101-member-public-profile.sql` | 2 columns on `users` (`public_name`, `public_fields`), 3 checks, an index, and **`enable row level security` on `users`** | **Medium: see below** | `20261101-member-public-profile.down.sql` |

**The one to read first:** the member-profile file turns on RLS for the whole `users` table with no policies. If any page or route reads `users` with the anon key today, it stops returning rows the moment this runs. Check 3 below answers that before anything is applied.

**Read-only checks (Supabase SQL editor, before anything):**

```sql
-- 1. Backups: is point-in-time recovery on, and when was the last backup?
--    Dashboard: Project Settings > Database > Backups. Note the latest time.

-- 2. Are any of these already applied?
select table_name from information_schema.tables
where table_schema = 'public'
  and table_name in ('cast_signer_provenance', 'farcaster_signer_authority');
select table_name, column_name from information_schema.columns
where table_schema = 'public'
  and ((table_name = 'receipts' and column_name in ('content_sha256', 'dreamnet_envelope'))
    or (table_name = 'users' and column_name in ('public_name', 'public_fields')));

-- 3. Is RLS already on for users, and does anything rely on reading it openly?
select relname, relrowsecurity from pg_class where relname in ('users', 'receipts');
select policyname, cmd, roles from pg_policies where tablename = 'users';
```

For check 3 in the code: `grep -rn "from('users')" src/` and see whether any of those calls use the anon client rather than the service role.

**Apply sheet (Zaal, after the checks, one file at a time):**

1. Note the latest backup time (check 1). No backup in the last 24 hours means stop.
2. Signer provenance: paste the file, run it, then re-run check 2: both tables are listed.
3. DreamNet receipts: same steps, both columns are listed.
4. Member profile: only if check 3 shows RLS already on for `users`, or no anon reads of `users`. Run it, then load the members page and one profile page while logged out and logged in.
5. Anything breaks: run that file's rollback, then post the error on the card.
6. Paste the outputs of checks 2 and 3 on card 10602 and close it.

---

## Who does what

| Card | Draft | Needs |
|---|---|---|
| 10590 | Commands and result table above | Zaal runs them on the VPS (about 2 minutes) |
| 10591 | Cause confirmed, fix and count query above | Zaal says yes to a ZAOOS PR; the count needs board access |
| 10602 | Checks and apply sheet above | Zaal runs the checks in Supabase; applying is his call per item 28 |

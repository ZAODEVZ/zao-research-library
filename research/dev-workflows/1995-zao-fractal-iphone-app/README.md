---
topic: zao-fractal-iphone-app
type: research
status: draft
last-validated: 2026-11-01
related-docs: [1994]
original-query: "research how to make an iphone app, on TestFlight asap, then android, this being zao fractal" (Zaal DM 23244-23248, 1 Nov 2026)
tier: standard
---
# 1995 - ZAO Fractal on TestFlight, then Android
**Verdict:** Build a small read-only Expo app, one codebase, with Zaal holding the Apple and Google accounts as an individual. TestFlight about 3-5 days after Apple approves him, Android testing the same week, Google Play public about 3-4 weeks later. No Mac needed for builds.
From IMan, 1 Nov 2026

## What we have
- `dao/` is a React/Vite dashboard with 4 tabs (Leaderboard, Timeline, Proposals, About). It reads JSON files committed in `data/`, so it needs no server and no login, and works offline. Those files were last pulled 26 Aug, so rerun `scripts/pull-data.mjs` before shipping.
- `site/` is the Astro docs site. It is reading material, the weakest thing to wrap. It has no web app manifest (checked live), so it is not a PWA today.
- The Monday 6pm ET time and Fractal number logic already exists in `site/src/lib/week.ts`, and can be reused.

## The three options
| | Capacitor wrap of `dao/` | Expo rebuild (recommended) | PWA stopgap |
|---|---|---|---|
| Work | Hours for the wrap, 1-2 days for signing and CI | 2-3 days. Data code carries over, screens are rewritten | About half a day, plus deploying `dao/` |
| iOS from Windows | Not directly. [Capacitor says macOS](https://capacitorjs.com/docs/getting-started/environment-setup). Needs a Mac runner plus signing scripts we write | Yes. [EAS builds on a fresh Mac VM](https://docs.expo.dev/build-reference/ios-builds/), [submit runs from Windows](https://docs.expo.dev/submit/ios/) | No build at all |
| Reaches TestFlight | Yes | Yes | No |
| Guideline 4.2 risk | High | Low | None, not in the store |
| Android | Same code | Same code | Works in the browser |
| Cost | Free on a [public repo](https://docs.github.com/en/billing/concepts/product-billing/github-actions) | [Free: 15 iOS and 15 Android builds](https://expo.dev/pricing), slow queue (can pass 90 min) | Free |

Why not Capacitor, though it starts faster: every hour saved comes back in signing setup, and the real risk is rejection at public launch. Using Zaal's Mac for each build would make every update wait on Zaal.
Expo also has [DOM components](https://docs.expo.dev/guides/dom-components/), which reuse web React inside a native app. They are a webview, so use them only for the long About text if at all.

PWA: skip unless Apple approval stalls past a week. [iOS web push needs 16.4+ and Add to Home Screen](https://webkit.org/blog/13878/web-push-for-web-apps-on-ios-and-ipados/), plus a server to send it. It also does not put anything on TestFlight, which is what Zaal asked for.

## Accounts: who holds them
**Zaal must hold both.** The account holder signs the legal agreements, pays, and is named as seller. IMan does the build work.
- **Apple cost:** [99 USD a year](https://developer.apple.com/programs/enroll/).
- **Individual:** Apple Account with 2FA and legal name. No D-U-N-S. His [legal name shows publicly as seller](https://developer.apple.com/programs/enroll/).
- **Organisation:** needs a real legal entity (no DBAs), a [D-U-N-S number](https://developer.apple.com/programs/enroll/), a domain email and a working website. [D-U-N-S takes up to 5 business days, then up to 2 for Apple](https://apple.co/308Ikbq). Forum reports show [10 days](https://developer.apple.com/forums/thread/839063) to [2 months](https://developer.apple.com/forums/thread/843912) in review. Those are complaints, so they skew bad, but this path is not "asap".
- **Call:** start individual. An app [can move to an organisation later](https://developer.apple.com/help/app-store-connect/transfer-an-app/overview-of-app-transfer) and keeps its Bundle ID and reviews. I found no record of a ZAO legal entity, so Zaal should confirm.
- **The catch with individual:** IMan can be [added to App Store Connect only](https://developer.apple.com/help/app-store-connect/manage-your-team/add-and-edit-users), not to the team, and [only the Account Holder can generate signing credentials](https://docs.expo.dev/app-signing/apple-developer-program-roles-and-permissions/). So Zaal runs one command himself. After that [IMan can build without an Apple login](https://docs.expo.dev/app-signing/apple-developer-program-roles-and-permissions/). Zaal never shares his password.

## TestFlight: internal vs external
- **Internal:** [up to 100 App Store Connect users](https://developer.apple.com/help/app-store-connect/test-a-beta-version/testflight-overview/). Apple's pages list no review step for this group, and it is how we get there first. Good for Zaal, IMan and the core team.
- **External:** [up to 10,000 people, public link allowed](https://developer.apple.com/help/app-store-connect/test-a-beta-version/invite-external-testers). The first build of a version goes to review. Good for the whole Monday group. [App Review does 90% in under 48 hours](https://developer.apple.com/distribute/app-review/) (Apple's general figure, not TestFlight-specific).
- Builds [expire after 90 days](https://developer.apple.com/help/app-store-connect/test-a-beta-version/testflight-overview/), so a new build is needed at least that often.

## Guideline 4.2 and crypto rules
[4.2](https://developer.apple.com/app-store/review/guidelines/) says an app must go "beyond a repackaged website", and 4.2.2 bars "web clippings" and "a collection of links".
- A [Capacitor app with location, a Swift plugin and share sheet was rejected a second time under 4.2, posted Jan 2026](https://developer.apple.com/forums/thread/812889). Adding plugins does not settle it. One case, but a clear warning.
- **Push is not a pass.** I found no Apple text saying push clears 4.2. It helps as part of an app that is useful on its own.
- What we ship: native tabs and lists, works offline, Monday reminder, this week's Fractal number and countdown, native member and proposal screens. Explain it in the review notes as the companion to a weekly live meeting.
- **Monday reminder needs no server.** [Expo schedules local notifications on the phone](https://docs.expo.dev/versions/latest/sdk/notifications/). Use dated reminders worked out from New York time for the next weeks, so US clock changes do not shift them. Each member sees it in their own time (in Zambia, 01:00 Tuesday). Add real push later.

[Crypto rules](https://developer.apple.com/app-store/review/guidelines/) that apply:
- **3.1.5(i):** wallets are for developers "enrolled as an organization". So no wallet in the app while Zaal is an individual.
- **3.1.1:** users may view their own NFTs if ownership "does not unlock features". Showing ZOR Respect (ERC-1155) is fine. Do not lock any feature behind holding Respect.
- **3.1.5(v):** no currency for tasks such as downloading or posting. Never reward app actions with Respect, and avoid "earn tokens" wording.
- **V1 is read-only:** no wallet connect, no signing. Submitting breakouts opens `zao.frapps.xyz` in the browser. No login, so the [account deletion rule](https://developer.apple.com/app-store/review/guidelines/) does not apply.

## Google Play
- [25 USD once](https://support.google.com/googleplay/android-developer/answer/6112435), government ID and a non-prepaid card in the legal name.
- [New personal accounts need 12 testers opted in for 14 straight days](https://support.google.com/googleplay/android-developer/answer/14151465), then apply. Review is usually 7 days or less, and thin tester engagement can send you back.
- [Personal accounts must also verify an Android device](https://support.google.com/googleplay/android-developer/answer/6112435) through the Play Console app. Zaal may need one to hand.
- [Organisation accounts need D-U-N-S](https://support.google.com/googleplay/android-developer/answer/13634885). The rule above is written for personal accounts, but Google's page does not state that organisations are exempt.
- [Internal testing](https://support.google.com/googleplay/android-developer/answer/9845334): 100 testers, available in minutes, so Android can be on phones right away. Google's 14 days cannot be sped up, so start them early. Recruit from the 70 ZOR holders.

## Steps
Times are my estimates except where linked above.
1. **Zaal, 20 min, today:** enrol at [developer.apple.com/programs/enroll](https://developer.apple.com/programs/enroll/) as an individual, legal name, 2FA on, pay 99 USD. Apple gives no time; plan on 1-2 days, could run longer.
2. **Zaal, 15 min, today:** open a [Play Console](https://play.google.com/console/signup) personal account, 25 USD, ID. Verification time unknown; allow a few days.
3. **Zaal, 2 min:** rule on names (see below). Default if no answer: short wallet addresses.
4. **IMan, 2-3 days, starts now, no accounts needed:** build Expo app in `app/`, refresh data, reuse data and week logic, add reminder, icon, privacy page on fractal.thezao.com. Test on Android, since we know of no iPhone on IMan's side.
5. **IMan, 5 min:** create a free Expo organisation and invite Zaal.
6. **Zaal, 10 min, after approval:** invite IMan in App Store Connect as App Manager, and create the app record `com.thezao.fractal`.
7. **Zaal, 15 min, on his Mac:** pull the repo, then in `app/` run `npx eas-cli@latest credentials -p ios` and sign in. Creates the certificate, profile and [App Store Connect key](https://docs.expo.dev/submit/ios/). Repeat about yearly when the certificate expires.
8. **IMan, 2-3 hours mostly waiting:** `eas build -p ios --profile production`, then `eas submit -p ios`. Works over a poor line since the upload is small and the build runs remotely. [Build shows in TestFlight in 10-15 min](https://docs.expo.dev/submit/ios/).
9. **Zaal, 5 min:** install TestFlight on his iPhone, accept, test on a real device. **This is the TestFlight milestone.**
10. **IMan, 1 hour:** fix what Zaal finds, then submit to the external group with review notes. **Allow 1-2 days for review, then share the public link on a Monday.**
11. **IMan, 1 hour:** `eas build -p android`, upload to internal testing, then open a closed test.
12. **Zaal and IMan, 14 days:** Zaal announces on Monday, IMan tracks 12+ testers staying opted in.
13. **Zaal, 30 min, day 15:** apply for production. Up to 7 days review.
14. **Later:** App Store public release, real push, organisation transfer if a wallet is ever wanted.

**Honest timeline:** Fractal 122 is tomorrow and we will miss it. If Zaal enrols today, a good case is internal TestFlight by about 6-7 Nov, external by Fractal 123 or 124, Google Play public about late Nov to early Dec. Slow Apple or Google verification moves all of this.

## Decision for Zaal
**Names in the app.** The handoff in `.handoffs/session-2026-08-25-fractal-dashboard/` set a hold on publishing the name-to-wallet list until Zaal decided. Today `data/members.json` (144 names) and `dao/src/lib/constants.ts` are on the public repo. I do not know if he cleared that. An app spreads it further, so V1 shows short addresses until he says yes.

## What I checked
**Read on the official page today (links above):** Apple enrolment, TestFlight, guidelines text, App Store Connect users, API keys, app transfer, App Review times. Expo pricing, EAS build and submit, roles, notifications. Google fee, testing rule, account types, internal testing. Capacitor setup. GitHub billing. WebKit web push. The repo and live site.
**Tried:** Capacitor 8.6 on this Windows PC in a throwaway folder: `cap add ios` does create the Xcode project, but compiling and signing still need a Mac.
**Not verified:**
- Individual approval time: Apple publishes none, and the 1-2 days is my estimate, not a source.
- The D-U-N-S page reached me through search, not a direct read.
- Expo's page does not say the 15 free builds reset monthly.
- Nothing here has been run end to end: no Apple or Google account was touched and no Expo app built.
- The rule that all apps need a privacy policy URL, and setting `usesNonExemptEncryption: false` in `app.json` for [export compliance](https://developer.apple.com/help/app-store-connect/manage-app-information/overview-of-export-compliance), are from prior knowledge. Confirm at submission.

---
topic: technology
type: research
status: research-complete
last-validated: 2026-11-12
related-docs: 218, 416, 966, 2410, 2454, 2474
original-query: "I have sparkz on TestFlight. The app looks bad. Go research making apple apps. And make me updates and lmk what I need to do" (Zaal, DM, 12 Nov 2026)
tier: STANDARD
---

# 2476 - Making Apple apps that look like Apple apps: the three roads for Sparkz, and Zaal's steps

> **One line:** Sparkz on TestFlight is a web page in a frame, and every fix shipped today (12 PRs from Zaal's lanes, 11:26Z to 13:35Z) stays inside that frame. What makes an iPhone app read as an Apple app is the chrome the system draws: the Liquid Glass tab bar and navigation bar, native transitions, pull to refresh, the share sheet, a push. Verdict: **USE a native-chrome plugin over the existing WebView now** (@capgo/capacitor-native-navigation, one new TestFlight build, keeps every Vercel deploy live), **TEST Expo with DOM components only if that still feels wrong after a week**, **SKIP a SwiftUI rewrite**. The App Store, not TestFlight, needs an Organization developer account for wallet features (guideline 3.1.5), and Zaal's account is Individual.

Read on 12 Nov 2026: the sparkz repo on main (c224eaf) and its iPhone brief (docs/research/ios-app, PR #327), Apple's review guidelines, Expo's native tabs and DOM components docs, the Capawesome and Capgo plugin READMEs and npm pages, plus a 390px headless render of trysparkz.com. Source tags like [S3] point to the list at the end.

## Where Sparkz is today

| | |
|---|---|
| The app | Capacitor 8 shell, `server.url` = https://trysparkz.com, so the WebView loads the live site. `cap-www` is only the loading screen. Every Vercel deploy changes the app with no new build [S1] |
| On TestFlight since | 11 Nov 2026 (PR #322, the shell, icon, splash, safe area) [S1] |
| Shipped today by Zaal's lanes | #323 44pt targets and pressed states, #324 HTML bottom tab bar (Home, Explore, +, Me) in the shell only, #325 one-tap Boost, #326 Mine home, #327 the design brief, #328 one New Hearth form, #329 Explore for phone, #330 self-hosted fonts, #331 Hearth action row, #332 sign-in screen as first open, #335 form timeout. Open: #333 (About list under Me, 44pt sign out), #334 (brief status) [S1] |
| What the brief already says | "Sparkz on the phone today is a marketing website in a frame." Its top five are all front-end: tab bar, Mine home, tap targets, one create sheet, Sparks as a real object (needs a migration and Zaal's OK) [S2] |
| What the render shows | At 390px the web landing is still a desktop page: hero chips run off the right edge, a waitlist email form, 300px footer. In the shell this page is hidden behind the sign-in screen since #332, so web visitors see it, Zaal does not [S3] |
| Alpha lock | Only Zaal and IMan can sign in (`src/lib/alpha-access.ts`), so TestFlight internal is the right channel: no review, no 4.2 risk yet [S1] |

Read: the lanes did the right first week. The reason it still looks bad is not a missing CSS pass. It is that the browser draws everything, including the parts an iPhone user expects the system to draw.

## Why a WebView app looks like a website

1. **The chrome is HTML.** An HTML tab bar is a div with icons. The iOS 26 tab bar is Liquid Glass, blurs the content behind it, shrinks on scroll, animates selection and carries the system font and SF Symbols. People cannot say why, but they see it. [S4][S5]
2. **Every tap is a page load.** Sparkz pages are `force-dynamic` server renders, so each navigation is a round trip from Zambia or the US to Vercel with a blank wait. Native apps keep the last screen and slide the next one in. [S2]
3. **No native verbs.** Share opens a web dialog, links to Farcaster bounce to Safari, there is no pull to refresh, no haptics, no push. Each of these is a plugin away in Capacitor. [S1][S2]
4. **The splash to web hand-off.** A dark splash, then a white or blank WebView for a second, then the site. The gap is the tell.

## What makes an app read as an Apple app (Apple's own rules)

- A tab bar for navigation, five tabs or fewer, single-word labels, never hidden. On iOS 26 the system draws it in Liquid Glass. [S4]
- Hit targets of at least 44x44 pt, pressed states, no hover-only UI. [S4]
- The content layer has no glass; glass is only for the bars and controls that float above content. [S5]
- Large titles that collapse on scroll, sheets for create flows, the system share sheet, pull to refresh, SF Symbols.
- Review rule 4.2: "features, content, and UI that elevate it beyond a repackaged website." 4.2.2: not "primarily marketing materials ... or a collection of links." [S6]
- Review rule 3.1.5 (i): "Apps may facilitate virtual currency storage, provided they are offered by developers enrolled as an organization." [S6]

## The three roads

| Road | What it is | Cost | What you get | What you do not get |
|---|---|---|---|---|
| **1. Native chrome over the WebView** | Keep Next.js and `server.url`. A Capacitor plugin draws a real UITabBar and UINavigationBar above the WebView, forwards taps to the web router, writes CSS inset variables so content scrolls under the bars | 1 to 2 days of web work by IMan, one new TestFlight build by Zaal | Liquid Glass tabs and nav bar, native push and back transitions (WebView snapshots), native pull to refresh, large title with search, badges | Instant screens (still server pages, fix with `loading.tsx` skeletons), offline, lock-screen widgets |
| **2. Expo shell with DOM components** | A React Native app (Expo Router) whose tabs are `UITabBarController` and whose screens are the existing React components marked `'use dom'`, migrated one screen at a time | 2 to 4 weeks, a second app codebase, Expo tooling, EAS or a Mac for builds | Everything native: tabs, stacks, gestures, Live Activities later, real app-store shape | Next.js server rendering does not carry over (DOM components are single-page only); shared state is not shared across the two JS engines; native tabs are alpha in SDK 54 and stable from SDK 58 |
| **3. SwiftUI native** | A Swift app on the Supabase API | Months, and nobody on the team ships Swift | The ceiling | Everything, for a long time |

### Road 1, the candidates

| Plugin | License, version | What it draws | Notes |
|---|---|---|---|
| @capgo/capacitor-native-navigation | MPL-2.0, 8.16.2 on 11 Nov 2026, Capacitor 8+ [S7] | Navbar (large title, search, back, right items, segment rows), tab bar (start, center, end alignment, badges, SF Symbols or SVG), pull to refresh, snapshot transitions, CSS inset variables, hide bars under a web sheet | iOS and Android. Built and reviewed with AI, "issues usually fixed in under a day." The one that covers the whole chrome |
| @capawesome/capacitor-tab-bar | 0.x, Capacitor 8+, iOS only [S8] | Tab bar only, Liquid Glass on iOS 26, extends the bottom safe area for you | Simplest. Needs `ios.contentInset: "never"` (Sparkz has `always`, so change it) and `viewport-fit=cover` (Sparkz has it). Do not set `tabs` in config when using the splash plugin; call `setTabs` after `SplashScreen.hide()` |

**USE @capgo/capacitor-native-navigation** for the tab bar plus nav bar plus pull to refresh in one dependency. **TEST @capawesome/capacitor-tab-bar** as the fallback if Capgo's bar misbehaves on device.

### Road 1, the wiring

1. `npm i @capgo/capacitor-native-navigation`, `npx cap sync ios`. New dependency, so this is a new TestFlight build (TESTFLIGHT.md, "a new build is only needed when the native shell changes").
2. `capacitor.config.ts`: `ios.contentInset` from `always` to `never` (the plugin owns the insets).
3. A client component `NativeShell.tsx` mounted in `layout.tsx` inside the shell only (the `html[data-shell=ios]` flag that #324 introduced): on mount, `setTabs([Home, Explore, New, Me])` with SF Symbols (`house.fill`, `sparkle.magnifyingglass`, `plus.circle.fill`, `person.crop.circle`), listen to `tabSelect` and call `router.push`, call `setNavbar({ title })` on each route, `setPullToRefresh({ enabled: true })` on Home and Explore and `router.refresh()` on the event.
4. Hide the HTML `TabBar` from #324 when the native one is up (one data attribute), keep it for the web PWA.
5. Content: `padding-bottom: var(--cap-native-navigation-bottom)` replaces the body's `env(safe-area-inset-bottom)` in the shell, so there is no double gap.
6. Add `loading.tsx` skeletons on `/`, `/explore`, `/c/[slug]` (the brief's H3) so the wait between taps shows a shape, not a blank.
7. Then, in order: `@capacitor/browser` for in-app links (A3), `@capacitor/share` for the share sheet (D3), `@capacitor/haptics` on Boost, push (H1). Each is a plugin and a build.

## The App Store gate, for later

TestFlight internal testing needs no review. The App Store will ask two things:

- **4.2 minimum functionality.** Native tab bar, pull to refresh, share sheet and push answer it. The current marketing landing never shows in the shell since #332, which answers 4.2.2. [S6]
- **3.1.5 (i) wallets need an Organization account.** Sparkz signs in with Farcaster and connects wallets through Reown AppKit and WalletConnect (`capacitor.config.ts` allows those hosts). Apple reads "facilitate virtual currency storage" broadly. Zaal's Apple Developer account is Individual (since 3 Nov 2026, TESTFLIGHT.md). Two ways through: enrol as an Organization (needs a D-U-N-S number for the legal entity, usually one to two weeks), or ship the App Store build with Farcaster sign-in only and no wallet connect in the shell. Decide before the first App Store submission, not before TestFlight. [S6][S1]

## Zaal's steps, in order

1. Merge #333 and #334 so the lanes stay unblocked.
2. Answer the brief's three questions: is a Spark an event with a date (default yes), may the `sparks` migration be drafted (default draft only), tab order Home / Explore / + / Me (default yes). [S2]
3. When the native-chrome PR lands: on the Mac, `git pull`, `npm install`, `npx cap sync ios`, open Xcode, bump Build to 2, Product > Archive, upload to TestFlight. The encryption key is already in TESTFLIGHT.md. [S1]
4. Use the app ten minutes a day for a week and send one screenshot of the worst screen each day. The brief says every layout claim is a guess until someone uses it on a device. [S2]
5. Before the App Store: pick Organization enrolment or no wallet connect in the shell (above).

## Verdict

**USE** road 1 now: @capgo/capacitor-native-navigation over the existing WebView, skeletons, then browser, share, haptics, push, one plugin per build. **TEST** road 2 (Expo, native tabs, DOM components) only if, after a week of daily use with native chrome, the app still feels like a site. **SKIP** SwiftUI. **DECIDE** Organization enrolment before the first App Store submission.

## Sources

- [S1] github.com/bettercallzaal/sparkz: main at c224eaf, `capacitor.config.ts`, `docs/TESTFLIGHT.md`, pull requests #322 to #335. Read 12 Nov 2026.
- [S2] sparkz `docs/research/ios-app/01-sparkz-today.md`, `02-app-research.md`, `03-design-brief.md` (PR #327, merged 12 Nov 2026).
- [S3] Headless Chrome render of https://trysparkz.com at 390 x 844, 12 Nov 2026.
- [S4] Apple Human Interface Guidelines: tab bars and buttons (as fetched in [S2] from the developer.apple.com tutorials JSON endpoint).
- [S5] Apple Liquid Glass guidance as summarised by createwithswift.com and bitrig.com (hierarchy, harmony, consistency; glass on bars, not on content). Secondary sources, read 12 Nov 2026.
- [S6] developer.apple.com/app-store/review/guidelines: 3.1.5, 4.2, 4.2.2, 2.5.6. Read 12 Nov 2026.
- [S7] github.com/Cap-go/capacitor-native-navigation README and npm @capgo/capacitor-native-navigation 8.16.2 (MPL-2.0, peer @capacitor/core >= 8). Read 12 Nov 2026.
- [S8] github.com/capawesome-team/capacitor-plugins, packages/tab-bar README. Read 12 Nov 2026.
- [S9] docs.expo.dev: router native tabs (SDK 54 alpha, `expo-router/unstable-native-tabs`; stable import from SDK 58) and DOM components (`'use dom'`, single-page only, props over an async JSON bridge). Read 12 Nov 2026.
- Related ZAOresearch: 218, 416, 966 (earlier TestFlight and iOS notes cited by TESTFLIGHT.md), 2454 (Warpstack), 2474 (ZM Farcaster, the miniapp question).

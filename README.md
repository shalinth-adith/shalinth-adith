# Shalinth Adithyan

**Mobile App Developer — Swift, SwiftUI & Flutter** · Pondicherry, India

Three iOS apps on the App Store, one browser extension on the Chrome Web Store.

**Portfolio:** [shalinth-adith.github.io/Portfolio](https://shalinth-adith.github.io/Portfolio/)

I build and ship iOS applications end to end: design, architecture, App Store submission, and the unglamorous work after launch. I care about apps that feel considered — fast to open, obvious to use, and built so the next feature doesn't require tearing the last one apart.

Most of what I know came from shipping. Every project below taught me something I couldn't have read about: how Screen Time entitlements actually behave on device, why launch time matters more than any feature, what App Store review will and won't accept.

---

## Shipped

**NoFeed** — Focus app, [live on the App Store](https://apps.apple.com/us/app/nofeed/id6781226387)
Blocks distracting apps and sites during focus sessions using Apple's Screen Time stack (FamilyControls, ManagedSettings, DeviceActivityMonitor). Session profiles, streaks, and analytics. Cut cold launch from 9.7s to 2.4s by reworking how the shield extension loads.
`Swift` `SwiftUI` `Screen Time API` `Core Data` `CloudKit`
→ [github.com/shalinth-adith/NoFeed](https://github.com/shalinth-adith/NoFeed)

**Tweli** — Private shared space for two people, [live on the App Store](https://apps.apple.com/us/app/tweli-together-always/id6789085871)
Reminders, countdowns, moods, open-when letters, and virtual dates for couples apart. Built around a single shared-space data model rather than a chat thread. Four home screen widgets.
`Swift` `SwiftUI` `Firebase` `WidgetKit`

**TidyKeep** — iPhone storage cleaner, [live on the App Store](https://apps.apple.com/us/app/tidykeep/id6816012774)
Finds similar photos, screenshots, large videos and duplicate contacts, entirely on the device. No account and no network access. Nothing is deleted without approval on a final Review screen, and contacts are backed up before any merge. Covered by 161 tests.
`Swift` `SwiftUI` `Vision` `PhotoKit` `Contacts`
→ [github.com/shalinth-adith/Tidykeep](https://github.com/shalinth-adith/Tidykeep)

**Shelf** — Local-first text clipper for Chrome and Safari, [live on the Chrome Web Store](https://chromewebstore.google.com/detail/jcaohideamcbjblhfiobpflhegnjealk)
Select any passage on a page, save it with its source and timestamp, and find it again later. No account, no server, no network requests — enforced at the CSP level, not just promised in a privacy policy. Everything lives in IndexedDB on your machine. No bundler, no framework, no runtime dependencies.
`JavaScript` `Chrome MV3` `Safari Web Extensions` `IndexedDB`
→ [github.com/shalinth-adith/Shelf-It](https://github.com/shalinth-adith/Shelf-It)

---

## In progress

**Costbook** — Recipe costing for small restaurants and cloud kitchens
Built from a real problem: cafés run their food costing in broken spreadsheets, or not at all. Handles nested sub-recipes with cycle detection, unit conversion across weight/volume/count, and live re-costing when an ingredient rate changes. The costing engine is isolated from the app layer and covered by 362 tests, because a costing bug hands you a plausible wrong number instead of a crash.
`TypeScript` `Next.js` `React`

**Untouched** — iOS camera app, in TestFlight beta
Written in Swift 6 with strict concurrency and covered by 173 tests.
`Swift 6` `SwiftUI`

**F1 Apex** — Real-time Formula 1 dashboard
Reads the live timing feed over WebSockets and streams it to the browser through Cloudflare Workers.
`TypeScript` `WebSockets` `Cloudflare Workers`

---

## Experience

**Mobile App Developer Intern — BrewApps**
Cross-platform production work in Flutter, including AI-assisted features. First exposure to shipping inside a team rather than solo.

---

## Earlier projects

Built while learning the fundamentals, and still useful references:

- **Huddle** — Shared family list with a home screen widget, synced across devices (`SwiftData` `CloudKit` `WidgetKit`)
- **SweetUI** — Reusable SwiftUI component library for consistent interfaces
- **Expense Tracker** — Personal finance app with local persistence
- **Mission Log** — NASA missions browser: `Codable`, JSON parsing, `NavigationStack`
- **LitLog** — Reading journal for books, ratings, and reviews

---

## Tools

**iOS** — Swift, SwiftUI, UIKit, SwiftData, Core Data, CloudKit, WidgetKit, Screen Time API, async/await, URLSession, MVVM

**Also** — Flutter/Dart, TypeScript, Next.js, React, Firebase, REST APIs, Git, Xcode

**Workflow** — I use Claude Code as a real part of how I build: architecture, feature scaffolding, tests, refactors. Everything gets reviewed and tested before it ships. It's how Costbook reached 362 tests without taking a year.

---

## Currently

- Getting Untouched from TestFlight beta to the App Store
- NoFeed 2.3 — in TestFlight
- Building Costbook toward a first real customer
- Sharing what I build every week on [LinkedIn](https://www.linkedin.com/in/shalinth-adithyan)

---

## Looking ahead

Open to **iOS and Flutter developer** roles, remote or on-site, and to freelance app work. If you're building something in Swift and want someone who has actually taken an app through review, [get in touch](https://www.linkedin.com/in/shalinth-adithyan).

[Portfolio](https://shalinth-adith.github.io/Portfolio/) · [GitHub](https://github.com/shalinth-adith) · [LinkedIn](https://www.linkedin.com/in/shalinth-adithyan) · [X](https://x.com/ShalinthAdith13) · shalinth.adith@outlook.com

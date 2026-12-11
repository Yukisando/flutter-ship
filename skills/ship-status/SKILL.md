---
name: ship-status
description: Where every app stands on the way to "fully shipped" - Play production, App Store, store declarations and Firebase security (App Check, APNs, budget alert) - per app with `fastlane ship_status`, and across all apps on the Ship Board dashboard. Use when the user asks what is missing on an app, what to work on today, whether an app is ready for production, for the dashboard, or after any ship-* step to keep the record current.
---

# Ship status

`PLUGIN` is two folders above this file. `FL` = `SHIP_LOCAL=$PLUGIN bundle exec fastlane`. Run from the app root.

## One app

`$FL ship_status` prints one line per step, grouped Google Play / App Store / Security, and writes
`fastlane/ship-status.json` (git-ignored; the lane adds the ignore line). Marks: `[x]` done, `[ ]` to do
(with who does it and where), `[~]` waiting on a store review, `[-]` does not apply, `[?]` could not be read.

Steps are read live wherever an API can tell: Play tracks, App Store versions, Firebase App Check
registration and enforcement (Firebase App Check API with the user's Application Default Credentials,
billed to the app's own project), Cloud Functions enforcement (from `functions/src` and `functions/.env`), billing budgets (Cloud Billing
Budget API, which `budget_alert` turns on in the project).
Steps no API reports are recorded in `fastlane/ship-done.yml` (committed): the lane or skill that does one
records it (`android data_safety` does so itself), and anything done by hand is recorded with
`$FL ship_status done:play_integrity_link,budget_alert`. Recording is additive: it never removes a date.
Record a step only after it was done and checked, never on the user's guess. Play forms a live production
app must have (Data safety, App content, category) and App Privacy of an app Apple reviewed count as done.

A step the user parks on purpose goes in `fastlane/ship.yml` as `hold: {<step id>: <reason>}` (e.g. `ios_live:
TestFlight only until ...`): the lane shows it `[~]` with the reason, the board counts it as waiting, and no skill
works on it (no submission, no fix) until the user removes the line.

One-off work for one app (a reply to App Review, a form to resend, a decision to take) goes in `fastlane/ship.yml`
as `todo:` entries `{id, title, how, after: [ids], minutes}`, group "To do". `how` starts with `You:` or `Claude:`
like the built-in steps. Each shows `[ ]` until `$FL ship_status done:<id>` records it; the board ranks it with
`after` and `minutes`. Delete finished entries once their done date is in ship-done.yml (the row stays done).

The `own_site` step (group Listing) checks that `privacy_url` answers 200 and is not on the shared personal site
(`legal.generic_url` in config.yml). Recipe, as done for Badalone, Seba, Sandlog, Pygmak, Badger and Patoune
(2026-10-26/27): a Flutter web app adds `web/privacy.html` (+ `delete-account.html`, a `legal.css`) served by its
existing Hosting site; any other app gets a static `site/` folder (index with store link and support, privacy, and
terms / delete-account when it has accounts) in the app's own look, `firebase.json` `hosting.public: site` with
`cleanUrls`, on the app's Firebase project or a new free one (`firebase projects:create <app>-app`). Then
firebase-custom-domain for `<app>.coldsnap.fr`, switch `privacy_url`, `account_deletion_url`, `website`,
declarations.yml and the iOS `*_url.txt`, `ios metadata`, and the Play privacy policy (ship-declare). Save the Play
URL only once the certificate is ACTIVE: a URL saved before keeps "Failed to validate your privacy policy page's
SSL certificate" even after re-saving it: serve the same page at a second path (`firebase.json` rewrite `/privacy-policy` -> `/privacy.html`) and save that URL in Play (Pygmak, 2026-10-27). A new release on the app also clears it (Sandlog).

**Every ship-* skill ends with `$FL ship_status`** so the record never drifts, and the next step is whatever
the first `[ ]` line says. Do the `Claude:` steps yourself (ship-declare covers the browser ones); list the
`You:` steps for the user with their exact place, in store order.

## All apps: the Ship Board

The board is the Ship section of Nathan's dashboard, home.coldsnap.fr (the mind-palace site). **Only Winston,
his always-on home hub, writes it** (2026-12-11): a container there pulls every app repo with ship.yml, runs
`ship_board.py --refresh` every 3 hours and posts the rows to the dashboard (mind-palace
`scripts/winston-ship-board`). Never run `ship_board.py` on a PC to update the board; there is no board file
to commit. Winston only sees what is pushed, so after any ship step:

1. Record a step no API can read with `$FL ship_status done:<step>` (writes `fastlane/ship-done.yml`), then
   commit and push the app repo.
2. `node ~/Documents/GitHub/mind-palace/scripts/claude-link.mjs ship-check <App>`: Winston re-checks that app
   within a few minutes. `claude-link.mjs ship` prints the whole board (what's left, by app).
3. Say in a few lines which apps are all green and the open steps worth doing today, `You:` ones first.

Websites listed under `websites:` in `~/.ship/config.yml` (coldsnap.fr) get their own rows, group Website: HTTPS,
redirects, sitemap, Search Console, a portfolio entry for every app with ship.yml, the `?v=` asset stamp and each
app's privacy page, all read live by `ship_board.py`. A missing portfolio entry is Claude's to add.

The section has a **Today** list: Nathan's open steps whose own prerequisites are done, ranked by how many open
steps of the same app wait on them, then by minutes. The order and the minutes live in `ship_board.py`
(`AFTER`, `MINUTES`, `YOURS`): add a new step there when you add one to the lane. The ranking itself is in the
site's Worker (`shipSummary` in mind-palace `site/worker.js`). Nathan never ticks anything on the board. When
he says he did a step, check it (rerun `ship_status`; for a recorded step, look in the console or API first,
then `done:<step>`), push and `ship-check` it, and update the skill if the step taught something.

An app with no `fastlane/ship.yml` is not on the board; its notes live in `~/.ship/vault/SHIPPING.md` until
ship-init.

## Order of a full ship

1. Store records exist (you: Play app + first bundle, App Store Connect app).
2. Declarations (ship-declare): Data safety, App content, category and tags, App Privacy.
3. Security: App Check registered on Android and iOS (+ Play Integrity linked), APNs key for push apps,
   budget alert. Then App Check enforced on Firestore / Storage / Auth and Functions, but only once a release
   build that sends App Check tokens is what users run (Firebase > App Check > APIs shows mostly verified
   requests): enforcing earlier locks out installed apps. Enforcement is a change to a live backend: on the
   user's go only.
4. Production: ship-android `promote` + send for review; ship-ios check + submit.

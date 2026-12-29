# App screenshots and logo

The site shows **real app captures**, not mock-ups, wherever it shows "the app".

## Sources

| What | From | In the site |
| --- | --- | --- |
| Screens | `Desktop/Project/pennylog-screenshots/app-screens/{light,dark}/` | `src/assets/app/{light,dark}/<screen>.png` (1080×2400) |
| Logo | `pennylog-screenshots/play-store/screenshots/app-icon.png` (512, full-bleed) | `src/assets/brand/logo-mark.png` (rounded, 128), `logo-coin.png` (coin cut-out, 256), `public/favicon.png` (64), `public/apple-touch-icon.png` (180), `public/icon.png` (512, OG image) |

All capture sessions are on a Redmi (M2101K6P) with the seeded ₹ demo data (`tools/seed.py`: the Goa Trip
split, budgets, HDFC Bank) and the status bar repainted to read 9:41:

- **2026-10-10**, app `design-v1-1` (2.0.0, schema v11): the light set and the first dark set.
- **2026-11-01**, app `import-transactions` (schema v15): the dark versions of every screen that had only a light
  one, plus both themes of the new screens. The dark captures of existing screens use the same demo data as their
  light ones. The new screens (recurring, card bill, account groups, people, sub-groups, import) add
  `tools/seed_v15.py` on top: account groups, credit card bill settings and card spends, family people tags,
  recurring schedules and a Flat expenses sub-group. Sources: `app-screens/v15-{light,dark}/`.
- **2026-11-18**, app `feature/backup-cards-split-fixes` (schema v17): `split-between` in both themes, from the
  plain `demo.sqlite` so it matches `split-group`. Goa Trip → You → edit "Scooter rental" (₹1,800), Rahul and Priya
  unticked, so it reads ₹900 each; nothing is saved, so the other Goa Trip captures stay true. Scripted by
  `tools/shoot_v17.sh <light|dark>`, cleaned with `tools/clean_v15.py`. Sources: `app-screens/v17-{light,dark}/`.
- **2026-12-29**, app `master` (schema v22) showing only what 2.8.0 has: `widgets`, `savings-goals`, `lend-borrow`,
  `monthly-summary` and `app-lock` are new; `add-record` (calculator keypad, no sign before the amount) and
  `dashboard` (search and filter buttons, the savings goal card) replace the old ones. The data is
  `tools/seed_v22.py … 2.8`: the same October records plus three goals and four debts. `widgets` is the app's own Home
  screen widgets page, not a real home screen. Loaded with `tools/load.sh`, cleaned with `tools/clean_v15.py`.
  Sources: `app-screens/v22-{light,dark}/`.

## Which screen goes where

`<PhoneShot screen="…">` puts a capture in a phone frame. On the Features page a section shows one
or two phones. On small screens, and in the shorter sections, only the top ~60% of a screen shows; keep the important UI near the top of any replacement capture. When a dark capture exists, the frame shows it in the
dark theme and the light one in the light theme. Astro serves resized WebP versions (300/450/600/900 wide), so
phones never download the full PNG.

Every screen now has a light and a dark capture, so the dark theme never shows a light screenshot.

| Screen | Used on |
| --- | --- |
| `dashboard` | Home hero |
| `add-record` | Home gallery · Features "Track" |
| `widgets` | Home gallery · Features "Track" |
| `statistics` | Home gallery · Features "Understand" |
| `daily-calendar` | Home gallery |
| `monthly-summary` | Home gallery · Features "Understand" |
| `budgets` | Home gallery · Features "Plan" |
| `savings-goals` | Home gallery · Features "Plan" |
| `recurring-list` | Home gallery |
| `card-bill` | Home gallery · Features "Pay on time" |
| `who-pays-whom` | Home gallery · Features "Share" |
| `lend-borrow` | Home gallery · Features "Share" |
| `upi-qr` | Home gallery · Split "In the app" |
| `account-groups` | Home gallery |
| `people` | Home gallery |
| `export` | Home gallery |
| `import` | Home gallery |
| `backup` | Home gallery · Features "Keep" |
| `app-lock` | Home gallery · Features "Keep" |
| `split-group` | Split "In the app" |
| `split-summary` | Split "In the app" |
| `split-between` | Split "In the app" |
| `sub-groups` | Not used since 2026-11-18: the app no longer offers new sub-groups (schema v17). Still in `src/assets/app/` |

The light `export` capture is from 2026-11-01 too, because the screen became *Export & import* with an Import tab.
`accounts` was replaced by `account-groups`. Captured but not on the site yet: `card-settings`, `notifications`
and `recurring` (the repeat form), in `pennylog-screenshots/app-screens/v15-*`.

The home hero's floating cards quote the same demo data, so their numbers match the captures:

- the Shopping budget, "Almost used", ₹4,900 of ₹5,000;
- "Arjun pays You ₹2,750" from the Goa Trip.

The logo appears in the header, the footer, the favicon and touch icon, and as the spinning coin in the loading
intro.

## Refreshing captures

1. Re-capture with the workflow in `pennylog-screenshots`: `tools/seed.py` builds the demo database,
   `tools/seed_v15.py` adds the v15 data for the new screens, `tools/ui.py` drives the phone over adb, and
   `tools/clean.py` / `tools/clean_v15.py` repaint the status bar.
2. Copy the files over the ones in `src/assets/app/`, keeping the names. The source names are numbered
   (`01-dashboard.png`); the site names are not (`dashboard.png`).
3. Keep 1080×2400. The frame assumes that aspect ratio.
4. If the demo data changes, update the hero's floating cards and every `alt` text that quotes a number.

## Releases and the site's claims

Every claim on the site is about a released version. Recurring records, people tags and sub-groups shipped with
schema v12–v14; credit card bills, account groups, import and the Notifications screen with 2.5.0 (schema v15–v16);
"Split between", the new card reminder schedule, the calculator keypad and notification statistics with 2.6.0
(schema v17, on Google Play from 18 Nov 2026); search, app lock and an account's start and end balance with 2.7.0
(on Google Play from 25 Dec 2026); widgets, savings goals, lend and borrow and the monthly summary with 2.8.0
(schema v18-v19, on Google Play from 27 Dec 2026).

When the app gains a feature before it reaches Google Play, keep the site's claims about it on a branch and merge
it once that version is live, as was done with `app-v17-sync` for 2.6.0.

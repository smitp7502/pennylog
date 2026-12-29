# Changelog

Behaviour changes to the site, newest first. Each entry names the docs it touched.

## 2026-12-29

- **Screenshots of the 2.7.0 and 2.8.0 features,** in light and dark: home screen widgets, savings goals, lend and
  borrow, monthly summary and app lock, all added to the home gallery. The add-record and dashboard captures are retaken
  because both screens changed. → [screenshots.md](screenshots.md), [home-page.md](home-page.md)
- **Two phones per section on `/features`,** except card bills: a section's `shot` is now a `shots` list.
  → [design-system.md](design-system.md)

## 2026-12-27

Synced with the app's 2.8.0 changes (schema v18-v19). Kept on the `app-2.8.0-sync` branch until 2.8.0 was live on
Google Play, then merged.

- **Release note for 2.8.0** in `data/releases.json`, published on `/whats-new`. → [releases.md](releases.md)
- **New features on the site:** `/features` gains cards for home screen widgets, app icon shortcuts, savings goals, the
  monthly summary, lend and borrow, and its reminders (new `widgets`, `flag` and `coins` icons); four new FAQ answers
  (widgets, monthly summary, savings goals, money lent); four entries in the JSON-LD `featureList`.
- **Privacy policy:** says savings goals and money lent or borrowed are stored on the phone, that widgets show amounts
  on the home screen, and what a Lend & borrow reminder contains. → [privacy-policy.md](privacy-policy.md)

## 2026-12-25

Synced with the app's 2.7.0 changes. Kept on the `app-2.7.0-sync` branch until 2.7.0 was live on Google Play
the same day, then merged.

- **Release note for 2.7.0** in `data/releases.json`, published on `/whats-new`. → [releases.md](releases.md)
- **Search and app lock on the site:** two new cards on `/features`, plus one for
  filters, which the page never listed (new `search`, `lock` and `filter` icons), three new
  FAQ answers (finding an old record, locking the app, a forgotten PIN) and two entries in the JSON-LD
  `featureList`. "Stats per account" now mentions the balance at the start and end of the period.
- **Privacy policy:** says what app lock stores and that the app never gets your fingerprint, face or phone PIN, and
  lists the fingerprint and face permission. → [privacy-policy.md](privacy-policy.md)

## 2026-11-18

Synced with the app's 2.6.0 changes (schema v17). Kept on the `app-v17-sync` branch until 2.6.0 was uploaded to
Google Play the same day, then merged; 2.6.0 is published on `/whats-new`.

- **"Split between" replaces sub-groups.** In the app each expense now picks who it is for, and new sub-groups
  aren't offered. The hike story's last chapter and how-to steps describe ticking people under Split between (the
  numbers and payments are unchanged); the intro says the app lets you pick who each expense is for. `/split` "In
  the app" drops the `sub-groups` capture and says "Pick who each cost is for"; the Features card becomes "Split
  between some people"; both FAQ answers and the JSON-LD `featureList` say the same.
  → [hike-story.md](hike-story.md), [split-calculator.md](split-calculator.md), [screenshots.md](screenshots.md),
  [hike-assets-brief.md](hike-assets-brief.md)
- **Card bill reminders:** the Features card no longer says a reminder comes every morning until the bill is paid.
  They come daily in the last three days, ease off once the minimum is paid, and stop when the bill is paid.
- **Privacy policy:** "Split groups" also stores who each expense is split between. A new "Notification statistics"
  paragraph says what the app sends to Notification Manager (a random install ID, app version, platform, whether
  notifications are allowed, which notification) and that it signs up for update news for its own version.
  → [privacy-policy.md](privacy-policy.md)
- **New capture `split-between`** (light and dark): the expense sheet's Split between list, Goa Trip's scooter rental
  split between You and Arjun, ₹900 each. It joins `/split` "In the app" as "Pick who it was for", in place of the
  removed `sub-groups` capture. → [screenshots.md](screenshots.md)

## 2026-11-01

- **Dark screenshots for every screen.** `add-record`, `daily-calendar`, `upi-qr`, `export`, `backup` and
  `split-summary` had only a light capture, so the dark theme showed a light phone. Each now has a dark capture from
  the same demo data. → [screenshots.md](screenshots.md)
- **New app features on the site** (not on Google Play yet, see screenshots.md): a "04 · Pay on time" section on
  `/features` for credit card bills and account groups (Share and Keep become 05 and 06), "Accounts and groups",
  "Reminders you choose" and "Import from another app" cards; the home gallery gains recurring, card bill, account
  groups, people and import captures (13 in all, `accounts` replaced by `account-groups`); `/split` "In the app"
  gains a sub-groups capture; JSON-LD `featureList` adds credit card bills, groups and import; new `card` and
  `import` icons. → [screenshots.md](screenshots.md), [home-page.md](home-page.md)
- **Privacy policy:** what the app stores now lists account groups, credit card bill settings and notification
  switches; imported files are read on the phone and not uploaded; notifications include recurring and card bill
  reminders, each kind with its own switch. → [privacy-policy.md](privacy-policy.md)

## 2026-10-28

- **Privacy policy covers People and UPI IDs.** New "People and UPI IDs" section (what is stored, typed in by you, not
  uploaded, only save UPI IDs people gave you, a UPI ID can't take money, your real name in split groups, where people
  appear outside the app, removing a person) and a "People stay with you" card in the short version. "What the app
  stores" lists People; "Google Drive backup" says backups include People and UPI IDs and can be a local file;
  analytics says no UPI IDs or your name, only a rough group size; "Split expenses and sharing" lists what messages,
  QR images and pay links contain, and the UPI limits; "This website" describes `/pay` and that hosting logs can
  include a pay link's address; "Your control" adds removing a person. → [privacy-policy.md](privacy-policy.md)

## 2026-10-26

- **New `/pay` page** for payments shared from the app's split settle-up. It shows the payee, amount and UPI ID
  with Copy UPI ID / Copy amount buttons and never opens `upi://pay`, because UPI apps decline person-to-person
  payments started from a link (NPCI OC-76A). `noindex`, out of the sitemap, no intro screen (new `Base` prop
  `intro`), and `vercel.json` sends `Referrer-Policy: no-referrer` and `X-Robots-Tag: noindex` for it.
  → [pay-page.md](pay-page.md), [motion.md](motion.md#loading-intro)

## 2026-10-16

- **2.2.0 note added as a draft** (people tags, backup fix) and `app_config/android` raised to 2.2.0 with version
  code 19; the 2.1.0 entry's version code corrected from 14 to 18. → [releases.md](releases.md#the-apps-update-check-app_configandroid)
- **2.1.0 note published** on `/whats-new` now that 2.1.0 is live on Google Play (it was a draft, so the page still
  showed 2.0.0 as Latest). → [releases.md](releases.md#the-apps-update-check-app_configandroid)
- **Social card is now the app's coin icon only:** `public/og.png` shows the yellow coin with the white P (from the
  app's `drawable/large_ic_launcher.png`) on the dark background, replacing the headline and screenshot card;
  `og:image:alt` updated to match. → [seo.md](seo.md#social-card)

## 2026-10-14

- **Search Console:** added the Google verification file `public/googlecfa15c92f269386f.html`. → [seo.md](seo.md#after-deploying)
- **Domain moved to `https://pennylog-app.vercel.app`** (the old `pennylog-kohl` URL now redirects there):
  `site` updated, so canonicals, OG URLs, `sitemap.xml` and `robots.txt` use the new domain. → [seo.md](seo.md#domain-and-canonical-urls)
- **SEO:** `site` set to `https://pennylog-kohl.vercel.app`; canonical URLs without a trailing slash (`vercel.json`
  redirects the slashed form); generated `sitemap.xml` and `robots.txt` (replacing `public/robots.txt`); keyword-led
  titles and descriptions on every page; `robots`, full OG and `summary_large_image` Twitter tags with a new 1200×630
  `og.png` (`scripts/og-image.mjs`); JSON-LD (`WebSite`, `MobileApplication`, `WebApplication`, `FAQPage`,
  breadcrumbs) from `src/schema.ts`; `site.webmanifest`; 404 is `noindex`.
  - `/split`: H1 is now "Split expenses with friends, sorted in a minute."; new **How to split expenses with
    friends** steps and **Split bills for any group** use cases at the end of the page.
  - `/features`: lead names the app as an expense tracker, budget planner and bill splitter.
  - `/faq`: new questions "Is PennyLog free?", "Is there an iPhone version?" and "Is PennyLog a Splitwise
    alternative?".
  → [seo.md](seo.md)

- **App update check in Firestore:** new `app_config/android` document drives the app's "Update available" sheet,
  listing only releases up to the version code Google Play offers. `firestore.rules` now allows a public get of
  `app_config/{platform}` (no listing, no client writes); deployed. → [releases.md](releases.md#the-apps-update-check-app_configandroid)
- **2.1.0 release note** added to `data/releases.json` (sub-groups and the new + menu) as a **draft**
  (`published: false`): `/whats-new` shows up to 2.0.0 until 2.1.0 is live on Google Play. New two-step release
  flow (write ahead, publish the web note once live). → [releases.md](releases.md#the-apps-update-check-app_configandroid)
- **Restored the `releases` collection:** all four documents had disappeared from Firestore, leaving the page on
  "No release notes yet." Re-uploaded from `data/releases.json` with `scripts/seed-releases.mjs`.
- **Privacy:** the "Analytics and crash reports" section now says the app reads that public Firestore document and
  asks Google Play for updates at launch. → [privacy-policy.md](privacy-policy.md)

## 2026-10-13

- **Split calculator starts empty:** removed the built-in "Night out" example and the **Load example** and
  **Start fresh** buttons. The "Paid by" placeholder now reads "Add people". → [split-calculator.md](split-calculator.md#model)
- **Reduced-motion fix:** the reduced-motion rule forced full opacity on everything inside an animated block, so
  disabled buttons (like **Add expense**) looked active. It now resets only the reveal states, and the Features
  phones get their own reset. → [motion.md](motion.md#reduced-motion)

- **Features page layout:** each section is now a full-width heading, then a tinted stage panel beside a 2-column
  feature grid of matching height.
  - The stage shows the top of the real screen at a readable size, rising in on scroll and fading at the bottom.
    Before, the full-height phone took the whole screen on mobile and towered over the text on desktop.
  - The stage swaps sides each section on desktop and has an accent glow per section.
  → [design-system.md](design-system.md#layout-rules)

## 2026-10-10

- **What's new page:** a new `/whats-new` route, also in the nav, loads release notes live from Cloud Firestore
  (`penny-log-ae1c4`, `(default)` database in asia-south1). The first notes are 2.0.0 (the redesign), "Updates to 1.0"
  (dated milestones rebuilt from git) and 1.0.0 (24 Sep 2025). Visitors can read published notes only and no client
  can write. `data/releases.json` with `scripts/seed-releases.mjs` uploads them. The privacy page now mentions this
  Firestore request. → [releases.md](releases.md)

- **Real app screenshots and logo.**
  - The home hero now shows the real dashboard capture (light or dark), and its floating cards use the same demo data.
  - New home "A look inside" gallery with nine captures.
  - Each Features section shows a capture.
  - The split page's "In the app" section shows the group, UPI QR and summary-image captures.
  - The app logo is now in the header and footer, the favicon and touch icon, and the loading intro coin.
  - Export copy now says PDF **or Excel**, as the app does.
  - Added `docs/screenshots.md`, including the gap: recurring records, people tags and sub-groups have no captures
    because the captured build doesn't have them.
  → [screenshots.md](screenshots.md), [home-page.md](home-page.md)

- **Hide amounts copy:** in the app, the dashboard eye now masks only the balance card (balance, income, expense);
  the record list always shows its amounts. The Features card and FAQ answer now say so instead of "every amount".
  No doc covers these copy lines.

## 2026-10-09

- **Loading intro:** on the first load in a tab, a jade ₹ coin drops and spins, "PennyLog" writes itself, and a log
  line draws underneath. It shows for 1.5–3s, then the page lifts in with the hero entrance and count-ups playing in
  view. Skipped on later pages, under reduced motion and without JS; `?intro` forces it.
  → [motion.md](motion.md#loading-intro)
- **Home: record types are selectable.** The "Log it" mockup is now a working Expense / Income / Transfer switcher:
  a sliding highlight, the amount re-counted in the type's colour and sign, each type's own fields and an
  explanatory note, a "Save <type>" label, and keyboard radio-group controls. Added `docs/home-page.md`.
  → [home-page.md](home-page.md)
- **Hike story is now daytime:** the scene was recoloured from dawn/night to a sunny day (sky repainted, layers
  colour-mapped, dark birds), with drop-shadows on the white cards. The unused asset files (chapter vignettes,
  previews, manifest and the delivered pack) were deleted. The asset brief now specifies daylight and no vignettes.
  → [hike-story.md](hike-story.md#artwork), [hike-assets-brief.md](hike-assets-brief.md)
- **Hike story artwork:** the scene now uses the illustrated asset pack (`src/assets/hike/`, served as WebP).
  Hikers walk with stride frames in single file and face downhill on the way back. They change pose by chapter:
  thali and chai, then annoyed with a head-shake, then a thumbs-up hop. The flag sways and the birds flap. The
  mountain layer was cleaned and the two seated "eat" sprites rebuilt; the chapter vignettes weren't used.
  → [hike-story.md](hike-story.md#artwork)
- **Hike story assets brief:** added the prompts, file names and specs for illustrated scene layers, props, hiker sprites (6 poses × 4) and chapter vignettes. → [hike-assets-brief.md](hike-assets-brief.md)
- **Docs:** added `CLAUDE.md` and `docs/` (split calculator, hike story, design system, motion, privacy-policy
  sources) with a rule that behaviour changes update their doc.
- **Hike story:** added a scroll-driven illustrated story to `/split` explaining sub-groups: four friends on a hike,
  two race ahead, each pair buys its own food. → [hike-story.md](hike-story.md)
- **Split calculator:** the mobile result bar now only shows while the reader is in the tool, not over the story.
  → [split-calculator.md](split-calculator.md#mobile-result-bar)
- **Play badge:** all Play buttons became a black "GET IT ON / Google Play" badge with the four-colour logo;
  full-width on phones. The desktop header's "Get the app" uses a compact version.
  → [design-system.md](design-system.md#components)
- **Header:** sticky on all sizes; phones get a one-row bar with a hamburger menu (links, privacy, Play badge) that
  drops over the page with a backdrop. The theme button stays outside the menu.
  → [design-system.md](design-system.md#header-and-navigation)
- **Split calculator, simpler entry:** removed "Split equally among"; every expense is shared by everyone. Several
  names can be added at once with commas, and duplicates are skipped. Payer is now a dropdown and "what for" is
  optional. Added the mobile result bar.
  → [split-calculator.md](split-calculator.md)
- **Mobile layout fix:** sideways reveal slides are desktop-only, because they made the page wider than phones;
  `overflow-x: clip` on `html`; inputs at 16px to stop iOS zoom. → [motion.md](motion.md#scroll-reveals-srcscriptsrevealts)
- **Initial site:** Astro 7 + Tailwind v4 build of the design canvas, with pages `/`, `/features`, `/split`,
  `/faq`, `/privacy` and a 404, dark/light themes and page transitions.

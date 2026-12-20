# Ready Go Teach: Handoff Specification and Build Account

**Author:** Nicole Stewart · **Course deliverable:** 2026 Fall, E1 · **Status as of 19 December 2026:** live at https://whole-parsnip-473286.framer.app

This file has two parts:

- **[Part 1, Handoff specification](#part-1-handoff-specification):** everything a developer who has never seen Ready Go Teach needs to rebuild it, run it and keep it running.
- **[Part 2, Build account](#part-2-build-account-what-i-asked-ai-to-build-what-came-back-wrong-and-which-edge-cases-surfaced):** what I asked AI (Claude) to build, what came back wrong, and which edge cases surfaced along the way.

A companion file, `BACKEND-FUNCTIONS.md` (in the root of the project's source code), documents every backend function one by one. This handoff summarises it and does not repeat it. File paths in this document (`convex/…`, `framer/…`, `scripts/…`) refer to that source code.

---

# Part 1: Handoff specification

## 1. What the product is

Ready Go Teach helps **substitute teachers** walk into a middle school math class knowing what the class is working on.

A substitute enters the **school, grade, subject and date** of a job. The app works out from the district's **pacing guide** and **school calendar** what topic the class is most likely on that day. It then gives the substitute:

- **A Bridge Card** (grades 6–8 math): what students learned previously, what this unit teaches, where it is going next, a warm-up problem with its answer, what to watch for, and a question to ask.
- **A topic pack:** practice problems with answers, vocabulary, and up to three short videos (about 30 seconds, 2 minutes and 5 minutes) approved by the district.
- **A saved job history** with prep notes, and a way to rate how accurate and useful the result was.

**District admins** keep the district's data correct:

- schools;
- pacing guide topics;
- the school calendar (by form or by CSV upload, with a review-then-confirm step);
- the approved videos for each topic.

They also see substitutes' anonymous ratings. An **AI pre-screen** (Claude Haiku) gives admins a text-only opinion on each video candidate. It never approves or rejects anything.

The first and only district on the system is **Pasco School District** (Pasco, WA; email domain `psd1.org`).

## 2. Users and roles

| Role | How they get it | What they can do |
|---|---|---|
| **Visitor (not signed in)** | Anyone | Use the Lesson Finder read-only: look up a school, grade and date and see the result, the Bridge Card and approved videos. They can't save, vote or rate. |
| **Substitute** | Signs up at `/sign-in` with any email, confirms it with an emailed 8-digit code, and registers as "Substitute" | Everything a visitor can do, plus: save jobs with notes, delete jobs, rate a result (1–5 accuracy, 1–5 usefulness, comment), and give 👍/👎 on videos |
| **District admin** | Signs up with an email at a domain that belongs to a district (e.g. `@psd1.org`), confirms it, and registers as "District admin". They join that district automatically. | Manage the district's schools, pacing topics and calendar; upload, confirm or discard CSV files; find, preview, approve, unapprove and remove videos; block or unblock YouTube channels; re-run the AI pre-screen; see feedback; see the admin team |
| **Operator** (the site owner) | Has the Convex deployment credentials | Create districts and email domains, import reference data, create or delete accounts, remove admins. All through `npx convex run ...` (see §11) |

A person has exactly one role. Registration refuses to switch an account between substitute and admin.

## 3. Architecture

```
Browser
  │  Framer website  (whole-parsnip-473286.framer.app)
  │    - pages built from Framer canvas layers ("layered components")
  │    - small React code components/overrides for data, sign-in, forms
  │
  │  HTTPS: Convex HTTP API  (POST /api/query | /api/mutation | /api/action)
  ▼
Convex deployment  intent-hamster-46.convex.cloud   ← see the warning below
  │  database tables, queries, mutations, actions, scheduler
  │  Convex Auth (email + password + emailed code)
  ├──► Resend API         (sends confirmation and password-reset codes)
  ├──► YouTube Data API v3 (search for topic videos, server side only)
  └──► Anthropic API      (Claude Haiku pre-screen of video candidates, server side only)
```

> **Warning: the live site runs on the Convex *dev* deployment.** `intent-hamster-46` is a development deployment, but the published website calls it. Any `npx convex dev` or push changes production immediately. There is no separate production deployment yet. Creating one and pointing the site at it is the first recommended task (§14).

### Technology

| Piece | Technology / version |
|---|---|
| Frontend | Framer (project id `syeQ60OHB4tNZ6dTSb12`), React code components in TypeScript |
| Backend | Convex `convex@^1.48.0`, TypeScript |
| Auth | `@convex-dev/auth@^0.0.96` (pinned), `@auth/core@^0.41.1`, Password provider with email verification |
| AI | `@anthropic-ai/sdk@^1.23.0`, model `claude-haiku-5-5` |
| Tests | `vitest@^4.1.12`, `convex-test@^0.0.65`, `@edge-runtime/vm` |
| Email | Resend (HTTP API) |
| Video | YouTube Data API v3; players use `youtube.com` / `youtube-nocookie.com` embeds |

## 4. Repository layout

```
convex/                     Backend (deployed to Convex)
  schema.ts                 All tables and indexes
  auth.ts, auth.config.ts, http.ts   Convex Auth setup and its web routes
  convex.config.ts          Declares the environment variables the code reads
  access.ts                 Permission checks (requireUser, requireSubstitute, requireDistrictAdmin)
  accounts.ts               Profile, registration, "who am I", operator account tools
  districts.ts              District list, operator district tools
  admin.ts                  District admin dashboard API (schools, pacing, calendar, uploads, feedback, team)
  substitutes.ts            Substitute jobs, notes, feedback
  lessonFinder.ts           The Lesson Finder logic (public, read-only)
  bridgeCards.ts            Bridge Card import, getCard, forJob
  topicVideos.ts            YouTube search, approval queue, reject/block, votes
  videoLengths.ts           The 3 video length groups
  videoPrescreen.ts         AI pre-screen action (Node runtime)
  videoPrescreenCore.ts     Prompt, Claude call, strict JSON validation
  videoPrescreenData.ts     Pre-screen database functions and "Re-run"
  prescreenTypes.ts         Shared validators for the pre-screen result
  framerImport.ts, mathStandardsImport.ts, lessonFinderSeed.ts, migrations.ts   Operator data loaders and one-off fixes
  *.test.ts                 Automated tests (npm test)
framer/                     Source of the website's code components (edited here, bundled, uploaded to Framer)
  layers.json               Maps each canvas component name to its Framer module URL
  bundled/                  Build output: one self-contained file per code component
  legacy/                   Old versions, not on the site. Do not use.
data/                       Reference data loaded by the operator (seed JSON, Bridge Cards, extra practice problems)
scripts/
  build-framer-components.mjs   Bundles framer/*.tsx into framer/bundled/
  build-bridge-cards.py         Spreadsheet → data/bridge-cards.json
  build-lesson-finder-seed.mjs  Builds data/lesson-finder-seed.json
  framer-sync.sh                OBSOLETE (Framer's CLI was shut down 2026-12-18); see §10
  screenshots/                  Headless-Chrome screenshot and test driver
Bridge Cards Grades 6-8 Math (1).xlsx      Source of the Bridge Cards
math26-final-adoption-spreadsheet.xlsx     Washington 2026 math standards (source of mathStandards)
math-standards-framer-cms.csv              Standards as exported for the Framer CMS
BACKEND-FUNCTIONS.md        Function-by-function backend reference
```

`.gitignore` currently lists only `.env.local`. Before pushing this folder to GitHub, add `node_modules/` too.

## 5. Environment variables and secrets

Set them on the Convex deployment with `npx convex env set NAME value`. Never put them in the repository or the website. The code reads its own variables through the typed `env` declared in `convex/convex.config.ts`.

| Variable | Used by | Purpose | If missing |
|---|---|---|---|
| `JWT_PRIVATE_KEY`, `JWKS` | Convex Auth | Sign and verify session tokens | Nobody can sign in |
| `SITE_URL` | Convex Auth | The website address (`https://whole-parsnip-473286.framer.app`) | Sign-in links and redirects break |
| `AUTH_RESEND_KEY`, `AUTH_EMAIL_FROM` | `convex/auth.ts` | Send the 8-digit confirmation and password-reset codes via Resend. The sender's domain must be verified in Resend. | Sign-up and password reset fail with "Email confirmation is not set up yet…". This is deliberate. Never "fall back" to logging the code (see Part 2). |
| `YOUTUBE_API_KEY` | `topicVideos:refreshTopicVideos`, and `videoPrescreen` (to fetch a missing description) | YouTube Data API v3 | "Find videos" returns an error and changes nothing |
| `CLAUDE_API` | `videoPrescreen:prescreenVideo` only | Anthropic API key for the pre-screen | Each candidate is marked "Not pre-screened (CLAUDE_API is not set)" and stays in the queue |

The local `.env.local` holds only `CONVEX_DEPLOYMENT`, `CONVEX_URL` and `CONVEX_SITE_URL`, which `npx convex dev` writes. It contains no secrets.

The website has the backend address `https://intent-hamster-46.convex.cloud` written into it, in `framer/rgtUi.tsx` (`DEFAULT_CONVEX_URL`), `framer/BridgeCardOverrides.tsx` and `framer/videoVotes.tsx`. Some blocks also have a "Convex URL" property control in Framer. If you move to a new deployment, change all of them.

## 6. Data model

All tables are in `convex/schema.ts`. `BACKEND-FUNCTIONS.md` §2B lists every field. In summary:

**Tenancy and accounts**
- `districts` (name, slug, state, website). `districtEmailDomains` (districtId, domain). `districtMembers` (districtId, userId, joinedAt): who is an admin of which district.
- `profiles` (userId, role `substitute` | `districtAdmin`, displayName, phone).
- Convex Auth tables: `users`, `authAccounts` (hashed password), `authSessions`, `authRefreshTokens`, `authVerificationCodes`, `authVerifiers`, `authRateLimits`.

**District data**
Every district-owned row carries a `districtId`. It's optional in the schema only because of legacy rows.
- `schools`: name, grade band or explicit grades, contact fields, notes.
- `pacing`: one row per topic, for example `"Grade 7 — Topic 1 - Rational Number Operations"`. Its fields:
  - gradeLevel (`"Grade 7"`), subject, schoolYear (`"2026–27"`, with an en dash)
  - startDate/endDate (UTC-midnight milliseconds, end inclusive), and precision (`day` or `month`). Grade 8 pacing is month-only.
  - standards in three tiers as free text: `boulderStandards`, `rockStandards`, `butterflyStandards`
  - assessmentNotes, finderNotes
- `calendarEvents`: kind is one of `school-year`, `no-school`, `conference-conflict`, `conditional-makeup`, `testing-period` or `early-release` (which has a weekday 0–6). Also start and end dates, label, and optional grade levels.
- `uploads`: CSV uploads as drafts, then confirmed or discarded, with their rows and the problems found in them.

**Shared reference data (all districts)**
- `mathStandards`: the Washington 2026 standards, joined to Common Core codes (`commonCoreCode`), which pacing guides cite.
- `standardSummaries`: plain-language summaries by Common Core code.
- `bridgeCards`: 107 cards (Grade 6: 36, Grade 7: 37, Grade 8: 34). Each is linked to a pacing topic (`pacingId`).
- `topicResources`: practice problems (5 per Pasco topic), vocabulary and an optional library video per pacing topic.

**User activity**
- `substituteJobs`: a saved job, with a snapshot of the result, notes and feedback.
- `topicVideos`: video candidates per topic, with approval, rejection, vote totals and the AI pre-screen result.
- `topicVideoVotes`: one vote per substitute per video.
- `blockedChannels`: YouTube channels blocked per district.

**Data rules a rebuild must keep**
- Dates travel as `"YYYY-MM-DD"` strings at the API edge, and are stored as UTC-midnight milliseconds.
- **Rejected videos are never deleted.** They keep `status: "rejected"` so a later search can't re-add them. Older rows only have `removedAt`; `isRejected()` checks both.
- Saved jobs **snapshot** the school name, district name, status and topic titles, so history survives later edits and deletions.
- Deleting a pacing topic (directly, or by confirming an upload that leaves it out) also deletes its resources, its videos and the votes on them.

## 7. Business rules

### 7.1 Lesson Finder (`convex/lessonFinder.ts`, `runFindLesson`)

Input: district (optional; it defaults to the oldest district, which is Pasco), grade (`"K"`–`"12"`), subject, and date. The checks run **in this order**, and the first one that applies sets the status:

1. Date isn't a real `YYYY-MM-DD` date → `invalid-date`.
2. No `school-year` event covers the date → `out-of-range`.
3. No dated pacing rows for that grade and subject → `unsupported-grade` if the subject exists for another grade, else `unsupported-subject`.
4. Collect the calendar events active on that date that apply to this grade (events with no grade list apply to all grades).
5. A `conference-conflict` event → `conference-conflict`.
6. A `no-school` event, **or the date is a Saturday or Sunday** → `no-school`.
7. A `testing-period` event → `testing-period`.
8. No pacing topic whose start–end range contains the date → `no-topic-match`.
9. Otherwise → `supported-match`, with every matching topic (ordered by start date).

The result also carries flags:
- `earlyRelease`: an early-release event exists for that weekday.
- `conditionalMakeup`: the date is a make-up day that only counts if needed.
- `precision`: `"month"` when the guide only gives months.

Each matched topic includes:
- **Standards, by tier.** The pacing text is parsed into codes. Shorthand is expanded: `"6.NS.C.6a,b"` becomes 6a and 6b, and `"7.RP.A.2b-c"` becomes 2b and 2c. A lettered code falls back to its parent code when it isn't in the table. Each code comes with its Washington code, the standard text and the plain-language summary.
- **Resources:** practice problems, vocabulary and the library video.
- **Approved videos:** up to one per length (§7.3).

The website's substitute block shows a readable message for each status.

### 7.2 Bridge Cards (`convex/bridgeCards.ts`)

- **`forJob(grade, subject, date)`**
  - Only for Math, grades 6–8; otherwise it returns nothing.
  - It picks the unit from the spreadsheet's **Dates** column (e.g. `"Sep 3 - Oct 1"`), not from pacing, because Grade 8 pacing is month-only. Months August–December belong to the school year's first calendar year; January–July to the next.
  - It then estimates the card by spreading the unit's cards evenly over its date range.
  - Returns the unit, its card ids in order, and the index of the likely card.
  - The dashboard shows that card with **Previous/Next** arrows. "Next" on the last card does nothing.
  - If `forJob` returns nothing, the dashboard shows the older "Topic Pack" result instead.
- **`getCard(cardId)`** builds the card's display fields:
  - **"Previously":** the From standard, plus its tier (taken from an earlier card whose To standard is the same, otherwise from the pacing tier lists), plus the standard text. For a lettered code the text is the stem line plus that letter's part.
  - **"In this unit":** the To standard, its tier, and the plain-language summary (or the standard text if there is no summary).
  - **"Looking forward":** the codes cited in that column's text.
  - Then the bridge text, warm-up, answer, "watch for" and "ask".
  - **Videos:** approved videos first; otherwise the topic's library video; otherwise a YouTube *search* link labelled "Video search, not a reviewed direct video".
- **Linking cards to topics:** `importCards` links each card to a pacing topic by grade + "Topic N" + "first/second half", read from the pacing **title**. Not by slug: Grade 8 slugs are numbered differently from the topics. Importing again replaces cards by `cardId`. Removing a row from the spreadsheet does **not** delete its card.

### 7.3 Topic videos (`convex/topicVideos.ts`, `convex/videoLengths.ts`)

- **Lengths.** A video is grouped by its duration:

  | Group | Duration | Shown to substitutes as |
  |---|---|---|
  | `short` | under 1 minute | "30-second video" |
  | `medium` | 1 to 3 minutes | "2-minute video" |
  | `long` | 3 to 6 minutes | "5-minute video" |

  Videos of 0 seconds (live streams) or over 6 minutes are never saved or shown.
- **Find videos** (`refreshTopicVideos`, admins only):
  - The search words are `"Grade N <topic name>"`, with "Topic N:" removed from the topic name.
  - First search: 50 results, `type=video`, `safeSearch=strict`, `videoEmbeddable=true`, then one lookup for durations and details.
  - If the `short` or `medium` group got nothing new, one more search runs with `videoDuration=short`. If the `long` group got nothing new, one more runs with `videoDuration=medium`. That's at most 3 searches, about 300 of YouTube's 10,000 free daily units, so about 30 clicks a day.
  - It saves up to **3 new videos per group**, unapproved. It skips videos already saved for the topic (rejected ones included) and channels blocked for the district.
  - The whole search has a 10-second limit. On any failure or timeout nothing is saved, and the error goes to the dashboard and the log.
  - YouTube is **never** called from the browser.
- **Approval.** Admins may approve any number of videos per group. Substitutes see **one** per group: the best rated by `(up + 1) / (up + down + 2)`. A new video therefore starts at 0.5, and on a tie the earliest added wins.
- **Remove = reject.** The video is kept with `status: "rejected"`, an optional reason (up to 200 characters), who rejected it and when. It's hidden everywhere and never re-added.
- **Blocking a channel** (an optional checkbox on Remove) adds a district-wide `blockedChannels` row:
  - Searches skip that channel.
  - The channel's saved videos are hidden from admins *and* substitutes, even approved ones, but the rows aren't changed. Unblocking brings back every video that wasn't rejected one by one.
  - Matching is by YouTube channel id when both sides have one, otherwise by channel name. Videos saved before 2026-12-18 have no channel id.
- **Votes.** Only signed-in substitutes can vote, only on approved videos, and one vote per video. Voting again changes the vote; voting with `null` takes it back. The totals are kept on `topicVideos`.

### 7.4 AI pre-screen (`convex/videoPrescreen*.ts`)

- **When it runs:**
  - Every new candidate saved by "Find videos" gets `prescreenStatus: "pending"`, and **one** pre-screen is scheduled for it.
  - It runs again only when an admin clicks **Re-run pre-screen** (or **Run pre-screen**, on videos saved before this feature existed).
  - A video with a result is never screened again on its own.
- **What is sent:**
  - The system prompt, which is in `videoPrescreenCore.ts`. It tells Claude its role, that it can see only text, how to treat short videos, and what good/possible/poor mean.
  - The grade.
  - Up to 4 standard codes from the topic's tiers, with their text.
  - The video's title, channel and length.
  - The YouTube description, cut to its first 1,500 characters. If an older row has none, it is fetched from YouTube once, with a 5-second limit.
- **Call settings:** `claude-haiku-5-5`, `max_tokens: 300`, thinking disabled, `effort: "low"`, structured output (a JSON schema), a 20-second timeout, and `maxRetries: 0`.
- **The answer must be exactly** `{fit: good|possible|poor, reason: string (non-empty, at most 400 characters), concerns: string[] (at most 8, each at most 200 characters; 5 kept), suggestion: preview|skip}`.
- **Every failure leaves the video in the queue** with `prescreenStatus: "not_screened"` and a short `prescreenError`. The failures are:
  - no key, timeout, 401, 429, other HTTP errors, network errors;
  - a refusal, a cut-off answer, invalid JSON, or JSON of the wrong shape.

  There are no retries.
- **It never writes** `approved`, `status`, votes or anything outside the pre-screen fields, plus the description.
- **In the queue,** the dashboard shows it under the label "AI pre-screen (text only, not a review)".
- The full failure table is in `BACKEND-FUNCTIONS.md` Part 3. The known gaps are in §14.

### 7.5 Accounts and permissions

- **Sign-up:** a password of at least 10 characters, and the email is confirmed with an 8-digit code valid for 15 minutes. Signing in with an unconfirmed email sends a new code instead.
- **Registration** (`accounts:completeRegistration`):
  - Creates the profile.
  - Admins need a confirmed email whose domain is in `districtEmailDomains`. They then join that district.
  - It refuses to switch an account's role.
- **Every protected function works out who the caller is from their session token,** never from something passed in. The checks are in `convex/access.ts`:
  - `requireSubstitute`: the caller has a substitute profile.
  - `requireDistrictAdmin(districtId)`: the caller is a member of *that* district and has a confirmed email.
  - Ownership checks for jobs, schools, topics, events and videos.
- **Feedback shown to admins doesn't identify the substitute.**
- **Readable without signing in:** the Lesson Finder, `getSetup`, the district list, Bridge Cards, and `accounts:districtForEmail`. Practice problem answers and warm-up answers are public by design. The full list is in `BACKEND-FUNCTIONS.md` §1C.

### 7.6 CSV uploads (admin "Upload & confirm" tab)

The website reads the CSV in the browser and sends its rows. No file is stored.

- **Pacing columns:** Title, Grade, Subject, School Year, Start Date, End Date, Precision, Domain, Planned Teaching Days, Boulder Standards, Rock Standards, Butterfly Standards, Assessment Notes, Notes.
- **Calendar columns:** School Year, Type, Start Date, End Date, Label, Grades, Weekday.

What happens to the rows:
- Grades are tidied: `"6"` becomes `"Grade 6"`.
- Dates are checked. An unknown calendar Type is rejected in the browser with the row number.
- Problems are saved on the draft. **A draft with problems can't be confirmed.** The limit is 2,000 rows.
- **Confirming:**
  - **Pacing:** for each grade + subject + school year in the file, topics with the same title are updated (keeping their resources and videos), new titles are inserted, and **titles missing from the file are deleted, with their videos and votes.**
  - **Calendar:** each school year in the file replaces all of that year's events.
- **Before confirming,** the review screen shows what will be replaced ("live rows" vs "uploaded rows").

## 8. Screens (Framer pages)

| Page | Blocks / code files | Purpose |
|---|---|---|
| `/` | Static canvas | Marketing home |
| `/sign-in` | `AccountPanel.tsx` | Sign up, sign in, confirm email, reset password, finish registration, sign out. Afterwards it sends substitutes to `/substitute-dashboard` and admins to `/district-admin`. |
| `/district-admin` | `DistrictAdminDashboard.tsx` | Tabs: Schools · Upload & confirm · Pacing (each topic has a **Videos** button that opens the approval queue, with Preview, Approve/Unapprove, Remove with reason and block, the AI pre-screen, Re-run, and the blocked channels list) · School calendar · Feedback · Team |
| `/substitute-dashboard` | `SubstituteJobSearch`, `SubstituteLessonResult`, `SubstituteSaveJob`, `SubstituteJobList` (code components) + `SubstituteOverrides`, `BridgeCardOverrides` (code overrides on canvas layers) | Job search, Bridge Card with Previous/Next, warm-up, practice, vocabulary, videos with 👍/👎, "Topic Pack" fallback, save job, upcoming and past jobs with notes, feedback and delete |
| `/bridgecardtest` | `BridgeCardOverrides` | Shows one card (`?card=6-03`). It is set to **draft**, so it returns 404 on the live site; make it public on a branch preview to test with it. |
| `/visual_direction` | Static images | 13 screenshots of the app (not indexed by search engines) |

Old redirects: `/substitute`, `/lesson-finder` and `/substitute-old` all go to `/substitute-dashboard` (308).

The session is stored in the browser's `localStorage` under `rgt.convexSession` (`{convexUrl, token, refreshToken}`). Every block on every page shares it. `framer/rgtSession.tsx` refreshes the token and makes one `accounts:me` call per page.

## 9. Frontend house rules (required to keep the site editable)

The project rule is in `.claude/skills/framer-layered-components/SKILL.md`. Read it before touching the frontend. In short:

- **Visual parts are Framer canvas components**, built from layers and styled only with the shared color and text styles. Never use raw values. Components are layered Atoms → Molecules → Organisms → page.
- **Code is thin.** Code components and overrides only fetch data, handle sign-in, run controlled form inputs, and repeat live lists. They **import** canvas components (`import Button from "layer:Atoms/Button"`) and pass data through those components' variables. Prop names are the variable names in camelCase, events included: "Rerun Click" becomes `rerunClick`.
- **Pages are blocks.** Static parts are canvas layers, and live data reaches them through code overrides. Blocks share state through a store on `globalThis` (`framer/substituteStore.tsx`), because each code file is bundled separately.
- **Shared styles:**
  - Color styles: Ink, Paper, Mist, Sand, Stone, Border, Highlight, Border Hover, Shadow, and Error/Info/Success with their surfaces.
  - Text styles: Display, Heading 1–3, Lead, Body, Label, UI, UI Strong, UI Small, UI Link, and others.

## 10. Build, test and deploy

### First-time setup

1. Install the packages: `npm install`.
2. Connect a Convex deployment: `npx convex dev`. For a fresh project, create a **production** deployment as well, and point the website at it (§5).
3. Set up auth keys (`JWT_PRIVATE_KEY`, `JWKS`, `SITE_URL`) following the Convex Auth "manual setup" guide.
4. Set `AUTH_RESEND_KEY`, `AUTH_EMAIL_FROM`, `YOUTUBE_API_KEY` and `CLAUDE_API` with `npx convex env set`.
5. Create the district:
   ```
   npx convex run districts:createDistrict '{"name":"Pasco School District","slug":"pasco-sd","state":"WA","emailDomains":["psd1.org"]}'
   ```
6. Load the data, in this order:
   1. Standards: `mathStandardsImport:importStandards`, built from the standards spreadsheet.
   2. Schools and pacing: `framerImport:importSchools`, then `framerImport:importPacing`. Or create them in the admin dashboard, or upload CSVs.
   3. Calendar, resources and summaries: `npx convex run lessonFinderSeed:seed "$(cat data/lesson-finder-seed.json)"`. The file adds 18 calendar events, 25 pacing updates, 25 topic resource sets and 12 summaries.
   4. Practice problems: `npx convex run lessonFinderSeed:addPracticeProblems "$(cat data/extra-practice-problems.json)"`.
   5. Bridge Cards: `python3 scripts/build-bridge-cards.py "Bridge Cards Grades 6-8 Math (1).xlsx"`, then `npx convex run bridgeCards:importCards "$(cat data/bridge-cards.json)"`.
   6. If imported rows have no district: `districts:assignUnscopedRecords`. Then `migrations:cleanSchoolContactFields` (it removes the HTML from addresses imported from Framer).
7. Test accounts: `accounts:createConfirmedAccount` creates accounts with the email already confirmed, so you can test without email delivery. Pass a `districtId` for an admin on a non-district domain. The current test accounts are `sub.tester@readygoteach.test` and `admin.tester@readygoteach.test`. Their passwords are not stored in this repository.

### Tests

`npm test` runs 23 automated tests (`convex/accounts.test.ts` and `convex/topicVideos.test.ts`). They fake YouTube and Claude, so no API is called. They cover:
- **Permissions:** other districts' admins are refused, and only substitutes can save jobs or vote.
- **Registration rules.**
- **Videos:** the search filters, length groups, extra searches, de-duplication of rejected videos, blocking and unblocking, and votes.
- **The pre-screen:** validation, one call per video, no repeat screening, never approving or hiding, and the failure fallbacks.

### Deploying a change

1. **Backend first.** Run `npx convex dev --once` to push. Because the site runs on dev, this goes live immediately.
2. **Then the frontend.** Framer's CLI (`@framer/agent`) was shut down on 2026-12-18, so `scripts/framer-sync.sh` no longer works. Use the **Framer MCP server** (`https://mcp.framer.com/mcp`):
   1. Edit the canvas or the code. The first edit on `main` creates a branch automatically.
   2. Refresh each layer component's URL into `framer/layers.json`. These URLs are pinned (`…js@version`) and change after every canvas edit.
   3. Run `node scripts/build-framer-components.mjs <Name>` to bundle.
   4. Upload the bundle. Before overwriting a Framer code file, compare its hash with the old local bundle so no edit made in the Framer editor is lost.
   5. Publish the **branch preview** and test there.
   6. Merge the branch, check `publishing.status().changes`, and publish to production.
3. **Check the live site.** Confirm `/`, `/sign-in`, `/district-admin` and `/substitute-dashboard` return 200. Compare Lesson Finder output for a few searches before and after the change.

Ship the backend before the frontend whenever new screens depend on new backend fields. The reverse order shows empty lists.

### Testing signed-in screens without passwords

`scripts/screenshots/driver.mjs` runs headless Chrome over the DevTools protocol and is controlled through `c.sh` on port 9333.
- It puts a fake token in `localStorage`.
- It answers every Convex call that carries that token by running `npx convex run --identity` as the test user.
- Signed-in mutations and actions are refused, so nothing is written to the database.

Framer's own canvas screenshots can't load imported modules, so always test on a published branch preview.

## 11. Operator commands (not reachable from the website)

| Task | Command |
|---|---|
| Add a district | `npx convex run districts:createDistrict '{...}'` |
| Add or remove a district email domain | `districts:addEmailDomain` / `districts:removeEmailDomain` |
| Remove an admin from a district | `districts:removeMember '{"districtId":"…","email":"…"}'` |
| Create a confirmed test account | `accounts:createConfirmedAccount` |
| Delete an account and its data | `accounts:deleteAccount '{"email":"…"}'` |
| Re-run a stuck video pre-screen | `npx convex run videoPrescreen:prescreenVideo '{"videoRowId":"…","force":true}'` |
| Demonstrate the pre-screen failure path | the same command with `"timeoutMs":1` |

## 12. Costs and quotas

- **YouTube Data API:** 10,000 free units a day. "Find videos" uses about 100–300 units per click.
- **Anthropic:** one Haiku call per new candidate, plus any manual re-runs. Each call is about 600 input and up to 300 output tokens, a small fraction of a cent. **There is no spending cap in the code.**
- **Resend:** one email per code sent.

## 13. How to tell a rebuild is correct (acceptance checks)

1. **Pacing match.** Grade 7, Math, a date inside a Topic 3 range: the status is `supported-match` and the topic is Topic 3 with its tiered standards.
2. **Calendar statuses.**
   - A Saturday gives `no-school`.
   - A date in a testing window gives `testing-period`.
   - Grade 5 gives `unsupported-grade`.
   - A date outside the school year gives `out-of-range`.
3. **Bridge Card fallback.** Grade 6, 30 September 2026: the dashboard shows card **6-03**. A grade or date with no card shows the Topic Pack instead.
4. **Admin domain rules.** A new `@psd1.org` admin joins Pasco automatically. A non-district domain can't register as an admin.
5. **District isolation.** An admin of another district is refused on every Pasco record.
6. **Find videos.** It saves at most 3 per length, unapproved. Removing a video and running Find videos again doesn't bring it back. Blocking a channel hides its videos from substitutes.
7. **Votes.** A substitute's 👍 changes which approved video of that length is shown, once its score beats the others.
8. **Pre-screen.** A new candidate gets a result within seconds. With `CLAUDE_API` unset, it shows "Not pre-screened" and stays approvable.
9. **Tests.** `npm test` passes.

## 14. Known gaps and recommended next work

1. **Production deployment.** Create a Convex production deployment and point the site at it. Today, every backend push is live.
2. **Pre-screen stuck in "pending".** If the pre-screen action crashes before saving (for example on a server restart), the video shows "Pre-screening…" forever. The Re-run button is hidden, and the Re-run function ignores pending videos. Fix: treat "pending" older than a few minutes as re-runnable.
3. **Pre-screen details:**
   - The prompt asks for a one-sentence reason, but the code doesn't check that it is one sentence.
   - The refusal path is coded but has no test.
   - There's no daily AI spending cap.
   - YouTube descriptions are written by uploaders and go to the model as-is. A hostile description could sway the *opinion*, but it can't change approval.
4. **Things only tested with fake data.** A real end-to-end click (approve, remove with a reason, block, unblock, a substitute's vote) against the database hadn't been confirmed by a person when this was written. Video playback in the substitute player wasn't confirmed either, because headless Chrome often can't play video.
5. **Grade 8 inconsistency.** Pacing is month-only, so the Lesson Finder can say `no-topic-match` while `forJob` (which uses the spreadsheet's dates) still shows a Bridge Card, for example Grade 8 on Nov 10.
6. **Not built:**
   - `accounts:updateProfile` exists, but no screen offers profile editing.
   - Removing a Bridge Card from the spreadsheet doesn't delete it from the database.
   - Standards are Washington-only and not tagged by state.
7. **Old fields and data:**
   - `substitutes:findAndRecordJob` is kept for the legacy page only.
   - `pacing.districtId` and the other `districtId` fields are optional only for legacy rows.
   - `mathStandards.framerId` values point at a Framer branch that no longer exists.
8. **Repository hygiene.**
   - Add `node_modules/` to `.gitignore`.
   - `scripts/framer-sync.sh` is obsolete.
   - Re-running `framerImport:importSchools` would bring back the HTML-formatted addresses. Treat Convex, not the old Framer CMS, as the source of truth.

---

# Part 2: Build account: what I asked AI to build, what came back wrong, and which edge cases surfaced

I built Ready Go Teach with an AI coding assistant (Claude, in Claude Code), working in my Convex backend and my Framer project. Below is what I asked for, roughly in order, what came back wrong, and the edge cases each step uncovered.

My sources:
- **From October to mid-November:** the project notes the assistant kept as it worked.
- **From mid-November to 19 December:** the session logs, where my own requests are quoted.

## 2.1 What I asked AI to build

| When (2026) | What I asked for |
|---|---|
| Oct 25 | Put the Washington 2026 math standards spreadsheet into a Framer CMS collection and a Convex table, and design a "Standard Card" to show one standard. |
| Before Nov 9 | A Lesson Finder: given school, grade, subject and date, use the pacing guide and school calendar to say what topic the class is on, with standards, practice problems, vocabulary and a video link. |
| Nov 9 | Accounts and districts: email and password sign-in with email confirmation; substitutes and district admins; admins tied to their district by email domain; a district admin dashboard (schools, pacing, calendar, CSV upload with review, feedback, team); and a substitute dashboard that saves jobs, notes and ratings. Also a shared stylesheet of color and text styles for the whole site. |
| Nov 12–16 | Rebuild every screen from Framer canvas components ("layered components") so I can edit the design myself, with code kept to logic. Then split the substitute dashboard into separate blocks. |
| Nov 17–20 | Bridge Cards: put the spreadsheet into a Convex table, show a card on a test page, then "I want the bridgecardtest to replace the substitutelessonresult.tsx portion of the substitute dashboard." Delete unused pages, and make new test accounts. |
| Nov 20 | Document my design system on a `do-not-merge` branch, using the structure of Apple's Human Interface Guidelines, without changing anything that exists. |
| Dec 18 | A public `/visual_direction` page with my screenshots. |
| Dec 18 | **YouTube videos:** "Add YouTube videos to topics using the YOUTUBE_API_KEY…", with a `topicVideos` table, a search action (5 results, strict safe search, embeddable only, 10-second limit, never from the browser), approve and remove buttons for admins, and approved videos only for substitutes. Then, in later requests the same evening: a preview before approval; "subs don't have time for a 12 minute video"; three lengths instead of a min/max; thumbs up/down voting; and "When an admin removes a found video, don't delete it…", which became reject with a reason, block a channel, and an unblock list. |
| Dec 19 | Retake all screenshots. Add a **live AI pre-screen** to the video approval queue with Claude Haiku (my full spec: text only, JSON shape, validation, never approve, reject or hide, 20-second timeout, no retry loops, a Re-run button). Write the backend documentation. Write this handoff. |

## 2.2 What came back wrong

### Security and data integrity

1. **Confirmation codes could leak to the person signing up.** An early version had a fallback: if email sending wasn't set up, it logged the confirmation code. On a Convex *dev* deployment, log lines are sent back to the caller, so anyone signing up would receive their own code and could skip email confirmation. It was removed. Now, without the Resend key, sign-up fails with a clear message.
2. **The "dev" deployment is production.** The live website calls the Convex dev deployment, so every "test push" went live. This wasn't obvious from the names and was only caught by checking which URL the site called. Since then, every push needed my explicit OK, and the assistant compared Lesson Finder output before and after.
3. **A video picker that bypassed approval and never ran.** Before my YouTube request, a "Claude picker" (a daily job that asked Claude to choose three videos per topic) existed. When I asked for the YouTube feature, the assistant found two problems with it:
   - it needed an API key that had never been set, so the table it filled was empty;
   - its design showed videos to substitutes **without admin approval**.

   I had it removed.
4. **Unrelated duplicate names broke the bundles.** Framer code files have to be single files, so the build script concatenates shared helpers into each one. Two helpers that both defined a name (for example `CONVEX_URL`) collided.

### Misunderstood intent

5. **Video length.** When I said subs don't have time for a 12-minute video and I'd prefer "30 seconds to 5 minutes max", the assistant built a 30 s – 5 min **filter**. What I actually wanted was a *choice* of three lengths (about 30 seconds, 2 minutes, 5 minutes) for every topic, so the sub picks by how much time they have. The filter was replaced before it went live.
6. **"Voting" already existed, in the wrong form.** The ratings substitutes could already give (accuracy and usefulness, 1–5) were for the whole lesson result, not per video, so they couldn't rank videos. Per-video 👍/👎 had to be built.
7. **Remove used to mean delete.** My first video spec said "remove". As built, a removed video could come back on the next search, until I asked for "rejected" plus a reason, so the search skips it forever.
8. **A small deviation from my pre-screen spec.** I said to read the key "from process.env". The code reads it through the project's typed `env` wrapper, which is the same server-only setting. It was disclosed when I asked whether the call happens in a Convex action.

### The AI's output itself

9. **The pre-screen penalised short videos.** On the first live test, Haiku marked a 29-second video down for being too short. That's wrong for this product, because the 30-second slot is a refresher on purpose. The prompt now says not to count length against short videos.
10. **The pre-screen code is stricter in some places and looser in others than my spec.**
    - My "reason: one sentence" isn't enforced, only a 400-character limit.
    - The refusal case is handled ("model declined") but never tested.
    - A crash partway through leaves a video stuck on "Pre-screening…" with no Re-run button.

    The assistant found these when documenting the backend and reported them instead of hiding them.
11. **YouTube results are noisy.** The first real search for a Grade 6 data topic saved an Excel pivot-table tip and a "Rates and Unit Rates" video. That's why every video needs my approval, and why the AI pre-screen is advice only.

### Framer and tooling surprises

12. **Framer's built-in Embed component can't play YouTube.** It shows "Error 153" because it sends no page address. The admin preview player had to be a tiny custom code component.
13. **Framer's CLI was shut down mid-project** (2026-12-18). The sync-and-upload script stopped working. Work moved to Framer's MCP server, which needed a new upload method: upload the file, compare a hash, then write it.
14. **Layout bugs from the canvas:**
    - Bridge Card warm-up components were `position: fixed` and floated over the page.
    - A one-column grid on phones kept every row the same height, which left big gaps.
    - A Text component set to "auto" width took half a row.
15. **Invisible timing bugs.** The canvas components render *after* the code that measures them. Code that read padding from the canvas silently got nothing, and fallback values that matched the canvas hid the bug until one value was changed on purpose.
16. **Buttons submitting forms.** Canvas buttons render as real HTML `<button>`s, which submit any form they are in. Every button now has to be marked `type="button"`.
17. **Framer API quirks:**
    - Enum values are written as ids but read back as names.
    - Setting a text via the API wiped its font styling.
    - New text styles came with unwanted font features switched on.
    - An empty string falls back to the component's default text.
    - A variable named "Prompt" turned into `prompt1`.
18. **Convex Auth reported "code sent" differently** (`{tokens: null}`) from what the site's code expected (`{started: true}`). The site now treats both as "code sent".
19. **Misleading command output.** `npx convex codegen` printed "Uploading functions" but didn't deploy anything. That was checked by listing the deployed functions.

### Data problems in my own sources

20. **Spreadsheet links were misaligned.** In the standards spreadsheet, the OER Hub links on the K–8 tab aren't on their own rows. They had to be matched by the standard code inside each URL.
21. **Addresses had HTML in them.** School addresses and phone numbers came from the Framer CMS wrapped in HTML, with placeholders like "Pending verification". They were cleaned. Re-importing from Framer would undo that.
22. **Bridge Cards didn't line up with pacing.** Unit names in the card spreadsheet don't match pacing titles, and Grade 8 numbers its slugs differently. Cards had to be matched by grade + "Topic N" + "first/second half".
23. **Grade 8 pacing only gives months.** That's why Bridge Cards are dated from the spreadsheet instead, which creates the Grade 8 mismatch in Part 1 §14.

### Limits of AI-run testing

24. **Fake data only.** Most screen tests ran in headless Chrome with fake sign-ins, so they never touched real data. Real approve, remove, block and vote clicks were first exercised by me.
25. **Video playback** couldn't be confirmed in headless Chrome.
26. **Some actions were blocked by the assistant's own safety checks,** for example creating a temporary test account or publishing a branch preview. I did those myself.

## 2.3 Edge cases that surfaced

**Dates and the calendar**
- Weekends with no calendar entry: they are `no-school` by rule.
- Dates outside every school year.
- Conference days where sources disagree (`conference-conflict` takes priority).
- Make-up days that only count if needed.
- Testing windows, where no topic should be shown.
- Weekly early release on a set weekday.
- Calendar events for only some grades.
- Month-only pacing for Grade 8.
- A date that's a valid format but not a real date, such as 2026-02-30.
- The school year spans two calendar years: Bridge Card dates like "Sep 3 – Oct 1" have no year.

**Standards**
- Pacing guides cite sub-parts ("6.NS.C.6c") that the standards table only lists under the parent code.
- Shorthand like "6.NS.C.6a,b", "7.RP.A.2b-c" and "7.RP.A.2 a,d".
- High school standards repeat once per course.
- Some cards cite no forward standard at all (18 cards).
- One card (7-08) has no "Previously" standard text.

**Jobs and history**
- Saving the same school, grade, subject and date twice updates the job instead of duplicating it.
- A school deleted after a job was saved: the history keeps the name.
- A grade the school doesn't teach.
- A district id left out of the request falls back to the oldest district.

**Accounts**
- An admin's email domain isn't registered to any district.
- Trying to register an existing substitute as an admin.
- An unconfirmed email trying to sign in.
- Email sending not configured.

**Uploads**
- A file with errors can't be confirmed.
- More than 2,000 rows.
- An unknown calendar type.
- Confirming a pacing file silently deletes topics missing from it, and their videos and votes, unless the review screen is read carefully.

**Videos**
- Live streams report 0 seconds.
- Videos over 6 minutes saved before lengths existed: hidden, not deleted.
- A length group with no results needs a second, filtered search.
- A rejected video comes back in a later search: it's skipped.
- A blocked channel renames itself: its id still matches. But a different channel with the *same name* on old videos (no id) could be matched wrongly.
- A blocked channel's *approved* videos are hidden too.
- Unblocking must not bring back videos rejected one by one.
- New videos with no votes must still get shown.
- Voting on a video that was unapproved meanwhile.
- Voting the same way twice.
- The YouTube quota: about 30 "Find videos" clicks a day.

**AI pre-screen**
- No API key.
- A 20-second timeout.
- Rate limits.
- Invalid JSON, and valid JSON of the wrong shape.
- An answer cut off at 300 tokens.
- A refusal.
- An older video with no saved description.
- A topic with no standards listed.
- A re-run that fails after an earlier success: the old result is kept in the database, but the panel shows "Not pre-screened".
- A crash before saving: stuck "pending" (not handled yet).
- Untrusted description text going into the prompt.

**Framer**
- Branches created automatically by the first edit on `main`.
- Component URLs pinned to versions, which change after every canvas edit.
- Canvas screenshots that never load imported code.
- Phone breakpoints that report desktop sizes.
- A page that can't be deleted through the normal API call.

## 2.4 What I'd tell the next developer

- **Read Part 1 §14 first.** The production-deployment item matters most.
- **Never let the AI pre-screen, or any future AI feature, approve, reject or hide content.** Every AI result in this product is advice shown next to a human decision, and every failure must leave the item where a human can still act on it.
- **Test on a published Framer branch preview, never on the canvas, and push the backend before the frontend.**

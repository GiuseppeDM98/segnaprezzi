# Workflow — standing instructions

> **Standing instructions for any AI agent working on this repo.** They are not suggestions and not
> per-session: they hold until this file says otherwise.
>
> **They live in the repo, not in agent memory**: memory is per machine and per install, so the
> rules drift apart; a tracked file travels with the clone. An agent with persistent memory saves
> one pointer to this file, not the rules. If the owner states a new rule, it is added *here*, in that session's commit: to section 3 if it holds
> for this repo only; if it holds for every repo, ask the owner, because it enters the standard
> first (`claude-config/prompts/WORKFLOW_STANDARD.md`) and reaches the repos from there.
>
> Sections 1-2 are the portable standard, identical across every repo that adopts it. Section 3 is
> the only project-specific part: it says what "automate it yourself" and "show the
> before and the after" concretely mean *here*.

---

## 1. Session and collaboration rules

1. **Never commit without explicit approval.** Do not run `git commit` (nor `--amend`) until the
   owner gives the OK for that session's work. Finish it, show the artifact of section 2 (or, for a
   change of documents alone, summarise the diff), then ask. Branches and edits need no approval.
   **That one OK closes the session** (2026-12-17): commit, push, pull request, merge into the
   integration branch, session branch deleted, as far as section 3 goes. «Ok, solo commit» stops
   at the commit. Production is not part of it: it starts only on a yes of the owner that names it
   (2026-12-23), also given beforehand or by naming the production branch. The session then does it,
   following section 3: it waits for the deploy, looks at the live site and records it in the
   documents with a docs-only commit of its own, as is a fix asked or found after the OK: rule 3
   holds up to the OK. Only the steps that need a secret of the owner, or that the machine's
   permissions reserve to the owner, stay the owner's.

2. **One branch per session.** Before starting implementation work, create a new branch from the
   branch that is active at the start of the session, or from the integration branch (section 3) if that
   one belongs to an earlier session. Check which one it is; never assume `master`/`main`.

3. **One commit per session.** Everything from a session is squashed into a single commit.

4. **Always answer in Italian** when working on this repo. This applies to the conversational
   channel; code, identifiers and comments stay in English. **Every tracked document is written in
   the repo's documentation language** (2026-11-01): English in the open repos, Italian where the
   repo's documentation is Italian (its WORKFLOW.md says which). In an English-language repo, Italian
   is reserved for the UI text a document quotes, page and feature names and the owner's own words, quoted as such. A guide still in the
   other language is rewritten when a session rewrites it anyway, never in a session of its own.

5. **Questions and proposals are asked interactively** (2026-09-11). A decision that is the owner's —
   which layers to build, on which surfaces, a wording — goes through the agent's interactive
   question tool, in groups of four, one topic at a time, multi-select where the options are not
   exclusive, the recommended option first; never a numbered list of questions in prose. Each option
   says what it entails: a step left to the owner, a cost, what will be seen.

6. **Figures in tests are invented and round, never the owner's** (2026-10-12). A unit-test
   fixture, an E2E decoy or a seed carries amounts like 2500, 1120, 50: the owner's real data never
   enters the repo, not even as an expected value. A copy of real data that § 3 provides for the
   captures serves them only, and phase G removes it.
   **Nothing of the owner's real data in a tracked file or a commit message** (2026-09-20, 2026-10-15; code comments
   too since 2026-11-15): a draft, comment, critique, screenshot, fixture or example sentence takes
   invented figures and generic names, never an amount, holding, account, start date or family
   detail from the real data. A public repo has no exception; a private one may waive or narrow it
   only in § 3, with the owner's decision and its date. Public data that is not the owner's (a
   listed company's published accounts) is not the owner's data.

7. **After an audit or an analysis, stop and wait for the owner's go-ahead** (2026-10-19). An audit,
   a review or an analysis ends with the findings; no file changes until the owner has chosen which
   fixes to apply and in what order (through rule 5). The independent reading of section 2 is not
   such an audit: its fixes belong to the session.

8. **Dependencies: compare at session start, upgrade in a session of their own** (2026-10-26). If
   the repo has a lockfile, a session first installs from it with every server stopped (`npm ci`,
   `pnpm install --frozen-lockfile`; 2026-11-17: the audit reads the lock),
   then runs the package manager's audit and compares it with
   `doc/guide/dipendenze.md`, which records the date of the last audit, the framework version and
   every open advisory with the owner's decision. The answer is one line: «dipendenze: invariate
   dal <data>» or «N avvisi nuovi: …». A new advisory is written into the guide with its decision,
   asked through rule 5; nothing is upgraded in that session. An upgrade is a session on its own
   branch with its own verification; never `audit fix --force` or the command an advisory suggests:
   the version is chosen and installed by hand, preferring a release at least a few days old. A
   missing guide is created by the session that notices it (`TEMPLATES.md`). A repo without a
   lockfile skips this rule.

9. **`SESSION_NOTES.md` is the session's temporary container** (2026-10-26). A working file in the
   repo root, created at the start of the session and never committed. Before the documents step it
   ends with one block per thing learned: *Cosa* (what was done), *Perché* (the decision behind
   it), *Nota* (traps and measurements, dated), *Dove va a fine sessione* (`AGENTS.md`
   if it holds for the whole repo · `doc/guide/<tema>.md` if a domain lesson · `WORKFLOW.md` if a
   session rule · `CLAUDE.md` if project state · a comment at the right line if it is the why of one
   line). The documents step, which comes before the gates, writes every entry into its
   destination and deletes the file; a note that names no destination is lost. A `SESSION_NOTES.md` still on the
   remote means a session was not closed.

10. **The commit's «Model: … · effort …» line is never asked** (2026-11-18, 2026-12-17). A session
    that implements a spec writes its own model and the effort the spec names; without a spec it writes its
    own model, and the effort only if it knows it. The owner says so if they changed either.

---

## 2. Verification (*collaudo*)

The session that writes a change verifies it whole, before its single commit (2026-12-17). **Every
phase, A to G, is the agent's.** The owner reads one artifact at the end and answers: OK, or what to
change. This section says what must be true; the `collaudo` skill (`~/.claude/skills/collaudo/`)
holds the scripts and the page. Where the skill is missing (a cloud session), say so and follow this
section by hand.

### Five obligations

1. **You prepare the test data.** A throwaway script, never tracked, plants **decoy words** that
   exist nowhere else in the data (*fenicottero*, *ornitorinco*). Where a list changes: zero, one
   and many rows.

2. **Run the phases in a row**, without waiting for a go between them. Stop only for a step of the
   closed list in obligation 4: one step per message, with the exact command or page and its
   expected outcome.

3. **State the expected outcome before running, not after**: otherwise the reading bends to fit what
   happened.

4. **Automate every check.** Drive a real browser with a test identity, and verify against the
   database or the HTTP response, never the look of the page alone. See a new check fail once before
   you trust it. A guard takes the pair: one's own resource accepted, someone else's refused, same
   shape. **Only these steps are the owner's**: the yes to production, and those of its steps that
   need a secret of the owner · a real login (OAuth, MFA, a protected preview) · a real phone or
   device · a call to a paid model or service · paper · hardware or secrets. A spec names the step
   and its reason. A text that asks more of the owner is out of date: this list wins, and the
   session corrects it in the files it edits anyway.

5. **Show the before and the after in one artifact, then ask for the OK.** Before the first
   edit, capture on the starting code every screen that will change. At the end, capture them again
   with the same script, data, clock and widths. Use the copy of real data § 3 names, or fixtures
   when that copy lacks the state to show. With nothing visible, the pair is a measure or an answer,
   before and after. Captures of real data live only in the scratchpad and in the private artifact,
   never in a tracked file.

### The phases

| | Phase | What it establishes |
| --- | --- | --- |
| **A** | Invarianza | What worked before still works |
| **B** | Cambio di contesto | The new role or state is really active |
| **C** | Comportamento nuovo | It does what it must, and not what it must not |
| **D** | Sotto la UI | The same rules hold when the route is called directly |
| **E** | Casi negativi | Someone without rights is refused, with the right error |
| **F** | Prima e dopo | It looks, answers and reads right to the person who uses it |
| **G** | Ripristino | Configuration restored, fixtures and scripts removed |

Skip a phase that has no object, and say so. What a phase finds becomes a test. Phase F is three
checks:
- **Look**: open every pair yourself, beside probes for overflow, widths and console errors.
- **Use**: real clicks and keys on every control that changed. It answers, or says beside itself why
  it is off; a field keeps a long and a decimal value; the page holds still while content arrives;
  the time from click to answer is compared with the before.
- **Read**: list every new word, label and figure with what it counts. Recalculate each new figure
  from the raw data, not with the app's code. An agent that has not read the spec says what it
  understands. A rule of the owner's that the spec does not state becomes a question in the artifact,
  with the figure beside it: two at most.

**An anomaly blocks the commit**, even seen once: a wrong figure, a lost write, a control that does
not answer. Explain it and fix it, or put it at the top of the artifact for the owner to decide.
Never file it as a blind spot.

### The independent reading

After the last change to the code, read-only agents that have not seen the conversation compare the
diff with every criterion, decision and shared contract of the spec, and look for who else reads the
data it changes. Another agent tries to refute each finding. Fix what stands, with its test, and have
the fixes read again, until a round finds no runtime defect; after three rounds, what is left goes to
the owner. The same commit moves what is still true into the guides and deletes the spec: no later
session retires it. A step left to production stays in the series index until it is done.

### The suite and every long run

**Documents first, suite last** (2026-11-22). Finish every edit, documents included, before the
gates. Change nothing in the repo while the suite runs; if a file changes after, run it again.
**One launcher, one waiter** (2026-12-17): the skill's `corsa.mjs` runs it in view in the Terminal
panel, output not redirected; its wait, in the background, ends when the run ends, dies, goes silent
or loses a service. Write no other wait. Reds that follow a dead service are not results.
**A browser suite on a shared backend gives each worker its own data** (2026-11-26): a database,
project or tenant picked by the worker's index and seeded alike. Specs name no backend or session by
literal (one helper does), read nothing another file wrote, wait on conditions and not on time; the
trace is kept only on a retry; the whole run uses a production build. The worker count is measured,
and a test green only at its retry is read like a red. § 3 carries the line `Browser tests: workers <N> ·
isolation <mechanism> · whole run <wall> on <date> (<tests> tests)`; `workers 1` gives its reason.
Nothing else runs on the machine while the suite is measured or gated.

### The artifact

One private page in plain words, checked at 1280 and 390 before it is shown, its link in the last
message. In this order: what is asked of the owner and what could go wrong · what changes, for whom
and from when · what needs the owner's eye (words, figures, look) · the pairs, most important first,
identical ones counted in one line · the defects found · the phases · **what was not covered, and who
covers it** · the steps left to the owner. If the owner asks for a change, capture again the pairs it
touches and update the same page: the capture and seeding scripts stay in the scratchpad until the commit.

### Closing

`node ~/.claude/processi-collaudo.mjs` is the first gate (2026-11-09): zero, or none starts. Close
only what this session started; another session's processes are never touched, unknown ones only on
the owner's yes. The outcome is one line in `CLAUDE.md`; the signals, with one line on the defects
found and by whom, go in the commit message. *A verification that was not recorded counts as not
done.*

---

## 3. What this means in THIS repo

The rules above are the standard. This section is the local translation of obligations 4 and 5: it
changes from repo to repo and is the only part to rewrite when the tooling changes. It is written in
English, like the rest of this repo's documentation.

### The commands that exist

pnpm, Node 22+. The gates, in this order (`CONTRIBUTING.md` → "Quality bar"; the other commands are
in its "Everyday commands"):

| Purpose | Command |
| --- | --- |
| Collaudo count (first gate) | `node ~/.claude/processi-collaudo.mjs`: zero collaudo trees and forgotten services (the Next `dev` or `start` server), or the gates do not start (§ 2) |
| Lint | `pnpm lint` (Biome) |
| Types | `pnpm typecheck` |
| Unit tests | `pnpm test` (Vitest) |
| Browser tests | `pnpm test:e2e` (Playwright), last |

There is no CI workflow: these commands, run locally, are the gate. The only GitHub Action is the
monthly ISTAT refresh.

`playwright.config.ts` has four projects: `mobile` (Chromium, 390×844), `desktop` (smoke and
accessibility only), `offline-queue` and `pwa`. Its `webServer` builds and starts a PRODUCTION
server (`pnpm build && pnpm start`) on `http://localhost:3000`; `PORT=<n> pnpm test:e2e` moves it.
A dev server must not run beside it (`docs/guide/e2e.md` §4.41). Tests live under `tests/e2e/`.

Browser tests: workers 4 (Playwright's default on this machine, not measured against other counts) · isolation one local SQLite file shared by the workers, each spec on its own seed user or throwaway rows · whole run 1,6 min on 2026-11-27 (87 tests) · per-worker data and a measured count, still owed to § 2, are a session of their own

The suite and the whole Vitest run go through `corsa.mjs` (§ 2) without `--porte`: the suite starts
its own server, and the database is a file (2026-12-17).

### The isolated environment

No Docker, no emulator. Per `CONTRIBUTING.md` → "Development setup": `TURSO_DATABASE_URL=file:local.db`
in `.env.local` (no `TURSO_AUTH_TOKEN`), then `pnpm db:migrate` and `pnpm db:seed`.
`scripts/seed.ts` **refuses to run against anything but a local file DB** and wipes and recreates both
seed users, so it is the fixture mechanism obligation 1 asks for: extend it, or write a short-lived
script beside it, rather than invent another fixture path.

### Obligation 5: how to photograph the before and the after

- **The server**: `pnpm dev` → `http://localhost:3000`, started with `run_in_background`, checked
  with a `curl`, stopped by PID in phase G. Stop it before `pnpm test:e2e`. Anything about the
  service worker (offline page, caching, install prompt) needs `pnpm build && pnpm start` instead:
  `pnpm dev` serves no worker (`docs/guide/offline-pwa.md` §4.3).
- **No copy of real data here**: the captures use the seed users on `local.db`.
- **The identities**: two deterministic seed users, credentials in `scripts/seed-users.ts` (the single
  source, imported by `scripts/seed.ts` and `tests/e2e/fixtures/users.ts`). `SEED_USER` has a full
  dataset (fourteen months of prices); `SEED_USER_2` is minimal, and shows the thin dashboard.
  The own/other pair of obligation 4 never needs an ad hoc account.
- **Getting in from a script**: email and password, no OAuth, no MFA. Better Auth's own route,
  `POST /api/auth/sign-in/email`, called directly (`tests/e2e/helpers/auth.ts` → `loginViaApi`);
  save the context's `storageState` in the scratchpad and give it to the plan as `accesso`. A bare
  Node `fetch()` must send an explicit `Origin` header, or Better Auth answers
  `MISSING_OR_NULL_ORIGIN` (`docs/guide/auth.md` §4.19). The sessions under `playwright/.auth/` are
  the suite's: a `pnpm db:seed` wipes the users they belong to.
- **So the screen is not empty**: `pnpm db:seed`. Plant what a state needs with decoy words on top
  of it (below).
- **The pages that matter**, under `[locale]` (`/` is Italian, `/en` English): the dashboard `/`,
  `/scan`, `/scan/review`, `/add/manual`, `/add/fuel`, `/products`, `/products/<id>`, `/history`,
  `/settings`, `/login`, `/signup`, `/offline`. The widths: 390 first (a phone held one-handed
  in an aisle), 1280 for the desktop rail (≥ 1024 px).
- **Out of reach of a capture**: a fresh answer of the model (a paid call) and a real Blob upload
  (a secret). Intercept `/api/extract` with a fixture, as `tests/e2e/capture-flow.spec.ts` does,
  and capture the review screen it feeds; the route's own job is held by unit tests. The camera,
  the torch and installing on a home screen are a real phone's: what is measured instead is the
  `offline-queue` and `pwa` projects on the production build.

### Obligation 4: automate it here

Learned on the first collaudo against running code; the per-phase table of that run is in git history.

- **Fixtures**: a throwaway script at the repository root (the first was `collaudo-spec03.ts`; untracked,
  deleted in phase G) with invented decoy words (fenicottero, ornitorinco, quokka, narvalo), so a fixture is never
  mistaken for seeded or real data. The same trap as the E2E suites': words disjoint, the noun
  included (`docs/guide/e2e.md` §4.60). Cleanup is `pnpm db:seed`: no fixture survives by accident.
- **Expectations on disk before the run**: every check is `check(label, actual, expected)` inside the
  script, so the expected value is written before the script runs.
- **A real browser where the UI is under test** (phase C): Chromium at 390×844 with a real session,
  through /scan → /scan/review → confirm, asserting on the database afterwards. Where the UI is not
  under test (phases B, D, E), plain HTTP and direct service calls are faster and prove more.
- **Phase E's pair**: `SEED_USER`'s resource against `SEED_USER_2`'s, same route, same shape. Every
  query is scoped by `user_id`.
- **Reading the state, not the page**: `GET /api/export` returns the authenticated user's whole data as
  JSON and answers 401 anonymously; call it with the test session's cookies and assert on the body, as
  the E2E suite does. Where the export lacks a column (`ai_confidence`, `promo_kind`, the session
  statuses), a direct `@libsql/client` query in the throwaway script. Drizzle Studio (`pnpm db:studio`)
  is a human tool, not scriptable.
- **The suite's authentication** was designed so it is not improvised session by session:
  `tests/e2e/global-setup.ts` logs in both seed users once per run and parks `storageState` under
  `playwright/.auth/` (gitignored; the paths named once, `AUTH_STATE` in `tests/e2e/helpers/auth.ts`).
  The `/login` form is exercised only by the test of the form. A signup test's throwaway account is
  created with `POST /api/auth/sign-up/email` and deleted with `tests/e2e/helpers/db.ts` →
  `deleteUserByEmail` (direct DB access, guarded like `scripts/seed.ts`). If this design does not hold
  (for example the `webServer`/`globalSetup` order on the installed Playwright), fix the design, not a
  session script.

### The owner's steps here

The closed list of § 2, obligation 4, as it falls in this repo (2026-12-17):

- **The yes to production**: merging into `main` deploys, and the session merges on that yes (below;
  2026-12-23). Before it, a backup export. A migration on the
  production Turso database (`pnpm db:migrate` with the production credentials) goes before the merge
  when it adds a table or a column, after it when it drops one.
- **A real phone**: the camera and the torch, installing the app (Chrome on Android, Safari's share
  sheet on iPhone), Background Sync after the tab is closed on Android.
- **A paid call**: a real `claude-opus-5-5` extraction (`ANTHROPIC_API_KEY`).
- **Secrets**: a real Vercel Blob upload (`BLOB_READ_WRITE_TOKEN`, pulled from the Vercel project linked
  on the Mac, `docs/guide/capture.md` §4.7) and the production Turso credentials (`AGENTS.md` §3.3).

### Where things are recorded

- **Branches**: `main` is the default and the only integration branch (`origin/main` is the only
  long-lived remote branch; no `develop`, no `staging`). A session branch follows
  `DEVELOPMENT_GUIDELINES.md` → "Branch Naming" (`feature/…`, `fix/…`, `refactor/…`, `chore/…`).
- **The owner's «ok» stops at the pull request, opened** (2026-12-17): commit, push, PR. Merging into
  `main` deploys to production on its own (`vercel.json` enables deployments for `main` only, and
  the app runs as one environment, `README.md` → "Deploy"), so the session merges only
  when the owner writes «ok, unisci» (`gh pr merge <n> --squash`, `CONTRIBUTING.md` → "Pull
  requests"). The next session deletes the merged branch.
- **Local paths for the standard's rules**: this repo keeps its documentation under `docs/`, so
  `doc/guide/<tema>.md` of the standard is `docs/guide/<tema>.md` here (the dependency guide of rule 8
  is `docs/guide/dipendenze.md`). `COMMENTS.md` and `DEVELOPMENT_GUIDELINES.md` are in the root
  (moved from `docs/` on 2026-10-26).
- **The outcome of a verification**: `SESSION_NOTES.md` during the session (rule 9, introduced here
  on 2026-08-21); its outcome one line of the "Latest" entry in `CLAUDE.md` → "Current status", the
  signals in the commit message.
- **`Draft Release Temp.md`** carries what a user of the app sees, in its sections (New Features, Bug
  Fixes, Improvements, Security, Documentation, Technical).
- **Do not duplicate project conventions here.** Code and comments: `DEVELOPMENT_GUIDELINES.md`,
  `COMMENTS.md`; repo-wide patterns and traps: `AGENTS.md`; each area: `docs/guide/`; the aesthetic:
  `DESIGN.md`.

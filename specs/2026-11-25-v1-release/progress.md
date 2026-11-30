# Progress: Prepare the v1.0.0 release

## 2026-11-25 - Step 14: Record the branch, fix and release rules (ADR 0008, amend ADR 0005)

- **Status:** done
- **Branch:** `docs/branching-rules` (from `main` at `ca2d8fc`)
- **Changed:** `docs/adr/0008-branches-fixes-and-releases.md` (new), `docs/adr/0005-distribution-and-public-pages.md`
  (amendment "the repository is public before the first release"), `AGENTS.md` (Rules index range
  `0002`…`0008`; new "Branches and releases" section), `CONTRIBUTING.md` ("Make a change": branch names,
  changelog rule, a maintainers paragraph linking `docs/release.md`)
- **Verified:** `npx prettier --check` on the four files -> pass; `npx vitest run tests/licence.test.ts` -> pass
  (13 tests); `grep -n '0008' AGENTS.md` -> lines 60 and 67; the ADR 0005 amendment heading -> line 217.
- **Commit:** 88ebfd3 (squash-merged as #8)
- **Run by:** implement-phase (builder subagent, model Opus 5.5)
- **Proposed commit (builder):**

```
docs: record branch, fix and release rules in ADR 0008
```

- **Open issues:** The `docs/release.md` link in `CONTRIBUTING.md` is broken until Phase 1 step 4 creates
  the file (allowed by the plan). `release/v<version>` is named only in the maintainers paragraph of
  `CONTRIBUTING.md`, not in the contributor branch list.

## 2026-11-25 - Phase 0: Branch and release rules

- **Status:** done
- **Steps:** 14 done
- **File check:** pass (changed: `AGENTS.md`, `CONTRIBUTING.md`, `docs/adr/0005-distribution-and-public-pages.md`,
  new `docs/adr/0008-branches-fixes-and-releases.md`; all in step 14's Files; baseline untracked
  `brand/social-preview.png` and the spec folder unchanged by the builder)
- **Phase verify:** `npm run format:check && npm run lint && npm test && git branch --show-current` -> pass
  (format and lint exit 0; unit 42 files / 1696 tests and worker 2 files / 31 tests pass; branch
  `docs/branching-rules`)
- **Commit proposal:** (1) `docs: record branch, fix and release rules in ADR 0008`; (2) `docs: add the v1.0.0
release spec and plan` (spec folder; `brand/social-preview.png` stays untracked until step 13 on
  `release/v1.0.0`)
- **Open issues:** PR 0 must be merged before `release/v1.0.0` is created from `main` for Phase 1.

## 2026-11-25 - Step 1: Bump the version to 1.0.0 and cut the changelog

- **Status:** done
- **Branch:** `release/v1.0.0` (from `main` at `88ebfd3`)
- **Changed:** `package.json`, `package-lock.json` (root `version` and `packages[""].version` only, no
  install), `CHANGELOG.md` (empty `[Unreleased]`, entries under `[1.0.0] - 2026-11-25`), `tests/changelog.test.ts`
  (real file: Unreleased empty, 1.0.0 dated 2026-11-25, newest dated version equals `package.json`; empty-state test
  uses inline text; new render test of the real file)
- **Verified:** numstat 1/1 and 2/2; `npx vitest run tests/changelog.test.ts` -> pass (17); eslint and prettier
  -> clean; both builds -> pass; manifests -> `[ '1.0.0', '1.0.0' ]`.
- **Commit:** a54780b
- **Run by:** implement-phase (builder subagent, model Sonnet)
- **Proposed commit (builder):**

```
chore: release 1.0.0 and cut the changelog
```

- **Open issues:** none.

## 2026-11-25 - Step 2: Point the privacy pages at 1.0.0 and mark the repository public

- **Status:** done
- **Changed:** `site/privacy/index.html`, `site/en/privacy/index.html`, `site/ca/privacy/index.html` (lead line
  only: "1.0.0 and later", last reviewed 25 November 2026 in each language's format), `site/_build/config.json`
  (`repositoryPublic: true`, store URLs `null`), `tests/build-site.test.ts` (real build inputs expectation)
- **Verified:** prettier and eslint -> clean; `npx vitest run tests/build-site.test.ts tests/site-gate.test.ts
tests/changelog.test.ts` -> pass (610); diff stat shows the five files (plus step 1's test file).
- **Commit:** b286a91
- **Run by:** implement-phase (builder subagent, model Haiku)
- **Proposed commit (builder):**

```
docs: point privacy pages at 1.0.0 and mark repo public
```

- **Open issues:** none.

## 2026-11-25 - Step 3: Refresh the store listings and permission notes

- **Status:** done
- **Changed:** `store/listing.en.md`, `store/listing.es.md` (two bullets: the status as the sede printed it; the
  share timeline), `store/permissions.md` (re-checked against `wxt.config.ts`; privacy policy must be live
  before the Chrome submission; AMO build line points to `docs/release.md` "AMO reviewer notes"),
  `store/REQUIREMENTS.md` (Read dates 2026-11-25 on C1–C10 and A1–A7, A6 wording, four notes)
- **Verified:** `npx vitest run tests/licence.test.ts tests/brand.test.ts` -> pass (39); prettier -> clean;
  measurements: short description en 103 / es 125 (limit 132), AMO summary en 246 / es 250 (limit 250),
  short description equals `extensionDescription` in both locales; C6 topical keywords at most 5.
- **Store-rule re-read:** all 13 listed URLs read OK on 2026-11-25; no limit changed. Four pages were not read to the
  end (A3/A4 last 158 characters, A5 last 2912, A6 last 1332, A7 last 6662).
- **Commit:** 86d886d
- **Run by:** implement-phase (builder subagent, model Sonnet)
- **Proposed commit (builder):**

```
docs: refresh store listings and permission notes for 1.0.0
```

- **Open issues:** The ES AMO summary is exactly 250 characters (no slack). Mozilla announces Add-on Policies
  changes for 2026-12-01: re-read A7 if a submission is still pending then. AMO's default reviewer
  environment is Node 24.14.0 / npm 11.9.0 on Ubuntu 24.04, while `.nvmrc` pins 24.22.1. A8 (gecko id
  permanent) is not stated on the AMO page; it keeps its 2026-11-16 source. Screenshots were not compared
  with the new bullets (no claim conflicts).

## 2026-11-25 - Step 4: Write the release runbook and the AMO reviewer notes

- **Status:** done
- **Changed:** `docs/release.md` (new: before you start, ten owner steps with who acts and evidence, "If
  something goes wrong", "Patch release" per ADR 0008, "AMO reviewer notes", "Related")
- **Verified:** prettier -> clean; `## AMO reviewer notes` at line 183; 14 `store/` references; licence test
  -> pass (13).
- **Commit:** ab0293c, then f7fb0c7 (support email)
- **Run by:** implement-phase (builder subagent, model Sonnet)
- **Proposed commit (builder):**

```
docs: add the release runbook and the AMO reviewer notes
```

- **Open issues:** AMO notes are 2029 characters; `store/REQUIREMENTS.md` records no limit for that field.
  The notes name Node 24.22.1 but no build OS. The AMO form wording about minified
  code is from memory, to be read against the live form. Draft assets are downloaded in the browser (no
  `gh release download` for drafts). The 1.0.0 checklist result block is kept with the release evidence and
  added to the checklist in the post-release PR.
- **Fix (orchestrator, owner request):** runbook step 7 now names the support email `naciocheck@vgr.cat`
  (ADR 0005) instead of "a support email of your choice".

## 2026-11-25 - Step 5: Update the remaining version references

- **Status:** done
- **Changed:** `README.md` (badge `status: pre-release`; note "Version 1.0.0 is being prepared for the stores
  and is not published yet."; "checked for 1.0.0", to be proven by step 7; link to `docs/release.md`; Firefox
  paragraph matches step 12), `SECURITY.md` ("The project is pre-release.")
- **Verified:** prettier -> clean; licence and brand tests -> pass (39). The plan's grep is too broad (matches
  `10.1.0` in `package-lock.json` and bytes in two PNG baselines); the orchestrator re-ran it as
  `git grep -InE '(^|[^0-9.])(0\.1\.0|0\.x)' -- . ':!specs' ':!docs/pre-release-audit-2026-11-18.md' ':!package-lock.json'`
  -> only kept lines.
- **Kept:** `docs/manual-firefox-checklist.md` 0.1.0 result block and its notes, `docs/adr/0007-testing-strategy.md:55`
  (historical record), `docs/github-settings.md:156`, `tests/check-github-settings.test.ts` (example tag
  `v0.1.0`), `tests/feedback-page.test.ts:310` (sample report), `tests/site-gate.test.ts:838` (sample URL), the
  audit and past specs.
- **Commit:** 08c343b
- **Run by:** implement-phase (builder subagent, model Haiku)
- **Proposed commit (builder):**

```
docs: drop the 0.x wording from README and SECURITY
```

- **Open issues:** The "checked for 1.0.0" line is reverted if step 7 fails.

## 2026-11-25 - Step 12: Let an agent run the Firefox checklist (amend ADR 0007)

- **Status:** done
- **Changed:** `docs/adr/0007-testing-strategy.md` (amendment "an agent runs the Firefox checklist"; what an
  agent cannot observe is recorded as not observed, never PASS; fallback to a manual run), `AGENTS.md`
  (Standards line), `docs/manual-firefox-checklist.md` ("Who runs what", "Before you start" step 3 with
  `install_extension` under `firefox-agent --system`, "Data", closing note; checks and 0.1.0 record unchanged)
- **Verified:** prettier -> clean; amendment at line 33; "verified by hand" gone from `AGENTS.md`.
- **Commit:** 504ece5
- **Run by:** implement-phase (builder subagent, model Sonnet)
- **Proposed commit (builder):**

```
docs: let an agent run the Firefox checklist (ADR 0007 amendment)
```

- **Open issues:** Row 15 (an actual failed check) may need a real sede request and is not assigned to the
  owner yet; the 1.0.0 result block should say who ran it.

## 2026-11-25 - Step 13: Create the repository brand preview image

- **Status:** done
- **Changed:** `brand/README.md` ("GitHub social preview" section), `docs/github-settings.md` (plain note in
  "General" to upload the image; not an id entry), `brand/social-preview.png` unchanged and still untracked
- **Verified:** size `(1280, 640)`; chunks `IHDR`, `pHYs`, `IDAT`, `IEND` only; prettier -> clean;
  `tests/check-github-settings.test.ts`, `tests/brand.test.ts` -> pass (130); `tests/github-settings-doc.test.ts`
  -> pass (10).
- **Commit:** c2f8e2b
- **Run by:** implement-phase (builder subagent, model Haiku)
- **Proposed commit (builder):**

```
docs: add the GitHub social preview image and upload step
```

- **Open issues:** The upload is the owner's.

## 2026-11-25 - Phase 1: Version, changelog, privacy pages, store texts and runbook

- **Status:** done
- **Steps:** 1 done, 2 done, 3 done, 4 done, 5 done, 12 done, 13 done
- **File check:** pass (every changed file is in the Files of the step that reported it; `plan.md` and
  `progress.md` are the orchestrator's)
- **Phase verify:** `npm run format:check && npm run lint && npm run typecheck && npm test && npm run build:chrome && npm run build:firefox && npm run check:privacy && npm run check:site && npm run zip && npm run zip:sources && ls .output/naciocheck-1.0.0-*.zip && grep -rl '1\.0\.0' <six built pages>`
  -> pass (unit 42 files / 1697 tests, worker 2 / 31; privacy gate 56 files; site gate 15 pages; the three
  1.0.0 zips; six pages list 1.0.0)
- **Commit proposal:** seven commits, one per step (see the reply), then the spec log.
- **Open issues:** `test:e2e` fails on the visual baselines until Phase 2 (expected). Row 15 of the checklist, AMO notes build OS (see steps 3, 4, 12).

## 2026-11-25 - Step 6: Update the visual baselines that show the new text

- **Status:** done
- **Changed:** 51 images in `e2e/baselines/chrome/`: all 48 `site-*` (12 each of `site-404`, `site-changelog`,
  `site-landing`, `site-privacy`) and 3 `result-error-report-*` (`en-1280x800`, `en-412x915`, `es-1280x800`;
  `es-412x915` unchanged). None added, deleted or restored; every other image unchanged.
- **What changed:** changelog shows `1.0.0 2026-11-25` with its Added list; privacy lead line says 1.0.0 and
  25 November 2026; every site footer gains "Source code (GPL-3.0)" (repository block); the error report text
  says `version: 1.0.0`. In `site-404-*-es-1280x800` the longer "Código fuente (GPL-3.0)" moves the theme
  switcher to its own line under the credit (checked by the orchestrator: aligned and readable).
- **Verified:** `npm run test:e2e:update-baselines` -> pass (Chrome for Testing 158.0.8127.88, `system-ui` =
  DejaVu Sans); `git status --porcelain e2e/baselines` -> 51 modified, all expected; `npm run test:e2e` -> 6/6
  specs, 170 tests, `outside it 0`.
- **Commit:** a5b2ecb
- **Run by:** implement-phase (builder subagent, model Sonnet)
- **Proposed commit (builder):**

```
test: update visual baselines for the 1.0.0 site and report text
```

- **Open issues:** Run `/review-ui` on the changed images, especially the es and ca footers at 1280 where
  the new link wraps the row. Local Node is v24.22.0, while `.nvmrc` pins 24.22.1 (step 7 must use 24.22.1).

## 2026-11-25 - Phase 2: Visual baselines for the 1.0.0 text

- **Status:** done
- **Steps:** 6 done
- **File check:** pass (51 baselines in step 6's Files; `plan.md` and `progress.md` are the orchestrator's,
  with the Phase 1 commit hashes recorded)
- **Phase verify:** `npm run format:check && npm run lint && npm run typecheck && npm test && npm run test:e2e`
  -> pass (unit 1697, worker 31; E2E 6/6 specs, 170 tests, no visual mismatch; every network guard line
  `outside it 0`; `check-flow` reads seen 621 / answered 620 / outside 0, one request neither answered nor
  outside, not a gate failure)
- **Commit proposal:** (1) `test: update visual baselines for the 1.0.0 site and report text`; (2) spec log.
- **Open issues:** `/review-ui` on the 51 images; Node 24.22.1 for step 7.

## 2026-11-25 - Step 7: Rehearse the release from a fresh clone

- **Status:** done
- **Cloned:** `8cafbedab3cee1bb3d661f361dcfc9ecdaa10e80` (HEAD of `release/v1.0.0`) with `git clone --no-hardlinks`
  into the session scratchpad; clone clean after the run. Node `v24.22.1` (installed with nvm for this step),
  npm `11.19.1`, in the clone and in the sources directory.
- **Changed:** nothing in the repository.
- **Verified (clone):** `npm ci`, `format:check`, `lint`, `typecheck`, `npm test`, `build:chrome`,
  `build:firefox`, `check:privacy`, `check:site`, `zip`, `zip:sources`, `test:e2e` -> all exit 0. Unit 42 files
  / 1697 tests, worker 2 / 31, E2E 6/6 specs / 170 tests. Network guard: 622/621/0, 523/523/0, 376/376/0,
  346/346/0, 0/0/0, 1063/1063/0 (seen / answered / outside). Privacy gate: storage, alarms, notifications;
  one host; notices in every build. Site gate: 15 pages.
- **Manifests in the zips:** chrome `1.0.0`; firefox `1.0.0`, gecko id `naciocheck@vgr.cat`, `strict_min_version`
  128.0, `data_collection_permissions` required `none`. Sources zip: 374 files, `package.json` 1.0.0, `.nvmrc`
  24.22.1.
- **Rebuild from the sources zip** (commands in `docs/release.md` "AMO reviewer notes"): `npm ci`,
  `build:chrome`, `build:firefox`, `check:privacy`, `npx wxt zip -b firefox` -> all exit 0; `cmp` with the
  clone's Firefox zip -> exit 0 (byte-identical). The README line "checked for 1.0.0" is proven.
- **sha256** (identical in the clone and the sources rebuild; re-checked by the orchestrator):
  - `naciocheck-1.0.0-chrome.zip` `8194d37ad1735f4ff6e336c732b127e0dc236821cebe5c8ca4cdb62d30d38d29` (106014 bytes)
  - `naciocheck-1.0.0-firefox.zip` `54402e0aa821274fc8453064fc7459e7074378c68a41034997cc2ef52a8cd9c0` (106095 bytes)
  - `naciocheck-1.0.0-sources.zip` `5da2f1ef41ad8edcce7599e3c13913f10fc87e25b728da7bb1e6280b3513d325` (25650815 bytes)
- **Commit:** none (no repository change)
- **Run by:** implement-phase (builder subagent, model Sonnet)
- **Proposed commit (builder):**

```
none (no repository change)
```

- **Open issues:** `npm ci` warns about install scripts not covered by `allowScripts` (workerd x2, edgedriver,
  esbuild, geckodriver) and a deprecated `whatwg-encoding@3.1.1`; an AMO reviewer will see the same output.
  WebdriverIO warns that root-level compare options are deprecated. `check-flow` again shows one request seen
  but neither answered nor outside (622/621/0; Phase 2 had 621/620/0): consistent, not a gate failure, worth a
  look later. The draft's CI-built zips may differ from these checksums (different machine); the gate is the
  draft's own SHA256SUMS plus the rebuild in runbook step 4.

## 2026-11-25 - Phase 3: Clean-checkout rehearsal

- **Status:** done
- **Steps:** 7 done
- **File check:** pass (no repository file changed by the builder; `plan.md` and `progress.md` are the
  orchestrator's)
- **Phase verify:** `git status --porcelain` -> pass (only `plan.md` and `progress.md`, the orchestrator's log)
- **Commit proposal:** one commit, the spec log.
- **Open issues:** PR 1 (Phases 1 to 3) is ready for review and merge; Phases 4 and 5 wait for the store URLs.

## 2026-11-25 - Runbook step 5: Firefox checklist on the 1.0.0 draft package

- **Status:** done (agent rows by the orchestrator with the `firefox` MCP tools; owner rows by the owner)
- **Changed:** nothing in the repository; step 15 copies the block below into `docs/manual-firefox-checklist.md`.
- **How:** the draft asset was downloaded with `gh api` and checked with `sha256sum -c` against the draft's
  SHA256SUMS. Native `confirm()` dialogs are auto-dismissed by WebDriver, so the OK path was driven with a
  one-call `confirm` stub; file upload is not supported on `moz-extension://` pages, so the exported backup's
  bytes were attached to the file input with a `DataTransfer`. No "Check now" was clicked by the agent; nothing
  reached the sede.

### Result block for the checklist

Package: `naciocheck-1.0.0-firefox.zip` from the draft release `v1.0.0` (built from `ea04bdc`), sha256
`54402e0aa821274fc8453064fc7459e7074378c68a41034997cc2ef52a8cd9c0`, matching the draft's SHA256SUMS and the
local rehearsal. Loaded as a temporary add-on with the `firefox` tool `install_extension` in Firefox desktop
162.0 on Windows, started with `firefox-agent --system`. Browser language English, so the English UI strings
were checked; Spanish was checked through the language switch (row 12). Fake identities only.

| #   | Result (agent)                                                                                                                                                                                                                                               |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 1   | PASS: onboarding opened by itself on install, with every listed part                                                                                                                                                                                         |
| 2   | PASS: save message under the button, "Just added" card, second card moves the mark; preset message under the presets                                                                                                                                         |
| 3   | PASS: valid add appears at once as last card; empty label, invalid NIE, missing, impossible and future date refused                                                                                                                                          |
| 4   | PASS: prefilled edit, rename on card and History ("Edited on …"), history kept, Cancel restores; encrypted fields locked until **Show the data**, saving keeps them encrypted                                                                                |
| 5   | PASS: confirm text shown; card, application and history removed (native dialog answered by a script stub)                                                                                                                                                    |
| 6   | PASS: short passphrase refused; "Data encrypted…"; new application stored encrypted; wrong passphrase saves nothing; remove with wrong passphrase "Could not decrypt it…", with the right one back to plain; storage check `encrypted` for every application |
| 7   | PASS (owner, real sede and captcha)                                                                                                                                                                                                                          |
| 8   | PASS (owner, real check, native notification, toolbar badge)                                                                                                                                                                                                 |
| 9   | PASS: reminder saved, alarm scheduled for 23:40 fired and moved to the next week; the notification appeared (seen by the owner); turning **Notify me** off not run                                                                                           |
| 10  | PASS for content (380 px, one-line dates, per-card **Check now**, **Check all** with 3 applications, links on their own row); the real toolbar popup PASS (owner)                                                                                            |
| 11  | PASS: 41 source links all `rel="noreferrer noopener"`; "Observed on real files, not official" labels not linked; informational disclaimer visible                                                                                                            |
| 12  | PASS: es and en switch options, popup and guide (`lang`, `dir=ltr`); raw status unchanged; browser default restores English; the result page line "As the site printed it:" not observed (needs a check)                                                     |
| 13  | PASS: seven 20 px boxes on one row, 44 px labels, full-name tooltips, aligned with the field edge (928 px)                                                                                                                                                   |
| 14  | PASS (owner)                                                                                                                                                                                                                                                 |
| 15  | PASS (owner, failed check, Turnstile and the inbox)                                                                                                                                                                                                          |
| 16  | PASS on desktop: save, change and clear the filing date; numbered preview with attribution; Copy puts the exact text on the clipboard; refused copy selects the whole preview with the manual-copy hint. Android: PASS (owner)                               |
| 17  | After release                                                                                                                                                                                                                                                |

Audit retest (agent): Delete cancel preserves and confirm removes (PASS); disable cancel changes nothing, Lock
now says "Session locked." (PASS; the next check asking to unlock goes with row 7); export writes a real
`naciocheck-backup.json` without plain identities, the same bytes import back with merge, a cancelled merge
changes nothing, a plain backup is refused while encrypted, and the list redraws after import (PASS); alerts
with two outstanding changes and the full-form retest PASS (owner, real checks).

Result: rows 1–16 and the Audit Retest pass on Firefox desktop (agent and owner) and Firefox for Android
(owner), including the real sede check; row 17 after release.

Findings (Low, not blocking): an earlier success message stays visible next to a later error in the add form
and the backup section; the plain-import refusal shows a literal "Error: " prefix ("Could not import it:
Error: This backup contains unencrypted identities…").

## 2026-11-26 - Phase 4: store links, README and the 1.0.0 checklist record (steps 8, 9, 15)

- **Status:** done, on `docs/v1.0.0-store-links`; not committed.
- **Gate:** the owner reported the Chrome listing live
  (`https://chromewebstore.google.com/detail/naciocheck/ccbdnldmbdcoojlnoehdlofbkjipndfb`) and the AMO listing
  still in review with its URL assigned. Owner's decision: set both URLs now and hold the merge and
  `npm run deploy:site` until AMO approves. The AMO URL uses the form without a locale (Q5):
  `https://addons.mozilla.org/firefox/addon/naciocheck/`.
- **Step 8:** `site/_build/config.json` holds both URLs; the "real build inputs" test in
  `tests/build-site.test.ts` expects them. `npx vitest run tests/build-site.test.ts tests/site-gate.test.ts`:
  593 passed; prettier and eslint clean.
- **Step 9:** README badges link the listings (status badge `1.0.0 released`), the top note says 1.0.0 is
  released in both stores, the "not in the stores yet" warning and the "will be published" wording are gone,
  the install steps and "For developers" link the listings (reference links `[chrome-store]`,
  `[firefox-store]` after "Supported browsers"). SECURITY.md drops "The project is pre-release.". Prettier
  clean; `tests/licence.test.ts` and `tests/brand.test.ts`: 39 passed; the grep finds only the documented
  build-behaviour line ("Coming soon" in "The website").
- **Step 15:** `docs/manual-firefox-checklist.md` gains "## 1.0.0 run" (the result block above, verbatim) and
  "### Sign-off (1.0.0)"; `git diff --numstat`: 52 added, 0 deleted.
- **Phase verify:** `format:check`, `lint`, `typecheck`, `npm test` (1697 passed), `check:site` (15 pages)
  all exit 0; no landing page carries a "coming soon" label; the three changelogs link `releases/tag/v1.0.0`.
- **Next:** Phase 5 (step 10, site baselines with `npm run test:e2e:update-baselines`; step 11, close-out).

## 2026-11-26 - Step 10: Update the site baselines for the store links

- **Status:** done
- **Run by:** implement-phase (deepseek-builder, model deepseek/deepseek-flash, kilo session
  ses_de77e6e61ffesdU30ine32I56d)
- **Changed:** 12 images, all `e2e/baselines/chrome/site-landing-*` (light and dark × es, en, ca × full1280,
  full412). The install buttons now read "Install on Chrome" / "Install on Firefox" and link the store URLs;
  the page is 7 px taller, which shifts the content below the hero. No extension-page image and no other
  site image changed (the source-code and changelog release links were already captured in step 6).
- **Verify:** `npm run test:e2e:update-baselines` -> pass (152 regenerated, Chrome for Testing 158.0.8127.88,
  `outside it 0`); `git status --porcelain e2e/baselines` -> only the 12 `site-landing-*` images;
  `npm run test:e2e` -> first attempt failed on a transient DNS error (`getaddrinfo EAI_AGAIN
googlechromelabs.github.io`) in one worker, the retry passed (6/6 spec files, no visual mismatch, every
  guard line `outside it 0`).
- **For `/review-ui`:** the 12 `site-landing-*` images above.
- **Commit:** uncommitted, proposed "test: update site landing baselines for the store links"
- **Proposed commit (builder):**

```
test: update site landing baselines for the store links
```

## 2026-11-26 - Step 11: Close the spec and list the owner's post-release checks

- **Status:** done
- **Run by:** implement-phase (deepseek-builder, model deepseek/deepseek-flash, kilo session
  ses_de77e6e6bffeuV09Nv1At4ZGT6)
- **Changed:** `spec.md` frontmatter: `status: done`, `status-date: 2026-11-26`. The audit's "Landing site"
  row is unchanged: the owner has given no decision on it.
- **Verify:** `head -5 specs/2026-11-25-v1-release/spec.md` -> `done`, 2026-11-26;
  `npx prettier --check specs/2026-11-25-v1-release/spec.md` -> pass.
- **Owner's post-release checks (none done):**
  - Wait for the AMO listing to be approved; open `https://addons.mozilla.org/firefox/addon/naciocheck/`
    and confirm it resolves without a locale segment. Merge PR 2 only then.
  - `npm run deploy:site` after the merge.
  - "Landing site" and "Landing polish" checks from `docs/pre-release-audit-2026-11-18.md`: Catalan wording;
    Chrome and Firefox rendering, including `docs/manual-firefox-checklist.md` row 17; the theme switcher in
    Firefox and Safari; high contrast; screen reader; Turnstile on the feedback page; the axe colour-contrast
    look.
- **Commit:** uncommitted, proposed "docs: close the v1.0.0 release spec"
- **Proposed commit (builder):**

```
docs(v1-release): close the v1.0.0 release spec as done
```

## 2026-11-26 - Phase 5: Post-release baselines and close-out

- **Status:** done
- **Steps:** 10 done; 11 done
- **File check:** pass (12 `site-landing-*` images for step 10; `spec.md` for step 11; `plan.md` and
  `progress.md` by the orchestrator)
- **Phase verify:** `npm run format:check && npm run lint && npm run typecheck && npm test && npm run check:site && npm run test:e2e`
  -> pass (1697 unit tests; site check 15 pages; e2e 6/6 spec files, 170 tests, no visual mismatch, six
  guard lines `outside it 0`)
- **Commit proposal:** "test: update site landing baselines for the store links"; "docs: close the v1.0.0
  release spec"
- **Open issues:** hold the merge and `deploy:site` until AMO approves the listing; run `/review-ui` on the
  12 landing images.

## 2026-11-30 - AMO approval: the merge gate is cleared

- **Status:** done; not committed.
- **Gate:** the owner reported both listings published. Checked: `https://addons.mozilla.org/firefox/addon/naciocheck/`
  returns 200 with no locale redirect, and the AMO public API reports the add-on `public` with 1.0.0
  `public`; the Chrome listing returns 200.
- **Owner's next steps:** push `docs/v1.0.0-store-links` and open its PR (none exists yet), merge it, then
  `npm run deploy:site`. The "Landing site" and "Landing polish" checks in
  `docs/pre-release-audit-2026-11-18.md` and `/review-ui` on the 12 `site-landing-*` images are still open.

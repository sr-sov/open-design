# Open Design Reference Harness Roadmap

## Intent

Turn Open Design's website-cloning workflow into a dependable harness for
studying, reproducing, and adapting web references. A visually convincing
screenshot must never hide broken assets, interactions, routes, privacy
leaks, or an unsafe publication posture.

The recommended path is deliberately incremental and non-invasive: leave the
official `web-clone` skill intact, build a separately named companion skill,
and prove its evidence contracts on a regression corpus. Feed the findings
upstream before proposing any change to bundled Open Design behavior.

## Executive recommendation

Build around three independent guarantees:

1. **Provenance and permission:** record where each borrowed observation came
   from, what the user intends to do with it, and whether exact reuse is safe.
2. **Runtime closure:** prove that every required local surface resolves and
   applies its declared resources, not merely the fallback resources selected
   by one browser at one width.
3. **Perceptual and behavioral fidelity:** compare layout, typography, media,
   motion, routes, and interaction states after the runtime is known-good.

No composite score may override a failed hard gate. A perfect desktop pixel
diff does not compensate for an absent stylesheet, a broken menu, or a
missing responsive asset.

## Recommendation: add a companion, not a fork

Create a provisional user-managed skill named `verify-reference-runtime`.
Apply it after `web-clone` or whenever a reference-based implementation looks
correct but may have broken assets, routes, responsive states, or preview
surfaces.

The companion should:

- consume the official skill's existing `RECON/`, `NOTES.md`, clone, and audit
  artifacts without changing their schemas in place;
- add runtime-closure and state-coverage evidence as separate files;
- remain useful with future `web-clone` versions through capability detection,
  not assumptions about one exact script version;
- degrade to a documented manual audit when expected upstream artifacts are
  absent;
- avoid duplicating the source-first cloning method already maintained by the
  Open Design community;
- remain removable without changing or corrupting the official skill.

A reference document alone cannot trigger or enforce the audit. The durable
shape is therefore a small companion skill whose `SKILL.md` owns the workflow
and whose detailed contract lives in `references/runtime-closure.md`. Add a
deterministic script only after the reference-only workflow has been tested on
more than this single project.

## What this session exposed

The current tools are individually useful but do not form a closed proof:

- `recon-site.mjs` defaults to 1440/768/390 and records an image's
  `currentSrc` as its primary source. This captures what one browser selected,
  but can hide a broken declared `src` behind a working `srcset` fallback.
- `asset-harvest.mjs` performs its browser harvest at 1440px. Assets selected
  only at mobile, tablet, high-density, dark-mode, hover, open-menu, or
  lazy-loaded states may never enter the manifest.
- `interaction-probe.mjs` accepts one width per run, discovers only initially
  visible controls, and records network status only for XHR/fetch. Resource
  404s, responsive state transitions, and deferred footer assets can escape.
- `audit-clone.mjs --strict` checks aggregate presence: some local images,
  some font files, and required colors somewhere in source. It does not prove
  that every declared reference resolves, decodes, applies, or is selectable.
- `od-preview-rewrite.mjs` only rewrites a root-relative path when a matching
  file already exists. Missing paths remain unresolved without producing a
  closure report, so repair and validation are disconnected.

The Ori defects were therefore not five unrelated bugs. They were different
symptoms of one missing invariant: **the local artifact did not have a
machine-verified resource-and-state contract before visual scoring began.**

## Steelman review: decisions to keep or change

| Decision | Verdict | Rationale |
|---|---|---|
| Add a machine-readable runtime-closure gate | **KEEP** | This addresses the root cause and creates a reusable completion signal. |
| Require `file://` and HTTP for every project | **CHANGE** | Static mirrors should prove both when supported; module-based/framework apps should declare HTTP/srcDoc as their required surfaces instead of failing on an invalid file-runtime assumption. |
| Test a fixed list of six widths | **CHANGE** | Keep canonical sentinels, but derive additional tests from the reference's media queries and test just below/above each load-bearing breakpoint. |
| Fail every external URL | **CHANGE** | Classify dependencies as local-required, intentionally external, mocked, blocked, or unresolved. Only accidental/unapproved dependencies are failures. |
| Add more checks directly to `audit-clone.mjs` | **CHANGE** | Do not grow a regex scanner into a browser/runtime engine. Produce typed evidence first; make the audit consume it. |
| Update `local-app-qa` with clone rules | **CHANGE** | Keep that skill generic. It should call or recommend the shared closure checker when the project is a clone, not own provenance or fidelity policy. |
| Build a full Reference Lab UI immediately | **CHANGE** | First dogfood schemas and gates in the skill. Productize only after they survive several reference classes. |
| Modify the bundled `web-clone` skill now | **CHANGE** | Preserve upstream ownership. Prove the gap and proposed contract in a distinct companion, then ask maintainers whether any part belongs upstream. |
| Keep a global fidelity score | **KEEP WITH LIMITS** | Useful for trend reporting only. Shipping requires every P0 gate to pass independently. |
| Default “taking inspiration” to faithful cloning | **CHANGE** | Exact study, pattern extraction, and branded adaptation are different modes with different legal and product expectations. |

### Refuted critiques

- **“Visual diffs are too flaky to use.”** Refuted. They remain valuable after
  fonts, animation timing, content, and dynamic regions are stabilized. The
  flaw was treating them as sufficient evidence, not using them at all.
- **“Browser fallbacks should always fail.”** Refuted. Intentional fallbacks
  are valid. The harness should fail a declared candidate only when it is
  required or selectable in the tested matrix and cannot resolve.
- **“Everything should move into the core product now.”** Refuted. Skill-local
  dogfooding is the cheaper way to discover the right schemas and avoid
  locking unstable clone assumptions into public contracts.
- **“This one difficult session proves the official skill is badly designed.”**
  Refuted. It proves a reproducible gap in the version and scenario we used.
  General claims require a broader corpus and maintainer review.

## Product model: three explicit modes

### 1. Faithful study

- Goal: reproduce the source as closely as possible for local study,
  migration, or explicitly licensed reuse.
- Default when rights are unclear: local-only; public export carries a block
  or explicit acknowledgement requirement.
- Output emphasizes byte/source fidelity, route coverage, and exact visual
  comparison.

### 2. Pattern extraction

- Goal: understand and reuse principles rather than branded expression.
- Capture layout rhythm, component anatomy, typography roles, motion grammar,
  interaction patterns, and content hierarchy with evidence and confidence.
- Do not carry source logos, copy, photography, tracking, or proprietary code
  into the new artifact.
- This should be the default for requests framed as “take inspiration from.”

### 3. Branded adaptation

- Goal: apply selected reference patterns to the user's own brand, content,
  and product requirements.
- Require an editable carry-over matrix: what to preserve, reinterpret, or
  discard across structure, type, color, motion, media, and interactions.
- Run both fidelity-to-intent and source-residue/originality checks before
  shipping.

## Proposed evidence architecture

### A. Reference contract

Create a small, editable source-of-truth file before capture:

`REFERENCE_BRIEF.md` or a typed equivalent should record:

- target URLs and route scope;
- selected mode and intended publication surface;
- required preview surfaces (`http`, Open Design srcDoc, optional `file`);
- capture budget and authenticated/public status;
- dependency policy and approved external hosts;
- aspects to study or carry over;
- known permission, license, attribution, and replacement requirements;
- explicit exclusions such as login, payment, personal data, and destructive
  actions.

### B. Evidence graph

Replace disconnected manifests with a versioned graph under `RECON/`:

- **Resource nodes:** declared URL, owner file/element/rule, resolved URL,
  local path, content hash, media type, byte size, provenance, and policy.
- **Observation edges:** declared, requested, selected, loaded, decoded,
  applied, blocked, redirected, or failed.
- **State dimensions:** route, viewport, pixel density, color scheme, scroll
  position, interaction state, and preview surface.
- **Evidence:** screenshot path, response status, console/page error, computed
  style, selector, timestamp, and confidence.

The critical distinction is **declared vs requested vs selected vs applied**.
This is what would have exposed the missing navbar `src` even while Chromium
rendered a working `srcset` candidate.

### C. Runtime closure report

Generate `RECON/runtime-closure.json` and a concise Markdown companion. For
each required surface and state, assert:

- entry document loads and required stylesheets are present and applied;
- HTML `src`, `srcset`, `poster`, lazy-load attributes, favicon, SVG fragment,
  module/preload, and relevant CSS `url()`/`@import` references resolve;
- selected images decode with non-zero dimensions;
- required fonts load and the intended computed families are actually used;
- no local-required resource returns 4xx/5xx;
- no page error or unapproved console error occurs;
- page width remains within the viewport unless horizontal scrolling is an
  explicit product behavior;
- external dependencies match the reference contract.

The report should exit non-zero on open P0 findings and name the exact owner,
state, and evidence rather than merely counting local files.

### D. Coverage manifest

Generate an editable `RECON/coverage-manifest.json` containing:

- canonical sentinel widths;
- every load-bearing media-query breakpoint, with tests just below and above;
- routes and representative route templates;
- interaction scenarios with selectors, actions, waits, and assertions;
- scroll/lazy-load checkpoints;
- reduced-motion, color-scheme, and pixel-density variants when relevant;
- deterministic masks or stabilization rules for video, clocks, randomized
  canvases, ads, and live content.

Automatic discovery may propose scenarios, but it must not click destructive,
authenticated, payment, or data-mutating controls. The manifest is the review
boundary between safe automation and product-specific behavior.

### E. Fidelity report

After runtime closure passes, compare original and implementation by region:

- geometry and overflow;
- typography and font loading;
- colors and visual tokens;
- images and focal crops;
- interaction state changes;
- sticky/scroll behavior and motion timing;
- routes and content structure;
- accessibility-critical states.

Report both semantic differences and pixel differences. Keep a summary score
for trend visibility, but gate on severity: any unresolved P0 produces HOLD
regardless of the average.

### F. Provenance, privacy, and safety

- Record source URL and evidence for every extracted pattern or asset.
- Redact cookies, authorization headers, tokens, emails, and personal data
  before persisting network fixtures.
- Default-deny response-body capture for authenticated routes; require an
  explicit allowlist for fixtures.
- Remove tracking and analytics before local execution and delivery.
- Sandbox mirrored scripts from the Open Design application origin; do not let
  untrusted site code inherit host credentials or connector access.
- Deduplicate assets by content hash and enforce configurable size/route/time
  budgets.
- Treat license detection as evidence, not legal advice; unresolved rights
  block public faithful-clone handoff but do not prevent a documented local
  study.

## Durability and Open Design updates

Open Design has three different skill surfaces, and they do not have the same
lifecycle:

| Surface | Purpose | Update behavior | Use as canonical source? |
|---|---|---|---|
| Bundled `skills/` entry | Official resource shipped with Open Design | May change or be replaced by an Open Design update; a source checkout may also produce merge conflicts | **No** for local extensions |
| Project `.od-skills/<id>/` | Per-turn writable staging copy used by the agent | Replaced wholesale from the active source on every turn | **Never** |
| User-managed skill registry | User-imported or installed skills under the resolved daemon data root | Separate from bundled resources and discovered before them | **Runtime copy only** |

The current `reference-harness-roadmap.md` is a project artifact, not part of
the bundled Open Design installation, so an ordinary product update should not
replace it. The same data-root contract protects user-managed projects and
skills from bundled-resource replacement. That separation is a persistence
contract, not a backup strategy.

For durable ownership:

1. Keep the companion skill's canonical source in its own Git repository or a
   clearly owned, source-controlled workspace outside the Open Design bundled
   resource tree.
2. Import or install a released copy into Open Design as a user-managed skill.
3. Use a distinct frontmatter name so it coexists with, rather than shadows,
   `web-clone`.
4. Pin a companion version and record supported Open Design and `web-clone`
   versions in the canonical repository's release metadata or test matrix,
   not as extra documentation clutter inside the installed skill bundle.
5. Back up or export important project evidence separately; do not rely on an
   application data directory as the only copy.
6. After every Open Design update, re-import only if needed and run the small
   compatibility smoke suite before trusting the companion on new work.

If a future bundled skill uses the same name, Open Design's registry gives the
user-managed entry precedence. A distinctive name avoids accidental
shadowing and makes that behavior a safety net rather than the design.

## Decisions locked for the first companion release

### Canonical repository

Create a dedicated Git repository named `verify-reference-runtime` under an
account or organization we control. Do not fork the Open Design repository and
do not place the canonical source inside an Open Design installation.

Use a dedicated repository rather than a monorepo subfolder because Open
Design's GitHub skill installer expects `SKILL.md` at the repository root. The
initial repository should be private while the fixtures and claims are being
scrubbed. Make it public only after it contains synthetic fixtures, a clear
license, no copied Ori assets, and a neutral upstream issue brief.

The first repository layout should stay small:

```text
verify-reference-runtime/
├── SKILL.md
├── agents/
│   └── openai.yaml
├── references/
│   ├── runtime-closure.md
│   └── evidence-schema.md
└── tests/
    └── fixtures/
```

Do not add a runtime script to `v0.1.0`; first prove that the reference-driven
workflow generalizes. Track history through Git commits, tags, and releases
rather than auxiliary changelog files inside the skill bundle.

### Initial compatibility promise

“Supported compatibility range” means the Open Design and `web-clone`
versions for which we promise that:

- the companion can be discovered and staged correctly;
- the upstream artifacts it reads have the expected meanings;
- its verification procedure has passed the regression fixtures; and
- an update has not silently turned a PASS into a misleading result.

For `verify-reference-runtime v0.1.0`, promise only the exact pair actually
tested in this session:

| Dependency | Initially supported baseline |
|---|---|
| Open Design | `0.16.1`, tested at commit `809d45f27c309eadb391f58f344be3bad3c8044c` |
| Bundled `web-clone` | `1.6.0` |
| Runtime | Node `~24`, matching the Open Design workspace contract |

The overall Open Design working tree contained unrelated changes, but the
package version, skill registry/staging/installer files, and `web-clone`
sources used for this decision matched the recorded commit.

This is intentionally a one-point compatibility matrix, not a claim that all
`0.16.x` or all `1.x` releases work. On any other version, report
**UNVERIFIED**, not **INCOMPATIBLE** and never a confident PASS. Expand the
matrix one tested combination at a time. A future broader range such as
`Open Design >=0.16.1 <0.17.0` is allowed only after the smoke suite passes
against the relevant releases.

### Installation inside Open Design

Yes: after the repository exists and `v0.1.0` validates, install it as a
user-managed Open Design skill. Do not install it during planning.

Use two installation modes over its lifecycle:

1. **Development installation — local folder.** Install the absolute path of
   the canonical Git checkout. Open Design creates a managed link in the
   user-skill registry, so edits remain source-controlled in our repository.
   Each agent run still receives a disposable copied version under the
   project's `.od-skills/` staging directory.
2. **Stable installation — GitHub repository.** After the private/public
   release decision, install the repository URL. Open Design shallow-clones
   the repository into the user-managed registry. The current installer reads
   the default branch and does not constitute an automatic update channel, so
   upgrading requires an explicit uninstall/reinstall or a return to the
   linked local checkout.

The supported daemon operation accepts either:

```json
{ "source": "local", "path": "/absolute/path/to/verify-reference-runtime" }
```

or:

```json
{ "source": "github", "url": "https://github.com/OWNER/verify-reference-runtime" }
```

Both install forms populate the user-managed skill registry; neither edits
the bundled `web-clone` skill. The companion then appears in Open Design's
skill catalogue and can be selected for a verification turn after
`web-clone` has produced the project artifacts. Uninstalling it removes only
the registry entry or managed link, leaving the canonical Git repository
untouched.

## Implementation roadmap

### Phase 0 — Document the observation without claiming a universal defect

1. Preserve this project's audit, screenshots, repair history, and exact
   failure classes as the original evidence package.
2. Reduce each failure to a synthetic fixture that contains no Ori branding,
   proprietary media, or unnecessary source code:
   - root-relative stylesheet and CSS-internal URLs;
   - a broken declared `src` masked by a valid `srcset` candidate;
   - viewport-only responsive images;
   - lazy placeholder images that appear only after scroll;
   - external SVG fragments in direct preview;
   - a menu dependent on a missing CDN script;
   - local route links that return 404.
3. Add one framework/module fixture where `file://` is intentionally
   unsupported, preventing the proposal from overfitting static mirrors.
4. Write a neutral issue brief: observed behavior, current version, minimal
   reproduction, expected outcome, and uncertainty about the right ownership.

**Exit gate:** the gap is reproducible without relying on the original site,
and the write-up distinguishes observed facts from proposed fixes.

### Phase 1 — Create the reference-first companion skill

1. Create the dedicated `verify-reference-runtime` Git repository with
   `SKILL.md` at its root; keep the remote private initially.
2. Keep `SKILL.md` concise: trigger after clone/reference work, inspect existing
   evidence, run required preview surfaces, emit findings, and never alter the
   official skill.
3. Put the detailed audit model in `references/runtime-closure.md` and the
   versioned output shape in `references/evidence-schema.md`.
4. Start without a new checker implementation. Use existing Open Design and
   `web-clone` probes plus an explicit manual matrix to test whether the
   workflow itself generalizes.
5. Record the exact `0.16.1` / `web-clone 1.6.0` baseline and tag the companion
   `v0.1.0` only after validation.
6. Install the canonical checkout through Open Design's local-folder skill
   installer and verify that the registry reports it as user-managed.
7. Validate the skill package and forward-test it on raw fixtures without
   leaking the expected diagnoses.

**Exit gate:** the companion catches the synthetic Ori failures while leaving
the bundled skill untouched and producing no new false failure on the valid
framework fixture.

### Phase 2 — Pilot before automating

1. Run the companion against a small, diverse corpus: static HTML, responsive
   SSG, React/Next content site, SPA fixture, and a canvas/WebGL example.
2. Record false positives, false negatives, capture time, storage growth, and
   manual steps that repeat.
3. Ask Open Design maintainers whether the observed gap is already addressed,
   intentional, or better solved elsewhere in the architecture.
4. Revise the companion around maintainer feedback and actual corpus evidence.
5. Set numeric tolerances only after measuring repeat-run variance.

**Open metric:** [TODO: establish fidelity and repeatability thresholds from
the benchmark corpus rather than inventing them in advance.]

### Phase 3 — Automate only the repeated, proven checks

1. Add a deterministic companion script for declared/requested/selected/
   applied resource evidence only if the pilot repeatedly needs it.
2. Preserve raw declared sources separately from browser selections and record
   resource failures, decode state, applied stylesheets, and computed fonts.
3. Accept a declared preview-surface contract and a breakpoint/state coverage
   manifest rather than hard-coding one browser matrix.
4. Emit new companion-owned files such as `RECON/runtime-closure.json`; never
   rewrite official `web-clone` evidence in place.
5. Keep new implementation and tests TypeScript-first unless the staged-skill
   runner requires a documented compatibility exception.
6. Validate and forward-test every release against the synthetic corpus.

**Exit gate:** each seeded defect fails before visual scoring, the valid
fixtures pass, and removing the companion returns Open Design to stock
behavior without migrations or cleanup.

### Phase 4 — Offer the smallest useful upstream contribution

1. Open an issue or discussion with the minimal reproductions and measured
   results before proposing a broad rewrite.
2. Offer the regression fixtures, evidence vocabulary, or one narrowly scoped
   fix—whichever maintainers judge most useful.
3. Do not assume the companion's architecture belongs in `web-clone`; accept
   a maintainer decision to keep it separate, reshape it, or decline it.
4. If upstream adopts equivalent checks, deprecate overlapping companion
   behavior and keep only the additional workflows that remain distinct.

**Exit gate:** there is an explicit maintainer disposition and no permanent
fork of the official skill.

### Phase 5 — Consider productization only if evidence justifies it

If the companion proves broadly valuable and maintainers support a product
surface, then close the capability through shared contracts, daemon endpoint,
web UI, and `od` CLI in one release. Until then, keep it an installable skill
instead of expanding Open Design core.

## Recommended ownership split

| Layer | Owns | Must not own |
|---|---|---|
| Official `web-clone` skill | source-first cloning workflow and its existing evidence contracts | local companion experiments unless maintainers accept them |
| `verify-reference-runtime` companion | runtime closure, state coverage, compatibility evidence, and additive reports | shadowing or modifying the official skill |
| Companion canonical Git source | version history, releases, fixtures, compatibility matrix, and review history | runtime project data |
| User-managed registry copy | installed skill consumed by Open Design | sole source of truth or sole backup |
| Project `.od-skills` copy | disposable per-turn execution resources | any hand-edited durable change |
| `local-app-qa` | fresh-local-surface diagnosis and targeted repair | clone provenance or faithful-copy policy |
| Open Design core | only capabilities accepted through normal upstream review | speculative companion behavior |

## What not to build

- An ever-growing regex-only “strict audit.”
- A single green score that masks critical failures.
- A screenshot gallery without a state/asset proof behind it.
- Universal `file://` support as a proxy for portability.
- Unbounded route/asset capture or authenticated response archiving.
- A “copy this site's style” button that strips provenance and encourages
  accidental brand/media/code reuse.
- Clone-specific rules inside every general design or QA skill.
- A local edit to the bundled or staged `web-clone` directory.
- A permanent fork before the maintainers have seen the reproduction evidence.

## Acceptance checks for the overall program

- [ ] Every declared resource can be traced through declared/requested/
      selected/applied states.
- [ ] Breakpoint coverage comes from the reference plus canonical sentinels.
- [ ] Safe interaction scenarios cover menus, dialogs, sticky states,
      lazy-loaded sections, and representative routes.
- [ ] Required surfaces pass independently; unsupported surfaces are explicit.
- [x] No P0 can be hidden by an aggregate fidelity score.
- [ ] Network evidence is redacted and capture budgets are enforced.
- [ ] Faithful study, pattern extraction, and branded adaptation have distinct
      defaults and handoff rules.
- [x] The synthetic Ori regression fixture catches every failure class from this session.
- [x] The companion has a canonical Git source and a tested user-managed
      installation; `.od-skills` contains no canonical edits.
- [x] `v0.1.0` reports a confident PASS only on the recorded Open Design
      `0.16.1` / `web-clone 1.6.0` compatibility pair.
- [ ] Updating Open Design followed by the compatibility smoke suite does not
      remove or silently change the companion's behavior.
- [ ] Maintainer feedback is recorded before any official-skill proposal.
- [ ] Productization, if approved, ships HTTP endpoint, UI, and CLI together.

## Decisions and deferred measurements

- [DECIDED] `v0.1.0` requires local HTTP plus the actual Open Design preview
  surface. Test `file://` only when the artifact declares it supported;
  packaged preview is deferred.
- [DECIDED] An unlicensed faithful study receives a public-handoff **HOLD**
  until rights are confirmed or protected source content is replaced. The
  companion reports the hold but does not add a new technical export blocker.
- [DECIDED] Any initial browser evidence implementation remains companion-local.
  Move it into Open Design core only through maintainer-approved architecture.
- [DECIDED] The first benchmark corpus contains five synthetic or permissively
  licensed fixtures: static HTML, responsive SSG, React/Next content, SPA, and
  canvas/WebGL, with one privacy-sensitive negative scenario.
- [DEFERRED] Do not invent a storage limit before measurement. `v0.1.0` adds no
  response-body capture; measure the pilot before setting a packaged budget.
- [DECIDED] A dedicated repository we control, named
  `verify-reference-runtime`, owns the canonical source; keep it private for
  `v0.1.0` development.
- [DECIDED] The initial supported compatibility matrix is Open Design `0.16.1`
  at commit `809d45f27c309eadb391f58f344be3bad3c8044c` with `web-clone 1.6.0`.
- [DECIDED] Create the initial private remote under the user's authenticated
  personal GitHub account. Move it to an organization only if collaborators or
  upstream maintainers later need shared ownership.

## Implementation record — `v0.1.0`

The approved reversible slice landed on 2026-08-28:

- Canonical local checkout: `/home/ubuntu/verify-reference-runtime`
- Private canonical remote:
  [sr-sov/verify-reference-runtime](https://github.com/sr-sov/verify-reference-runtime)
- Release: `v0.1.0` at commit
  `fa00c0a69ad9cf27591589f7cb822bc2a03b590d`
- Open Design installation: local-folder user-managed skill; registry identity
  `verify-reference-runtime`, source `user`, mode `prototype`, surface `web`
- Supported baseline: Open Design `0.16.1` at
  `809d45f27c309eadb391f58f344be3bad3c8044c`, bundled `web-clone` `1.6.0`,
  Node `~24`
- Upstream boundary: `/home/ubuntu/open-design/skills/web-clone` has no diff;
  no project `.od-skills` copy is canonical.

The first release contains the concise workflow, an evidence schema, and five
synthetic cases. It intentionally contains no new crawler or checker script.
The installed development form links to the canonical local Git checkout;
Open Design continues to make disposable per-run staging copies.

Validation evidence:

- The generic Agent Skills validator passes, all JSON fixtures parse, and the
  canonical worktree is clean at the tagged commit.
- Browser smoke reproduced the broken fixture's file-preview CSS failure,
  responsive media 404, fallback-masked source, missing CSS background,
  failed external dependency, and inert menu. The HTTP-only module fixture
  loaded without errors and reached its `Ready` state.
- Independent forward-tests returned `HOLD` for the broken static fixture,
  `PASS` for the valid HTTP-only module without imposing `file://`, and
  `HOLD` for persisted sensitive evidence without repeating its values.
- A forward-test refinement now treats an undeclared browser-generated
  favicon probe as non-contractual noise rather than a finding.
- Open Design initially inferred a media surface from top-level terminology.
  The portable skill body now keeps detailed media vocabulary in references,
  allowing both the generic validator and Open Design's catalogue inference
  to classify it correctly. Registry classification remains part of every
  future compatibility smoke test.

Known limits remain explicit: `v0.1.0` has not been tested across an actual
Open Design upgrade, does not automate the evidence schema, has no public
license decision, and has not received maintainer review. The GitHub remote
therefore remains private.

## Next step

Select the installed `verify-reference-runtime` skill for a fresh verification
turn against the current Ori clone and require it to produce
`RECON/runtime-closure.json` plus `RUNTIME_CLOSURE.md`. Then pilot the same
release on a permissively licensed responsive SSG, a React/Next content site,
an SPA, and a canvas/WebGL example. Record false positives and gaps before
opening a neutral upstream issue or proposing any change to `web-clone`.

## Provenance

Formalized by Open Design from candidate 2369aa4d-46fc-48f2-a195-1f2b1ad466ee.

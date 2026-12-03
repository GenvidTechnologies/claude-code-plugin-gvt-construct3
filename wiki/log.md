# Wiki Log

Record of every `ingest` run: what changed, why, and which `raw/` source
drove it, grouped under `## YYYY-MM-DD` date headings (ISO 8601) with the
**newest date group first**. Entries are prose bullets, e.g. `* **Update**:
…`, `* **Creation**: …`, `* **Deprecation**: …` — the leading bold word is a
convention, not a requirement.

**Add newest first, never edit or remove a prior entry.** "Newest first"
means a new entry (and, if today isn't already the top group, a new
`## YYYY-MM-DD` heading) is *prepended* above everything else — the
insertion point moves from the bottom to the top, but prepending never
touches a prior entry's text, so the append-only guarantee holds exactly as
before. If a past entry itself needs correcting, add a new entry that says
so; never edit or remove the old one in place. See `wiki/wiki-schema.md` for
the full maintenance schema.

## 2026-12-03

* **Update**: `pin-bump-verification.md` § *Running it after the bump has merged*
  names the two kept scripts, `scripts/mcp-surface.mjs` and
  `scripts/pin-bump-check.mjs`, as the pre-tag run, in place of a hand search for
  the registration idioms. It records the run before the v3.6.0 tag (chef `3.0.0` →
  `3.1.0`, nothing to change) beside the 2026-10-20 one. From the retro on the
  v3.6.0 release. Session observation, not a `raw/` capture.

## 2026-11-29

* **Update**: `process/issue-triage.md` § Project says a change to the pin-bump
  tooling (`scripts/pin-bump-check.mjs`, `scripts/mcp-surface.mjs`) takes the
  G12 road block, also when the refactoring audit of 2026-11-25 filed it (#209),
  and that G22 takes the audit issues that change the scripts as a group (#200).
  From the triage of #218. Session observation, not a `raw/` capture.

* **Update**: `pin-bump-verification.md` § *Behaviour changes can falsify the
  `c3-implementer` cheat-sheet* gains two rules. Grep `plugin/` and `README.md`
  for each upstream issue that the release's CHANGELOG entries name, and correct
  any "not yet" text the release makes false. When a release adds a check, read
  the checker and name the inputs it cannot classify. From the retro on #214.
  Session observation, not a `raw/` capture.

* **Update**: `pin-bump-verification.md` gains the `resources/list` row for
  construct3-chef `3.1.0` (91 → 9, the first bump that removes chef
  resources with no new name for them) and names `3.1.0` in the chef count anchors (`regP` 37, `reg` 1).
  The `reg` row now says its one call starts a line. From the chef 3.1.0 pin
  bump (#214). Session observation, not a `raw/` capture.

* **Update**: `pin-bump-verification.md` § *What the issue bodies have actually
  got wrong* gains two rows for the chef 3.1.0 request (#214): it named only
  `plugin.json` as the pin site, and it named the retired
  `docs/tool-surface-reconciliation.md`, a name copied from the upstream release
  instructions. The `c3-implementer.md` count is now seven data points across
  five bumps. § *Mechanics* replaces the present-tense tarball sentence with
  chef's `files` list at `v1.1.0`, `v3.0.0` and `v3.1.0`.
  `process/issue-triage.md` § Project says a pin-bump issue takes the G12 road
  block. From the retro on the triage of #214. Session observation, not a
  `raw/` capture.

## 2026-11-25

* **Update**: `process/issue-triage.md`. Three Mutation recipes are re-synced
  with the gvt-dev 6.3.0 flat template: Comment and Create split issue take
  `--body-file {tmpfile}`, and a "Close as completed or not planned" recipe is
  added. § Types says a defect in the unshipped `scripts/` is `enhancement`. A
  new § Project says each triaged issue gets a `Road block` value in the
  project `GenvidTechnologies/1`. From the retro on the triage of #193–#207.
  Session observation, not a `raw/` capture.

## 2026-11-06

* **Update**: `verifying-against-construct3-sample.md` § *Citing provenance*
  gains ADR 0008's per-place citation table, including the squash-body row (tag
  and path, no line), and a three-item check for a docs/c3 marker change.
  `wiki-schema.md` says a hand edit outside an ingest also gets a `log.md` entry.
  From the retro on #185. Session observation, not a `raw/` capture.

## 2026-11-05

* **Creation**: `tracing-c3-editor-facts.md`, from the retro on #181–#184. It
  covers reading the C3 editor's published JavaScript at a named release to settle
  an editor-behaviour claim: the files, hash matching, read-only handling, the
  r495-2 landmarks that worked, and five ways a trace draft over-claimed and was
  corrected in review. Sources are the construct3-chef#371 trace comments and
  c3source#123. Session observation, not a `raw/` capture.
* **Update**: `verifying-against-construct3-sample.md` trap 6 gains the #181 and
  #182 placements and a rule that a row quoting C3 syntax is a claim (`!=` vs
  `<>`). `pin-bump-verification.md` § *The count anchors* names the
  `resources/list` rows as part of the refresh, which #170/#171 skipped.
  `process/issue-triage.md` gains the marker-scope rule for acceptance rows that
  triage drafts on docs/c3 facts. Session observations, not `raw/` captures.
* **Update**: `verifying-against-construct3-sample.md` § *Getting the ground
  truth* no longer lists the sample's tags as stopping at `v0.4.0`. It names
  `v1.3.0` as of 2026-11-05 and gives the command that lists the current tags.
  The stale list is how a "no example at any tag" marker went unchecked (#185).
  Session observation, not a `raw/` capture.

## 2026-11-02

* **Update**: `agent-capability-envelopes.md` gains § *Live-probing an agent body
  before release*, from the #173 retro: an in-session dispatch runs the installed
  release, so #173's R6 was graded with a headless `claude -p --plugin-dir plugin`
  run with the installed copy disabled, proven by the stream's `init` record.
  Session observation, not a `raw/` capture.
* **Update**: `doc-inventories.md` gains § *An agent-body change is an instruction,
  not a guarantee*, from the same retro: #173's first CHANGELOG draft overclaimed
  a prompt rule as a guard, and an unverified consequence reached an agent body.
  Both were caught by code review. Session observation, not a `raw/` capture.

## 2026-09-23

* **Update**: `skill-authoring-conventions.md` gains § *A test imports what it tests —
  never an inline copy*, from the #124/#126 retro: `audit.test.mjs` had been testing a
  pasted copy of `semverGte` rather than the function the audit ran. Session
  observation, not a `raw/` capture.

* **Update**: `the-audit-contract.md` § *MCP probing* rewritten for #124/#126, and
  **ADR 0021** records the decision. The section previously said both MCP CLIs report
  their version as "unknown" and that the authoritative version comes from the
  consuming repo's `node_modules`; both halves were wrong (both CLIs print a real
  version, and a local devDependency produced false `needs >=` errors). The version is
  now the plugin's own `plugin.json` pin, and reachability is probed with the exact
  pinned spec from a sealed temp directory. Driven by measurement this session, not by
  a `raw/` capture.

* **Update**: `the-npm-surface-and-ci-gate.md` gains a new § *When a test-count floor
  moves*, and **ADR 0020** records the policy it states — from the #128 work that
  conforms this repo's workspace floors to actual. The file-count floor is retired as a
  hand-written literal and derived from a declared per-suite `expect` inventory (the
  glob is the query; the declared list is the expected answer); the pass-count floor
  stays an explicit number, conformed exact-current rather than padded with slack. A
  present-but-undeclared test file, or a pass count that has climbed above its floor, is
  reported as a non-fatal advisory — never turns the gate red — so `>=` keeps meaning
  `>=` and adding a test can never break the gate.

  ADR 0020 also records that the plugin suite's floors were reviewed against this same
  policy and already complied (`10` files / `197` passing, zero slack, nothing to
  change) — measured 2026-09-23 with `node scripts/ci/gate.mjs`. The workspace suite's
  floors are conformed separately, as part of the same issue's wiring task.

## 2026-09-19

* **Creation**: `the-npm-surface-and-ci-gate.md`, and **ADR 0019**, from the #119 work
  that gave this repo an npm surface and its first CI. The page records four fail-open
  shapes that were *measured* rather than reasoned about, because reasoning got three of
  them wrong: `npm ci` from a manifest-less directory walks **up** and exits **0** against
  an ancestor manifest; `npm ci --prefix ./does-not-exist` exits 1 but with the
  *deletion-arm* message, so a wrong path and a missing lockfile are indistinguishable in
  a log; a test glob matched from the wrong directory prints `# pass 0` and exits **0**;
  and the default test reporter's counters are non-ASCII and cannot be grepped.

  The decision worth finding later is that **an empty dependency set still makes a real
  gate**. `npm ci` was measured firing on *both* failure modes against
  `dependencies: {}` — so the CI half is live now, while the host-install half is armed
  and unfired until #95 names a real dependency. The landing is a *surface*, not a
  dependency, and saying which is what keeps it honest.

  ADR 0019 also records the answer to the question #119 required be recorded either way —
  `audit-c3-conventions` is **not** wired into `commands.validate`, because the audit's
  target is `process.cwd()` and this repo can never be a valid one. The "no" is paired
  with a strict coverage *increase*: the previously-ungated 33 workspace tests join the
  gated 197.

* **Update**: `artifact-workspace-split.md`'s catalog blockquote is resolved rather than
  re-issued. The catalog is `GenvidTechnologies/claude-code-gvt-marketplace`, marketplace
  name `gvt-plugins`.

  **The resolution is that there was only ever one catalog.**
  `genvid-holdings/claude-code-marketplace` and
  `GenvidTechnologies/claude-code-gvt-marketplace` are the **same repository**, renamed —
  identical repo `id` `1255536717`, identical `created_at`. The living docs were pointing
  at a pre-rename name, not at a rival catalog, and `genvid-plugins` was never any
  catalog's name at all.

  **Worth carrying forward as a verification trap:** GitHub redirects a renamed repo, so
  fetching *either* name succeeds and returns plausible content. A check that confirms
  "both exist" has confirmed nothing — it followed a redirect. Only the repo `id`
  discriminates. This session recorded the two-catalog reading as fact and carried it
  through analysis, design, and into shipped prose before an `id` comparison caught it.

  ADR 0004 keeps the name it recorded; only an incidental fact decayed, and its decision
  is untouched.

* **Update**: `the-audit-contract.md` § *Expected audit residue* is re-measured against
  **gvt-dev 4.26.0** (was 4.24.0), at `0a6bacc` / v3.0.0. Three of five signals moved and
  two rows are new. The consequential one: **gvt-dev #421 closed by *declining* to
  link-check OKF bundle content** rather than by fixing the resolution, deferring dead
  links to `/gvt-dev:maintain-wiki lint` (gvt-dev ADR-0053). That takes broken-link
  warnings to **0** — and retires the section's central **invariant**, the one-to-one
  correspondence between warnings and intra-wiki `](/…)` links.

  **The invariant is deleted, not adjusted, and that is the point of the entry.** Its two
  commands now return `0` and `87`, so a contributor following the page's own prescribed
  pre-PR check would read an 87-link catastrophe against a byte-correct `wiki/` and go
  editing documents that are already right — the false-red direction this repo has been
  bitten by before. A comparison whose left side is structurally pinned to zero is not a
  weaker verifier, it is a broken one. The page now states the resulting **coverage gap**
  plainly: `wiki/` has no dead-link coverage from the audit at all; the links were not
  verified, the check was handed to a tool nothing obliges anyone to run.

  Other rows: retired-token holds at **8** and now cites gvt-dev **#453** (the page said
  "No upstream issue filed"); orphaned-doc holds at **0** but the mechanism changed from
  silently inert to explicitly announced; `scanned` moves **19 → 20**; two new `info`
  skip-notes are modelled; and a new row records `Practice Coverage → Environment =
  partial adoption` as **false**, caused by `practice-detect.mjs` hard-coding
  `docs/wiki-schema.md` past this repo's `paths` override.

  **Two forecasts in the prior revision were graded, and the split is the reusable part.**
  The #421 prediction came true exactly. The companion prediction — that #390 landing
  would return Practice Coverage to `adopted` — was **wrong**, because #390 is
  `maintain-wiki`'s copy of the hard-coding while the audit's own copy is tracked
  separately as **#467**; fixing #390 alone would not have moved the row. Recorded as a
  rule: *a residue row should cite the issue that gates it, not the nearest issue about
  the same bug* — the two can be fixed on different schedules.

  The `scanned` move was diagnosed by the page's own standing guidance rather than
  attributed to the bump: counting the corpus at `bde2027` (18 pages) and at HEAD (19)
  identified `wiki/dispatching-doc-work.md` (#115) as the cause. That is the **second**
  time the rule "a version bump is the wrong first suspect for this row; the corpus is"
  has held while a bump happened concurrently, so the page now records both instances.

  Not driven by a `raw/` capture: the facts come from a 4.26.0 audit run in this
  workspace and from reading 4.26.0's `practice-detect.mjs`, `summary.mjs` and
  `audit.mjs` in the installed plugin cache. The 4.24.0 worked example is kept but
  stamped **point-in-time**, since its first two figures can no longer recur. Filed
  upstream during the same run: gvt-dev **#540** (the Summary's unmet lines count
  severity buckets rather than expectations, so `optional: 73 of 85` and `22 optional
  expectations unmet` contradict each other — and the same defect is already live on the
  `required` line wherever the error-severity `pointer-anchor` scan runs).

## 2026-09-01

* **Update**: `pin-bump-verification.md` gains *"A resource repath reaches past the tool
  lists too"*. Every check the page carried verified **tools**; the chef `1.1.0` → `1.2.0`
  bump changed **no tool at all** — `reg()` 36 at both versions with byte-identical name
  sets, `READ_ONLY`/`MUTATE` 25/11 at both — while repathing every `docs:///` **resource**
  name. So the whole page passed and saw nothing. The new section names the tell (a bump
  issue's "no tool was added, removed, or renamed" reads as *nothing to reconcile*, and is
  the wrong question) and prescribes verifying resource names against a **live
  `resources/list`** rather than the issue's rename table or a tarball derivation, since
  the derivation requires reproducing `exposeDocs`'s name computation by hand. Records the
  measured figures (chef `1.2.0` → 51 entries, c3-domain-manager `0.9.0` → 37), the empty
  `resourceTemplates` rider, and that both bundled servers register the `docs` scheme —
  which is why a resource is only addressable as the server-plus-URI pair.

  Not driven by a `raw/` capture: the facts come from the #86/#88/#89/#91 branch, where
  the probe ran as a gate before 26 citations were rewritten against those names. The
  probe confirmed issue claims that turned out **correct**, which is the point worth
  keeping — it is cheap enough that confirming a right issue costs almost nothing, and it
  is the only thing that would have caught a wrong one in time. `sources` gains ADR 0013,
  and the frontmatter `description` and `tags` follow the topic's widened shape.

* **Correction recorded, not edited**: the same page's part-2 expiry prediction — "until
  `mcp-utils 0.8.0` publishes. **A dm bump is not the only trigger.**" — **fired**, and by
  the trigger it flagged rather than the expected one. `mcp-utils 0.8.0` published *and*
  **chef** moved `^0.7.0` → `^0.8.0` alongside dm, making this the first **chef-side**
  trigger of an obligation written for dm bumps. The prediction is replaced by the
  discharge record (verdict PASS, every `diff` exit status observed) and the reviewed
  baseline widens to `{0.5.1, 0.7.0, 0.8.0}` in both homes — this page and `audit.mjs`'s
  provenance comment.

## 2026-08-27

* **Migration**: `docs/` **retired entirely** into this bundle (#90), reaching the
  zero-`docs/` end state `construct3-chef` already occupies. 11 ADRs plus a new
  ADR 0012 moved to `wiki/decisions/`; `wiki-schema.md` to `wiki/wiki-schema.md`;
  `issue-triage.md` to `wiki/process/issue-triage.md`. `docs/TOC.md` was folded into
  `index.md` and deleted, along with `tool-surface-reconciliation.md` and
  `grounding-in-chef-behavior.md` whose content already lived here. Four
  `.gvt-agent.json` `paths` overrides plus `wiki/decisions/` in `hygiene.excludePaths`
  carry the contract; the audit holds at **exit 0, `required: 35 of 35`**.

* **Correction to the plan, caught by its own gate**: `tool-surface-reconciliation.md`
  was scheduled for a bare delete on the grounds that `pin-bump-verification.md` had
  absorbed it. The pre-delete gate found only 2 of its 9 count anchors had survived —
  the *historical series* (chef 36/34/30, `+list-ops` 37/35/31, dm 14/13) was absent,
  as were the pinned package names, the silent-zero warning and the burbank
  ground-truth cross-check. Worse, `pin-bump-verification.md` **pointed at the doomed
  file by path** as the place to refresh those totals. Deleting it would have destroyed
  the anchors and left a dangling instruction — the precise "breaks the one after"
  failure that passage exists to warn about. Migrated first, then deleted.

* **Correction, self-inflicted**: the `Expected audit residue` section added to
  `the-audit-contract.md` named the retired token literally while stating how many such
  citations exist — making itself the fifth and taking the audit from 4 to 5. It now
  describes them without naming the token. Caught within minutes by
  `scripts/audit-snapshot.mjs`, on that script's first real run.

* **Prose was swept by hand, not by regex.** A dry run of the mechanical sweep wanted to
  rewrite three statements that are *true about the past*: a note that an earlier sweep
  "skipped `docs/decisions/`" (it did — they were there then), a log entry recording
  which file a capture was taken from, and a rule naming a `docs/TOC.md` inventory list
  this migration deliberately dropped. Only dead links and `sources[].resource` URLs
  were automated.

* **Provenance for the three deleted sources is pinned, not dropped.** Their
  `sources[].resource` URLs now point at commit `9d77f5b` — the last commit where those
  files existed — rather than at `blob/main` (which would 404) or nowhere (which would
  erase provenance the content genuinely has).

* **Two predicted numbers were wrong and are recorded as findings rather than edited
  away**: broken-link came in at **75** against a predicted 57, and the scanned count at
  **18** against 17. Both grew from bundle-absolute links and an index this migration
  itself added; the residue table now carries the measured values. Acceptance criterion
  T13 was separately found **defective** — its `sed` frontmatter-stripper never worked —
  and was amended in the open on #90 after the underlying requirement was re-verified by
  other means and shown to hold.

## 2026-08-26

Bulk `ingest` of the whole dev-workspace `docs/` tree, **capture-first**: all 16
files under `docs/` (11 ADRs + 5 living docs) were first snapshotted byte-exact into
`raw/` as `*-2026-08-26.md`, then ingested from those immutable captures. Verified
byte-equal against their sources at capture time. `plugin/docs/c3/` was **excluded** —
it is a separate OKF bundle, hand-maintained against `construct3-sample`, and the
schema's two-bundles note forbids folding it in here.

* **Correction** (supersedes the capture-first framing in the entries below, which
  are left intact per this log's append-only rule): **the 16 `*-2026-08-26.md` captures
  were removed, and each page's `(id, id-upstream)` source pair collapsed to a single
  entry** keyed by the bare `id` — footnotes resolve against `sources[].id`, so the id
  had to survive — carrying the stable upstream URL as its `resource`. The captures
  were **unnecessary**: every one snapshotted a file already git-tracked in this repo,
  so git history already preserved what it said, and re-verification never needed a
  second on-disk copy. The justification given below ("the schema requires it")
  **overstated the contract**. `maintain-wiki`'s `SKILL.md` never mandates a `raw/`
  capture — its ingest step accepts a source named directly by the caller — and the
  two-entry rule it was read from (`wiki-schema.template.md`, copied into
  `docs/wiki-schema.md`) is worded *"write two entries **per capture**"*: it governs how
  a capture is cited, not whether a source must become one. Neither the skill, the
  template, nor OKF distinguishes an in-repo git-tracked source from an external one,
  so **no rule was violated in either direction** — the capture step was simply
  redundant work. `raw/claude-md-2026-08-18.md` was **kept**: it preserves CLAUDE.md's
  pre-migration text from before the 40 KB slim, which no longer exists in the working
  tree, so it is a genuine capture rather than a duplicate. No page content changed;
  the wiki pages authored below stand as written.

* **Creation**: `artifact-workspace-split.md` — from the ADR 0004 capture. The
  `plugin/` shipped-artifact vs. repo-root dev-workspace split, what each side owns,
  and why the subfolder layout *forced* the marketplace entry onto a `git-subdir`
  source with `path: "plugin"` (the two are one decision, not two). Carries **no
  `stale_after`**, per the schema's rule that a page restating a settled split changes
  only by a superseding ADR — the schema's decay policy names this page's topic
  explicitly. Records one **unresolved discrepancy** rather than papering over it: ADR
  0004 and this repo's `CLAUDE.md` both name the catalog
  `genvid-holdings/claude-code-marketplace`, while the installed `gvt-dev`
  `release-plugin` skill describes it as
  `GenvidTechnologies/claude-code-gvt-marketplace`. The page asserts the stable
  *mechanism* and tells the reader to resolve the repo name against the catalog before
  a `source.ref` bump.

* **Creation**: `grounding-in-chef-source.md` — from the
  `docs/grounding-in-chef-behavior.md` capture. The design-time motion (`npm pack` the
  pinned package, read `dist/`) as distinct from the maintenance motion in
  `pin-bump-verification.md`. Keeps the captured doc's three lessons — read the source
  not the README, ground the *ingestion path* not just the schema (chef's `aceLookup`
  concatenating live `aces.json` with the cache, no dedup), and "CLI-only" findings
  having a shelf life (`navigation-graph`, CLI-only through 0.7.0, promoted at 0.8.0).
  Two caveats are marked in-page as **workspace practice rather than claims from the
  capture**: pack into a fixed scratchpad instead of `mktemp -d`, and treat a silent
  zero as "the layout moved" rather than "the feature is absent".

* **Creation**: `issue-triage-conventions.md` — from the `docs/issue-triage.md`
  capture. The flat-label model, the deliberate absence of priority labels, `question`
  doubling as the needs-info signal, and the `blocked-upstream` lifecycle. It
  **deliberately does not restate the `gh` mutation recipes**: `/gvt-dev:triage-issues`
  executes those from the living doc, so a second copy would drift while looking
  authoritative. Closes with a workspace-practice note that a small, duplicate-free
  backlog is still worth triaging, since enrichment and staleness-detection are
  per-issue and do not shrink with backlog size.

* **Update**: `pin-bump-verification.md` — from the ADR 0007, ADR 0009 and
  `docs/tool-surface-reconciliation.md` captures. This closed the **sharpest gap found
  in the corpus**: the page cited ADR 0007 and told the reader to discharge the
  `resolveRootFolder` mirror obligation, but never stated what the two parts *were*,
  and said nothing about what to do when part 2 **fails** — which is ADR 0009's entire
  subject. Added: the two-part check (diff `dist/adapters/locations.js`; prove the
  `@genvidtech/mcp-utils` range cannot reach an unreviewed version), the ADR 0009
  escalation to a diff of `resolveRootFolder.js` **and its import closure**, the #74
  results table, and the **reviewed baseline `{0.5.1, 0.7.0}`** — state the check
  depends on, which "silently resets the check to its most expensive form" if it goes
  unwritten. Also added the rule that `c3-explorer`'s allow-list is **not** chef's
  `READ_ONLY` set (allow-list = annotated `READ_ONLY` − `validate-recipe` + `list-ops`
  + `generate-sids`, measured at chef 1.1.0), since reconciling them by set-equality
  silently widens a **haiku** agent's envelope; and the scope-rename split into
  functional / live-prose / historical-record categories. `stale_after` moved to
  **2027-02-26** (6 months) per the schema's rule for version-pinned content, and the
  index entry was refreshed because the `description` changed.

* **Provenance**: `knowledge-boundaries.md` — the ADR 0001 capture added as a source,
  and the existing ADR 0010 entry **repointed** from the living
  `../docs/decisions/0010-*.md` path to its immutable `../raw/` capture. Body
  unchanged: ADR 0001's operational test (a platform gotcha invisible to
  lint/typecheck belongs here; a recipe/tooling gotcha belongs to chef) was already
  present.

* **Provenance**: `the-audit-contract.md` — ADR 0002, 0005 and 0006 captures added as
  sources. Body unchanged; all three decisions were already reflected.

* **Provenance**: `agent-capability-envelopes.md` — ADR 0003 capture added as a source.

* **Provenance**: `verifying-against-construct3-sample.md` — ADR 0008 and 0011
  captures added as sources.

* **Provenance**: `doc-inventories.md` — the `docs/TOC.md` capture added as a source.
  `TOC.md` got **no page of its own**: it is an index, not durable insight, and a wiki
  page restating an index drifts on the next doc added. It lands here instead, as
  provenance for the page that already governs inventory drift.

* **Provenance**: `deferring-issues-upstream.md` — the `docs/issue-triage.md` capture
  added as a source, alongside a cross-link to the new triage page that owns the
  `blocked-upstream` label lifecycle.

* **Captured, no page**: `docs/wiki-schema.md` — snapshotted to
  `raw/docs-wiki-schema-2026-08-26.md` for provenance, but deliberately **not**
  authored into a `wiki/` page. It is the *normative schema governing this wiki*; a
  wiki page restating it would create a second, competing source of truth for the rules
  the wiki itself is maintained under, and the two could contradict with no tiebreak.
  It is already reachable from `wiki/index.md`. This is the one capture from this run
  that no page cites.

## 2026-08-21

* **Correction + Update**: `doc-inventories.md` — three facts from #70's
  session. **(1)** The "touches two *exhaustive* inventories" section
  undercounted: since #79 made `plugin/docs/c3/` an OKF bundle, each doc's own
  frontmatter `description:` is a *third* surface that drifts the same way as
  `plugin/docs/c3/index.md` and `docs/TOC.md` — #70 found and fixed all three
  gaps in `construct3-guide.md`, `typescript-integration.md`, and
  `layout-reference.md`. Heading and body renamed two → three; the adjacent
  "stales those descriptions" section updated to match the count. **(2)** New
  rule: the surfaces can contradict each other, not just individually go
  stale — #70 found `docs/TOC.md` naming `layout-reference.md`'s navigation
  content while `plugin/docs/c3/index.md` did not, with neither flagged.
  Reconcile each surface against the doc's own `##` headings, not against a
  sibling surface. **(3)** The retired-token callout's claim that `wiki/` "is
  not scanned at all" is now false: as of gvt-dev 4.19.0, `scanRetiredTokens`
  (only that scanner) unions in `wikiCandidateFiles(...)` and reaches
  `<wikiDir>/`, confirmed both by the installed `hygiene.mjs` and by a live
  `/gvt-dev:audit-conventions` run flagging this page's three deliberate
  `genvid-c3` citations at `info` severity — the fix for gvt-dev#366, which
  this page itself had filed. The citations themselves are untouched; only the
  claim about tooling behaviour was corrected.

## 2026-08-20

* **Update**: `verifying-against-construct3-sample.md` — two new traps, six and
  seven, from #76's retro. **Trap 6**: a destination doc's provenance note is part
  of the cost of moving a fact into it. The docs in this bundle do not all carry
  the same contract — `construct3-guide.md` carves out its runtime sections,
  `layout-reference.md` does not — so a fact correctly stated in one can become a
  false claim purely by relocation. #76's obvious fix (author the missing section
  in `layout-reference.md` and repoint the dead link at it) would have asserted
  sample verification of runtime input routing, which no on-disk project can
  observe. Recorded as [ADR 0011](/decisions/0011-a-docs-provenance-note-is-part-of-the-move-cost.md).
  **Trap 7**: the sweep cannot see broken navigation — trap 5's shape a second
  time. The dead anchor `layout-reference.md#modal-layer-management-toggleinteractivelayers`
  shipped in `41c1816` and, per git history, its target heading has never existed
  in any revision; it was broken on arrival, not rotted. It survived #59, #63,
  #71, #72, #79 and #80, and — exactly as with the `generateUniqueSid` passage —
  both verification sweeps were **right** to pass it, because they check JSON
  shapes. Heading renamed five → seven traps, with its three referrers repointed
  in the same commit (`CLAUDE.md`, `wiki/index.md`, the page's own `description`).
  The description's claim that the traps "each shipped a wrong doc" was also
  corrected: trap 6 was caught one decision before shipping.

* **Update**: `doc-inventories.md` — two additions, both from #76. A subsection
  under the absence-criterion rule recording that **fixing one absence row
  manufactures confidence in the rest**: #76's criteria table scoped its
  `toggleInteractiveLayers` row correctly *and* gave it a positive control, then
  four rows later wrote the retired-anchor row tree-wide — the same defect the row
  above existed to prevent, in the same table, past planning review. Also notes
  that this variant surfaces late: that row's baseline was accurate when written,
  and only the plan's *own* CHANGELOG task falsified it, so no pre-execution gate
  can catch it. And a new section documenting `scripts/check-doc-anchors.mjs` —
  what it covers that the three referrer greps do not, and that it is deliberately
  not wired into `commands.validate`. Both stale the page's inventory description,
  which was updated in the same commit per the page's own rule.

## 2026-08-19

* **Update**: `knowledge-boundaries.md` — new section "Name chef's *capability*,
  never chef's *symbol*", recording [ADR 0010](/decisions/0010-linking-out-generically-instead-of-naming-chef-symbols.md).
  The table said which repo owns a fact but never how a `docs/c3` doc should
  *refer* to the toolchain, and the founding import answered that by naming chef's
  internals. Driven by #69, which found `construct3-guide.md` instructing agents to
  call `generateUniqueSid()` and `initSidContext(path)` — both removed from chef
  when the SID singleton was retired. Records that naming the *correct* current
  symbol was considered and rejected, since the property that matters is whether a
  name can go wrong undetected, not whether it is right today.

* **Update**: `deferring-issues-upstream.md` — new opening section "First, check
  whether chef's docs already cover it". The page was written entirely around the
  under-filing failure (#32); #69 hit the opposite one, reasoning from "no chef
  *issue* covers this" to "chef's *docs* don't" — two different questions, and
  triage answers only the first. Eight of nine sites turned out to be already
  documented by chef; one needed filing (chef#196). Default is delete-and-link;
  filing is the exception.

* **Update**: `verifying-against-construct3-sample.md` — a **fifth trap**: a
  *toolchain* claim has no ground truth in this repo at all, and ADR 0008's
  marker-absence convention will imply it was checked anyway. The
  `generateUniqueSid` passage survived both #63's sweep and #71's follow-up, and
  both were right to pass it — they check C3 JSON shapes, and a chef symbol is not
  one. Heading renamed four → five traps, with its three referrers repointed in the
  same commit (`CLAUDE.md`, `wiki/index.md`, the page's own `description`).

* **Correction**: `doc-inventories.md` — the retired-token callout claimed the
  hygiene scan flags this page on every run. It does not: the scanners enumerate
  `docs/**.md` + repo-root `CLAUDE.md` only, so moving the rule into `wiki/`
  silenced the very finding it was engineered to keep alive. Text corrected to
  describe reality, and the general lesson (ask what tooling stops seeing a doc
  when it moves) recorded beside the deep-link rule. Filed upstream as
  gvt-dev#366.

## 2026-08-18

* **Update**: `doc-inventories.md` — the deep-link rule now requires three
  greps (anchor, bare-file, prose), not just the anchor grep. Driven by a defect
  in this session's own migration: the anchor grep returned clean while two
  bare-file/prose referrers went stale. A bare-file link still *resolves*, so no
  link checker flags it.

* **Creation**: `knowledge-boundaries.md`, `the-audit-contract.md`,
  `agent-capability-envelopes.md`, `verifying-against-construct3-sample.md`,
  `pin-bump-verification.md`, `doc-inventories.md`,
  `skill-authoring-conventions.md`, `working-with-code-review.md` — the initial
  migration of `CLAUDE.md`'s accumulated rule-bullets into the wiki tier, driven
  by `raw/claude-md-2026-08-18.md`. `CLAUDE.md` was slimmed to repo facts,
  commands, and a pointer index in the same pass; no rule was dropped, and the
  pre-migration text is preserved verbatim in the capture.

* **Creation**: `verifying-a-pledged-criterion.md` — from the #96 retro. Three
  ways a criterion's *check* went wrong in one session, each a cheap proxy
  standing in for the measurement the row asserts: a grep for an import name
  standing in for coverage (the `parseYaml` premise, false when written and the
  basis of a would-be-vacuous probe); a recount standing in for a diff (a floor
  count that swept prose and reported 5 where the row asserts 4); and a
  hand-guessed mutation standing in for a discriminating one (two guesses failed;
  coverage named the surface immediately). Also records the counterpart limits —
  coverage is not the criterion, and an uncovered line may be unreachable rather
  than a gap. `CLAUDE.md` gained the inverse form of its `cd plugin` trap in the
  same pass: a repo-root-relative pathspec run from inside `plugin/` makes a
  filtered `git diff` return empty and exit 0, which reads as a passing scope
  check.

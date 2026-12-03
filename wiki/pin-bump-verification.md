---
type: practice-note
title: Verifying an MCP pin bump
description: Why a pin-bump issue's tool/surface table is an assertion to test rather than ground truth; the mechanical checks that catch what the issue body gets wrong; why a resource repath needs a live resources/list probe even when the tool surface is byte-identical; how the resolveRootFolder mirror obligation is discharged and escalated once its dependency range moves; and why the explorer allow-list is not chef's READ_ONLY set.
tags: [mcp, pin-bump, construct3-chef, c3-domain-manager, verification, reconcile-mcp-pin, resolve-root-folder, allow-list, resource-surface, resources-list, adr-0007, adr-0009, adr-0013, adr-0015]
status: stable
stale_after: 2027-03-15
generated: { by: process:plan-task, at: 2026-09-15T00:00:00Z }
sources:
  - id: claude-md
    resource: ../raw/claude-md-2026-08-18.md
    title: CLAUDE.md as captured before the wiki migration
    last_modified: 2026-08-18
  - id: claude-md-upstream
    resource: https://github.com/GenvidTechnologies/claude-code-plugin-gvt-construct3/blob/main/CLAUDE.md
    title: CLAUDE.md in the repo (living version)
  - id: adr-0007
    resource: https://github.com/GenvidTechnologies/claude-code-plugin-gvt-construct3/blob/main/wiki/decisions/0007-verifying-the-resolverootfolder-mirror.md
    title: ADR 0007 in the repo (living version)
  - id: adr-0009
    resource: https://github.com/GenvidTechnologies/claude-code-plugin-gvt-construct3/blob/main/wiki/decisions/0009-discharging-the-mirror-check-when-the-range-moves.md
    title: ADR 0009 in the repo (living version)
  - id: reconciliation
    resource: https://github.com/GenvidTechnologies/claude-code-plugin-gvt-construct3/blob/9d77f5b/docs/tool-surface-reconciliation.md
    title: docs/tool-surface-reconciliation.md as of 9d77f5b, the last commit before it was retired into this page
  - id: adr-0013
    resource: https://github.com/GenvidTechnologies/claude-code-plugin-gvt-construct3/blob/main/wiki/decisions/0013-addressing-the-chef-docs-resource-by-server-and-uri.md
    title: ADR 0013 in the repo (living version)
  - id: adr-0015
    resource: https://github.com/GenvidTechnologies/claude-code-plugin-gvt-construct3/blob/main/wiki/decisions/0015-discharging-the-mirror-when-the-closure-diff-is-not-identical.md
    title: ADR 0015 in the repo (living version)
---

# Verifying an MCP pin bump

When a release bumps the pinned `construct3-chef` / `c3-domain-manager` versions
in `mcpServers`, run `/gvt-dev:reconcile-mcp-pin` **before tagging** — a server
bump can add, rename, or remove MCP tools, and the agents enumerate those by
hand. `c3-explorer`'s `tools:` is a hard allow-list, so a missed read tool
becomes **uncallable**: a functional regression, not a doc gap.[^claude-md]

**Running it after the bump has merged.** This is the usual case, because the bump
lands through `plan-task` first. By then `plugin.json` already carries the new pins,
so the skill's Phase 1 sees old equal to new and stops with nothing to reconcile.
Instead, take the old pins from the newest release tag:

```bash
git show "$(git tag -l 'v*' | sort -V | tail -1)":plugin/.claude-plugin/plugin.json | grep genvidtech/
```

Pass both versions of each server explicitly. Phase 2's tool-name search,
`(registerTool|reg)\(`, misses both current idioms and finds about one tool per server
(gvt-dev#725). Run the two kept scripts instead, for each bumped server, with the
old pin from the tag and the new pin from `plugin.json`:

```bash
node scripts/mcp-surface.mjs @genvidtech/<server>@<old> @genvidtech/<server>@<new>
node scripts/pin-bump-check.mjs @genvidtech/<server>@<old> @genvidtech/<server>@<new>
```

`mcp-surface.mjs` lists the tool names and resources that the running server
registers, so it does not depend on a registration idiom. `pin-bump-check.mjs` checks
ADR 0007 part 2 and lists every line under `plugin/` that still names the old
version. Read its `overall:` line. A clean run (no tool-name change, every `mcp__`
reference in `plugin/agents/` resolving, only history left in the old-version sweep)
produces **no commit**.

- 2026-10-20 at `2aa0186`, #162/#163, done by hand with the union of idioms described
  under [The count anchors](#the-count-anchors): chef 38 → 38 and dm 15 → 15, with
  nothing to change.
- 2026-12-03, before the v3.6.0 tag, done with the two scripts on chef `3.0.0` →
  `3.1.0` (dm unchanged at `0.13.0`): `tools: (no change)` at 38, resources 91 → 9 as
  the #214 bump recorded, `pin-bump-check.mjs` `overall: OK`. The 26 distinct
  `mcp__construct3-chef__` names in `plugin/agents/` all resolve against the 3.1.0
  tool list. The old-version sweep listed 8 lines, all history: 7 in
  `plugin/CHANGELOG.md` and one comment in `audit.mjs`. Nothing to change.

## The core rule

**A pin-bump issue's tool/surface table is an assertion to test, not ground
truth — pack the package and diff.** Bump issues here are often auto-filed by
the upstream release ("*Filed automatically after publishing …*"), and their
surface tables drift from what actually registers. Build a verified-facts table
before planning; treat every number in the issue as unconfirmed until it comes
from `npm pack`.

### What the issue bodies have actually got wrong

| Bump | Wrong claim | Reality |
|---|---|---|
| chef 1.0.0 / dm 0.7.0 (#61/#60) | #60 listed a "16 tool" read-side surface naming `domain-index`, `domains`, `overrides` | **None of the three is a registered MCP tool**; the real total is 14 |
| same | #60's pin-location list named only `plugin.json` | **Omitted `plugin/agents/c3-implementer.md`**, which carries two dm version references |
| same | chef#98's singular `validate-addon` had shipped under that name | 1.0.0 registers the **plural** `validate-addons`; the singular does not exist |
| same | #60 argued `resolveRootFolder` was unaffected because 0.7.0's features looked unrelated | An argument from release notes — precisely the evidence a silent drift leaves undisturbed. [ADR 0007](/decisions/0007-verifying-the-resolverootfolder-mirror.md) replaces it with a mechanical two-part check |
| chef 1.1.0 / dm 0.8.0 (#73/#74) | Both bodies again named only `plugin.json` as the pin site | **Omitted `c3-implementer.md` again** — the same file, the second consecutive bump |
| same | #73 asserted **both** agents carry hard `tools:` allow-lists | Only `c3-explorer` does; `c3-implementer` has no `tools:` key and says so in its own body |
| dm 0.11.1 (#147) | Pin sites given as `plugin.json` "plus any agent-doc prose naming the pinned version" | **Did not name `c3-implementer.md`**, which writes the version bare (`@0.11.0`, lines 63 and 65), so a `c3-domain-manager@` grep misses it too. This issue was **filed by hand**, not auto-filed |
| chef 2.1.0 / dm 0.11.2 (#162/#163) | Both bodies named only `plugin.json` as the pin site | **Omitted `c3-implementer.md` again** (`:22` for chef, `:63`/`:65` for dm), along with `c3-explorer.md` and `toolchain-config.md` |
| same | #163: "`docs:///` resource surface: one resource added" | **Two** were added (42 → 44). It missed `docs:///process/documentation-conventions` |
| same | Neither body mentioned that both servers move `@genvidtech/mcp-utils` `^0.10.0` → `^0.12.0` | That move fails ADR 0007 part 2 for **both** bumps, and owes the ADR 0009 escalation below |
| chef 3.1.0 (#214) | The body named only `plugin.json` as the pin site | **Omitted `c3-implementer.md` again** (`:22`, a bare `@3.0.0`), along with `c3-explorer.md`, `toolchain-config.md`, `audit-c3-conventions/SKILL.md` and `mcp-check.mjs`: 9 lines at `b3d2c30` |
| same | It asked to re-run "the `docs/tool-surface-reconciliation.md` step" | That file is retired into this page. The name comes from the upstream release instructions (chef `CLAUDE.md` step 4, dm `wiki/process/releasing.md` step 8), reported on 2026-11-29 as GenvidTechnologies/construct3-chef#416 and GenvidTechnologies/c3-domain-manager#99 |

**`c3-implementer.md` is not an anecdote — it is the predictable failure mode.**
Seven data points across five bumps, including a hand-filed issue, so the omission
is not an artifact of bot-generated bodies. Find pin sites by grepping the **bare
version string** (`0.11.0`), not `<package>@<version>`, because `c3-implementer.md`
writes `@<version>` without the package name. Assume the pin-location list is
short until you have grepped it yourself, and check `plugin/agents/c3-implementer.md`
**first**, since it is the one that goes missing every time.

**A wrong claim about the *capability model* is worse than a miscount** — it
mis-scopes the whole job (doubling the apparent uncallable-tool risk). Check
that class of assertion against the agent frontmatter, not just the counts
against the package.

### Behaviour prose in the CHANGELOG: source it from upstream's CHANGELOG

A bump's `[Unreleased]` entry often tells consumers what an agent may notice.
Take that wording from the upstream package's own CHANGELOG **at the release tag**,
not from the bump issue's summary of it:

```bash
gh api 'repos/GenvidTechnologies/construct3-chef/contents/CHANGELOG.md?ref=v2.1.0' --jq .content | base64 -d
```

The issue's summary is an assertion like any other in it. At #162 it compressed
two entries into stronger claims, and the first commit's CHANGELOG repeated them:

- "`apply-recipe` is atomic". Upstream says a refused apply writes nothing, but
  a file-system error during the final writes can still leave earlier files written.
- "the txId no longer moves on reads". Upstream fixed only a directory event
  alone, the first read of a long-unread file on Windows, and the tools' own writes.

The code-reviewer caught both against the tag. Neither surfaces in any check this
page runs, because a tool-name or resource diff says nothing about behaviour.

### Behaviour changes can falsify the `c3-implementer` cheat-sheet

The same upstream CHANGELOG entries can make a `c3-implementer` recipe gotcha wrong.
The cheat-sheet restates chef's recipe-param behaviour in one line per rule, so a chef
fix to that behaviour leaves the gotcha stating the old behaviour. No check on this page
sees it, for the reason above.

For each upstream CHANGELOG entry between the old and the new tag that changes what a
recipe op writes, find the op it names in the cheat-sheet
(`## Recipe-tooling cheat-sheet` in `plugin/agents/c3-implementer.md`). Correct any
gotcha the entry falsifies in the same bump.

This was missed once. chef 2.2.0's CHANGELOG says the `call` shorthand writes a native
boolean instead of `"true"` / `"false"` (construct3-chef#322). The 2.2.0 bump (#171)
did not touch gotcha 3, which kept saying `true` → `"true"` until #189. During that
time the agent told implementers that `call` stringifies booleans, which contradicted
the `docs/c3` rule to write a native `true`/`false` in a boolean slot.

**Grep for each upstream issue the entries name, not only the cheat-sheet.** Shipped
text that waits on an upstream fix names the upstream issue, and the release that
fixes it makes that text false. For each issue number in the CHANGELOG entries
between the two tags, run:

```bash
grep -rn -E 'construct3-chef(#|/issues/)371([^0-9]|$)' plugin README.md --exclude-dir=node_modules
```

The pattern matches both the `owner/repo#N` form and an issue URL, and it does not
match a longer number such as `3710`.

Correct every hit outside `plugin/CHANGELOG.md` that says the fix has not happened:
"does not … yet", "tracks", "until". Past CHANGELOG entries are history and stay.
At #214, chef 3.1.0 fixed construct3-chef#371, and `construct3-guide.md` § "Keep
Boolean Slots Constant" still said "construct3-chef does not reject one yet". The
cheat-sheet check did not see it, because the sentence is in `docs/c3`, not in the
agent. The code-reviewer found it.

**When a release adds a check, say what it cannot see.** An upstream CHANGELOG
states what a new refusal covers, and agent text copied from it tends to say that
every bad value is refused. Read the checker in the installed `dist/` and name the
inputs it does not classify, because a bad value in one of them is still accepted.
At #214, the first draft of cheat-sheet item 17 said that anything but a native
boolean is refused in a boolean slot. Chef 3.1.0's `dist/c3/booleanSlots.js`
classifies a function or custom-action argument only when a sheet defines the callee
and its definitions agree on that parameter's type, and a built-in ACE parameter only
when chef's table has an entry for it. The
upstream CHANGELOG names other limits (addon ACE parameters, and call sites that a
recipe turns boolean without writing them), but not these. The code-reviewer found
the gap, and item 17 now lists them.

### The `minVersion` row: grep the key, not the word

A plain pin bump leaves every skill's `minVersion` floor alone, so bump plans
usually pledge a row saying so. **Write that row over the key line.** Copy it
from here, not from memory:

```bash
# must print 0: no minVersion key line added or removed on the branch
git diff origin/main...HEAD -- plugin | grep -c -E '^[-+]\s*minVersion:'
# positive control, so the pattern is known to be live (7 at e1c1a7e:
# 5 in skill frontmatter, 2 in audit.test.mjs)
git grep -c -E '^\s*minVersion:' origin/main -- plugin
```

The bare word is wrong because the plan's own edits put it back in the diff.
Every bump's CHANGELOG entry says "the `minVersion` floor holds at …", and
`audit-c3-conventions/SKILL.md`'s example-pin line, which the bump edits,
mentions `minVersion` too. A bare-word grep therefore returns 4 lines on a
correct branch, and the row reads red.

This has happened twice. The bare-word row was amended as *defective* on #162,
and the same row was written again for #170, even though #164 in between had
used the right form ("every `minVersion:` key line is unchanged"). Both times
the row was paraphrased instead of copied.

## The rule is not limited to pin-bump issues

It applies to **any issue whose deliverable is prose asserting how a tool
behaves**. #32 asked for guidance recommending `validate-addons` in a validate
chain, and three facts that shaped the resulting prose appeared nowhere in the
issue:

- it is a real **CLI subcommand** (not MCP-only) — without which the whole
  `commands.validate` mechanism would not work;
- it sets `exitCode = 1` on findings, so it chains with `&&`;
- it is **inert on non-bundling projects** (the missing-package pass is gated on
  `usedAddons` entries marked `bundled: true`), which is what made recommending
  it unconditionally safe.

Two sibling tools (`diff-addon-aces`, `scan-addon-usage`) turned out to have
**no CLI subcommand at all** and had to be excluded.

## Mechanics — and the three ways this check fakes a pass

**Extract into a fixed scratchpad path, not `mktemp -d`.** The Bash cwd resets
to the repo root after any call that leaves it, so a fresh mktemp name is
unrecoverable on the next call and multi-grep inspection breaks.

Note chef `1.0.0` moved the registry to `dist/mcp/server.js`, so a bare
`dist/server.js` grep now silently finds nothing.

1. **A silent-zero grep looks like absence.** Take registration claims from the
   registry idiom in `dist/` (`reg("…"` / `registerTool("…"`).
2. **Over-matching reads as a *find*, which is worse.** A packed tarball carries
   prose alongside `dist/`, so a bare token-shaped grep over the whole tree
   returns prose and ADR *filenames* as though they were registered surface.
   The `files` list in chef's `package.json` (read 2026-11-29) shows what the
   prose is at each tag:

   | Tag | `files` |
   |---|---|
   | `v1.1.0` (the #72 check) | `dist`, `docs`, `CHANGELOG.md`, `LICENSE`, `README.md` |
   | `v3.0.0` | `dist`, `wiki`, `raw`, `CHANGELOG.md`, `LICENSE`, `README.md` |
   | `v3.1.0` | `dist`, `wiki/index.md`, `wiki/reference`, `CHANGELOG.md`, `LICENSE`, `README.md` |

   In the #72 check,
   `grep -roh "extract-[a-z-]*"` over chef `1.1.0` returned `extract-path`
   beside the real `extract-template` — and `extract-path` is only a fragment of
   an ADR filename. **A miss looks like absence and gets doubted; a spurious hit
   looks like evidence and gets believed.** Treat a whole-tree token grep as a
   *presence-anywhere* probe only.
3. **A discarded stderr can report a false clean.** In the chef 1.1.0 / dm 0.8.0
   bump, `diff -rq A B --include='*.js' 2>/dev/null` returned empty and read as
   "no differences" — but `diff` has **no `--include` flag** (that is grep's), so
   the command had *failed*, not passed. The ADR 0007 discharge nearly rested on
   it.

**Every "nothing changed" conclusion must come from an invocation whose exit
status and stderr you actually observed.** That is the same class of evidence a
silent-zero grep fakes, so treat (1) and (3) as one habit, not two cautions.

## The second re-grounding surface reconcile-mcp-pin does not cover

A `c3-domain-manager` bump also touches `audit.mjs`'s discovery check, which
hand-mirrors `@genvidtech/mcp-utils`'s `resolveRootFolder` semantics
([ADR 0006](/decisions/0006-detect-discovery-ambiguity.md)):

- `classifyDiscovery` / `checkDiscoveryAmbiguity` — the ambiguity finding and the
  suppression precedence (explicit `--project-dir` > env `C3_PROJECT_DIR` >
  discovery);
- `resolveDiscoveryPick` — the depth-1 pick derivation;
- `resolveMcpProjectDirOverride` — the `.mcp.json` override semantics.

The latter two were added in #49. That is script *logic*, not an agent tool
list, so a bump that changes discovery/override behavior **silently breaks the
mirror** — re-verify all of it against the new `resolveRootFolder`.

### Discharging that obligation — ADR 0007's two-part check

Do **not** re-derive the four mirror functions against `resolveRootFolder` on every
bump. That asks a reader to notice the *absence* of a change, which is unreliable in
exactly the direction that matters. Instead run a **mechanical two-part check on the
published packages**:[^adr-0007]

1. **Diff the adapter.** `dist/adapters/locations.js` is where `c3-domain-manager`
   calls `resolveRootFolder`. Byte-identical between the old and new versions means
   dm's *use* of discovery is unchanged.
2. **Prove the transitive dependency cannot move.** An identical adapter is **not
   sufficient** — `resolveRootFolder` lives in `@genvidtech/mcp-utils`, reached through
   a **range**, so identical calling code can still reach a different implementation.
   Read the range from the new package's `package.json` and enumerate that
   dependency's published versions. It passes only if the range **cannot** resolve to
   a version that has not been reviewed.

**Both must hold, and part 2 is the one that is easy to skip.** At #60,
`locations.js` was byte-identical `0.6.2` to `0.7.0`, and `^0.5.1` admitted only
`0.5.1` (the sole non-placeholder version then published), so the range was pinned in
practice — `audit.mjs` was left untouched as a **verified** conclusion rather than an
assumed one.[^adr-0007]

**Run both parts with the kept script, not by hand.** `scripts/pin-bump-check.mjs`
(#148) replaces the ad-hoc `cmp` / `diff -rq` / `npm view` commands that every bump
from #60 to #147 wrote fresh, each one a fresh chance at the fake passes listed above:

```bash
node scripts/pin-bump-check.mjs @genvidtech/c3-domain-manager@0.11.0 @genvidtech/c3-domain-manager@0.11.1
```

It installs both specs into sealed temp dirs (the same path `scripts/mcp-surface.mjs`
uses, so no `tar`), then reports:

- a **control**: the two `package.json` files must compare as different, or the run
  aborts with exit 1 before any verdict, because a comparator that can't say
  "different" can't be trusted to say "identical";
- **part 1**: `dist/adapters/locations.js`, byte-compared, for `c3-domain-manager`
  only (any other package gets an explicit `[NOT-APPLICABLE]`, not a silent skip);
- a recursive `dist/` comparison, listing every differing file and the corpus size on
  each side (`corpus: 80 file(s) old, 80 file(s) new` at #147). A differing `dist/` is
  informational, but an empty one is an error;
- **part 2**: both versions' `@genvidtech/mcp-utils` ranges, and the published versions
  the new range resolves to (`npm view`), checked against the reviewed baseline. The
  script reads that baseline from the `Reviewed baseline: {…}` comment in `audit.mjs`,
  so **widening the baseline means editing that comment**, and the script picks it up.
  It also means editing `scripts/test/pin-bump-check.test.mjs`: its
  `parseReviewedBaseline: real audit.mjs` test asserts the real baseline set with
  `deepEqual`, so the gate goes red until the expected list gains the new member.
  The #162/#163 plan missed this, and the gate caught it. A version outside it reports `FAILS procedurally — escalate per ADR 0009` and exits
  1. The escalation itself (the closure diff below) is still done by hand;
- the `package.json` fields that differ (`bin`, `dependencies`, …), so a CHANGELOG
  "nothing changed" claim can name what was compared;
- every line under `plugin/` (`node_modules` excluded) containing the **bare** old
  version: the `c3-implementer.md` pin site included. Hits are printed, not
  classified: a CHANGELOG history line or an unrelated `0.11.1` belonging to chef is
  yours to dismiss.

Exit 0 means no check failed or errored (informational and not-applicable checks don't
count against it), 1 means some check failed or errored, and 2 means bad arguments. An
unreadable file is an `[ERROR]`, never `[IDENTICAL]`. A failure to remove the temp dirs
afterwards is only a stderr warning and does not change the exit code; `--keep` leaves
them in place and prints where. Run against dm `0.11.0` → `0.11.1` it reproduced #147's
hand-run result exactly, and exited 0.

**Run it twice: before editing the pin sites, and again after.** The sweep searches
for the *old* version. Before the edit, its hits are the to-do list, including the
`c3-implementer.md` site. After the edit, only history should remain: CHANGELOG
entries, test fixtures, and prose such as "Since `@0.11.0`", which is correct as
written. A hit in `plugin.json`, an agent's pin heading, or `toolchain-config.md` after
the edit means a site was missed.

Two limits. It needs the network, for the installs and for `npm view`. And on Windows,
if npm's own `npm-cli.js` isn't found beside `node.exe`, the fallback route through
`npm.cmd` refuses range characters (`^`, `<`, `>`, spaces) rather than pass them
through a shell, so part 2 reports `[ERROR]` for any real range. That fails closed and
never reads as a pass, but it means part 2 must then be checked by hand.

### When part 2 fails — the ADR 0009 escalation

Part 2 is a **cheap proxy**: "the range cannot move" is easy to evaluate and, when
true, makes the expensive question moot. When it fails, the underlying question —
*did the mirrored implementation actually change?* — is still answerable mechanically.
**Escalate to a diff of the mirrored function's own dependency closure**, not to
re-reading the mirror for plausibility, and never to an argument from release
notes:[^adr-0009]

1. Pack both the previously-reviewed `mcp-utils` version and the newly-resolvable one.
2. Diff `dist/resolveRootFolder.js` **and every module it imports** — currently just
   `mcpError.js`. Byte-identical means the mirrored semantics cannot have changed,
   whatever else moved in the package.
3. Run a recursive `diff -rq` over `dist/` as a **completeness check**, confirming that
   what *did* change lies outside that closure.
4. **Record the reviewed baseline** — the set of `mcp-utils` versions whose
   `resolveRootFolder` has been verified equivalent — so the next bump starts wider.

This first fired at **#74** (dm `0.7.0` to `0.8.0`), and harder than ADR 0007
anticipated: dm did not drift *within* a range, it **moved the range** from `^0.5.1`
to `^0.7.0`, crossing two 0.x minors — breaking-capable under 0.x semver — while the
published versions had grown to `["0.0.1", "0.5.1", "0.6.0", "0.7.0"]`.[^adr-0009]

| Check | Result |
|---|---|
| part 1 — dm `dist/adapters/locations.js`, `0.7.0` vs `0.8.0` | **byte-identical** |
| part 2 — range moved, unreviewed versions published | **fails procedurally** |
| `dist/resolveRootFolder.js`, mcp-utils `0.5.1` vs `0.7.0` | **byte-identical** |
| `dist/mcpError.js` (its only import) | **byte-identical** |
| what *did* change in `0.7.0` | `optimisticWatcher.js`, `walkFiles.js`, `index.js`, new `observedState.*` — **all outside the closure** |

All four mirror functions therefore needed **no logic change**; only the provenance
comment moved, from `@0.5.1` to `@0.7.0`.[^adr-0009]

**This is a pass, not a waiver.** The distinction worth preserving is between the
*check* failing and the *risk* materializing. The range moving is what **forced** a
review that release notes would have talked us out of — and the review then found that
nothing had moved.[^adr-0009]

> **The reviewed baseline is now state the check depends on.** It currently stands at
> **{0.5.1, 0.7.0, 0.8.0, 0.10.0, 0.12.0, 0.13.0, 0.14.0}**, recorded in the provenance comment above
> `scanC3ProjectMarkers` in `audit.mjs`, in ADR 0009, and — for `0.10.0` — in ADR 0015.
> `0.12.0` is recorded in that comment and on this page only (#162/#163), and so
> were `0.8.0`, and `0.13.0` and `0.14.0` (#183/#184). ADR 0009's "record it … in this record" described the first
> escalation. A later widening that passes on byte-identity goes in the comment and
> on this page; ADRs stay historical. A widening that needs a new adjudication, as
> `0.10.0` did, gets its own record (ADR 0015).
> **A baseline that is not written down silently resets the check to its most expensive
> form.** Note the members were not all admitted by the same standard: the first three
> are byte-identical to one another, while `0.10.0` is **semantically equivalent but
> textually different**. Diffing it against `0.8.0` returns a dirty result that was
> already adjudicated — see ADR 0015.

**Part 2 expired again on 2026-09-01, exactly as predicted** — and the trigger was the
one this page called out rather than the expected one. The previous revision said the
range was pinned in practice "until `mcp-utils 0.8.0` publishes. **A dm bump is not the
only trigger.**" Both halves fired at once: `mcp-utils 0.8.0` published, and **chef**
moved `^0.7.0` → `^0.8.0` alongside dm. This is the **first chef-side trigger** of an
obligation written for dm bumps.[^adr-0009]

The ADR 0009 escalation was run for the chef `1.2.0` / dm `0.9.0` bump, with every
`diff` exit status observed:

| Check | Result |
|---|---|
| ADR 0007 part 1 — dm `dist/adapters/locations.js`, `0.8.0` ↔ `0.9.0` | **byte-identical** |
| ADR 0007 part 2 — range moved `^0.7.0` → `^0.8.0` (both servers) | **fails procedurally** |
| `dist/resolveRootFolder.js`, mcp-utils `0.7.0` ↔ `0.8.0` | **byte-identical** |
| `dist/mcpError.js` — its only non-node import | **byte-identical** |
| `diff -rq` over `dist/` (completeness) | only `exposeDocs.*`, `index.d.ts(.map)`, `index.js.map` differ — `index.js` itself identical, all **outside the closure** |

**Verdict: PASS.** `audit.mjs`'s four mirror functions needed **no logic change**; only
the baseline widened.

### When the closure diff itself comes back dirty — the ADR 0015 escalation

Every discharge above ended in byte-identity, which is why ADR 0009 states it as the
pass condition. **The dm `0.9.0` → `0.10.1` bump (#107) is the first where it did not
hold** — and all three rungs failed at once:

| Check | Result |
|---|---|
| ADR 0007 part 1 — dm `dist/adapters/locations.js`, `0.9.0` ↔ `0.10.1` | **FAILS** — gained `resolveProjectRoots`, `deriveProjectId`, `deriveUniqueProjectIds`, `buildRegistry` |
| ADR 0007 part 2 — range moved `^0.8.0` → `^0.10.0`; mcp-utils `0.9.0` **and** `0.10.0` published | **FAILS procedurally** |
| ADR 0009 step 2 — `dist/resolveRootFolder.js`, mcp-utils `0.8.0` ↔ `0.10.0` | **FAILS — first dirty closure diff** |

The cause was a refactor: mcp-utils `0.10.0` added a plural `resolveRootFolders` owning
the discovery walk, and reimplemented the singular as a narrowing wrapper. **Decompose
along the four axes the mirror actually depends on** rather than judging the diff's
size:[^adr-0015]

| Axis | Finding at `0.8.0` ↔ `0.10.0` |
|---|---|
| Discovery walk (scan, prune, depth-1 collection) | **identical** except `{path: x}` → `{paths: [x]}` |
| **Filtering policy** — was a name-based exclusion added? | **none** — the mirror's deliberate inclusion of `node_modules` and dot-dirs stays faithful |
| Narrowing — 1 → success shape, ≥2 → ambiguity error | same, with a **byte-identical error message** |
| Closure boundary | imports are `node:fs`, `node:path`, `./mcpError.js`; `mcpError.js` **byte-identical**; the differing `walkFiles.js` is **outside** the closure |

**Verdict: PASS**, on semantic equivalence rather than byte-identity. Check the
filtering axis explicitly — it was previously implied by byte-identity, and is easiest
to lose at exactly the moment it starts to matter.

**dm's adapter failing part 1 did not widen the scope**, and it is worth being precise
why: what `locations.js` gained is dm's **plural, multi-project** path, and the plugin
declares one `server` invocation with no `--project`. Only the singular path is
exercised. Were that to change, the mirror's ambiguity semantics would genuinely be in
question — in the plural path two marker-bearing siblings are a **success returning
both**, not the `mcpError` the mirror reports as a discovery-ambiguity finding.

**The dm `0.10.1` → `0.11.0` bump (#130) passed ADR 0007 outright** — both parts,
no escalation. Part 1: `dist/adapters/locations.js` byte-identical (`cmp`
exit 0). Part 2: the range stayed `^0.10.0`, and the published `mcp-utils` versions
were `0.0.1` through `0.10.0` with no `0.11.0`, so the range could only resolve to
`0.10.0`, already in the reviewed baseline. No ADR 0009/0015 escalation was owed.

**The dm `0.11.0` → `0.11.1` bump (#147) passed ADR 0007 outright too**, on the
same evidence. Part 1: `dist/adapters/locations.js` byte-identical (`cmp` exit 0).
All of `dist/` was identical too (`diff -rq` exit 0). Part 2: the range stayed
`^0.10.0`, and the newest published `mcp-utils` was still `0.10.0`.

**Part 2 expired again at the chef `2.1.0` / dm `0.11.2` bumps (#162/#163).** Both
servers moved the range `^0.10.0` → `^0.12.0`. `mcp-utils` `0.11.0` and `0.12.0` had
both published, but `^0.12.0` admits only `0.12.0`, so `0.11.0` needed no review.
`scripts/pin-bump-check.mjs` reported `[FAIL] ADR 0007 part 2 … FAILS procedurally`
for both pairs, and the ADR 0009 escalation was run against the installs it kept
(`--keep`), with every exit status observed:

| Check | Result |
|---|---|
| ADR 0007 part 1 — dm `dist/adapters/locations.js`, `0.11.1` ↔ `0.11.2` | **byte-identical** (11214 bytes) |
| ADR 0007 part 2 — range moved `^0.10.0` → `^0.12.0` (both servers) | **fails procedurally** |
| `dist/resolveRootFolder.js`, mcp-utils `0.10.0` ↔ `0.12.0` | **byte-identical** (`cmp` exit 0) |
| `dist/mcpError.js` — its only non-node import, which imports nothing | **byte-identical** (`cmp` exit 0); a `cmp` of two different files exited 1 as the control |
| `diff -rq` over `dist/` (completeness, 72 files each side) | exit 1; only `index.d.ts(.map)`, `observedState.*` and `optimisticWatcher.*` differ, all **outside the closure** |

**Verdict: PASS.** No logic change in `audit.mjs`; the baseline widened to include
`0.12.0`. Part 2 will expire again the moment a server's range admits a newer
`mcp-utils`.

**Part 2 expired again at the chef `3.0.0` / dm `0.13.0` bumps (#183/#184), and the
two servers moved to different ranges:** dm `^0.12.0` → `^0.13.0`,
chef `^0.12.0` → `^0.14.0`. Each range admits only its own minor, so both new
versions needed review. `scripts/pin-bump-check.mjs` reported `FAILS procedurally`
for both pairs, and the escalation was run against the installs it kept:

| Check | Result |
|---|---|
| ADR 0007 part 1 — dm `dist/adapters/locations.js`, `0.12.0` ↔ `0.13.0` | **byte-identical** (11214 bytes) |
| ADR 0007 part 2 — dm `^0.12.0` → `^0.13.0`, chef `^0.12.0` → `^0.14.0` | **fails procedurally** |
| `dist/resolveRootFolder.js`, mcp-utils `0.12.0` ↔ `0.13.0` and `0.12.0` ↔ `0.14.0` | **byte-identical** (`cmp` exit 0, both pairs) |
| `dist/mcpError.js` — its only non-node import | **byte-identical** (`cmp` exit 0, both pairs); a `cmp` of two different files exited 1 as the control |
| imports of `resolveRootFolder.js` | unchanged: `node:fs`, `node:path`, `./mcpError.js` |
| `diff -rq` over `dist/`, `0.12.0` ↔ `0.14.0` (72 files each side) | exit 1; only `index.*`, `mcpContent.*` and `observedState.*` differ, all **outside the closure** |

**Verdict: PASS.** No logic change in `audit.mjs`; the baseline widened to include
`0.13.0` and `0.14.0`, and after the widening both `pin-bump-check.mjs` runs exit 0.

## The explorer allow-list is *not* chef's `READ_ONLY` set

The obvious mechanical check — diff chef's `READ_ONLY` tools against `c3-explorer`'s
allow-list and add what is missing — is **wrong in both directions**, and wrong in a
way that changes a **capability**, not just a doc.[^reconciliation]

Measured at chef `1.2.0` (unchanged from `1.1.0`): **24 `READ_ONLY` + 10 `MUTATE` + 2 unannotated**
(`generate-sids`, `regenerate`) = **36** `reg()` tools, while the explorer's chef
allow-list holds **25**. Three deliberate divergences explain the gap:[^reconciliation]

- **`validate-recipe` is `READ_ONLY` but deliberately excluded.** It belongs to the
  *implementer's* recipe workflow ("always `validate-recipe` before `apply-recipe`").
  Adding it "to close the gap" silently widens a **haiku** agent's envelope. **Leave
  it out.**
- **`list-ops` is in the allow-list but is not a `server.js` `reg()` tool** — it is
  registered in `dist/mcp/opsRegistry.js`, outside the file the count anchors grep.
- **`generate-sids` is in the allow-list but carries no annotation at all**, so an
  annotation-driven filter drops it. It is genuinely non-mutating — it mints SIDs
  without touching files.

So the relation is **allow-list = (annotated `READ_ONLY`) minus `validate-recipe` plus
`list-ops` plus `generate-sids`**. Re-derive that relation when the counts change,
rather than asserting the two sets should match. If a future bump genuinely makes
`validate-recipe` explorer-appropriate, that is a deliberate capability decision
deserving its own rationale — not a reconciliation side-effect.[^reconciliation]

**Ops tools have lived outside `server.js` since chef 0.10.0 (#89).** The
user-defined-ops surface — static `list-ops` plus dynamically-registered `op-<name>`
tools, one per file in the project's `ops/` dir — registers in `opsRegistry.js`. A
`server.js`-only grep therefore **diffs empty for an ops bump even though the surface
grew.** `list-ops` is `READ_ONLY` (so it belongs in the explorer allow-list);
`op-<name>` is `MUTATE` and dynamic (so it belongs in implementer docs only,
documented as a *class*, since the names are not fixed).[^reconciliation]

**Re-measured at chef `2.0.0` (#120): the allow-list holds 26.** The single new
tool is `list-projects` — chef's own, distinct from c3-domain-manager's
same-named tool added at `0.10.1` (#107) — and it is `reg()`-registered as
chef's one project-**un**scoped tool (see the `regP`/`reg` idiom split under
"The count anchors" below). The relation above is otherwise unchanged; `list-ops`
also moved at this bump, from `opsRegistry.js` into the `server.js` surface
proper, without changing its `READ_ONLY` status or its place in the allow-list.

## A scope rename reaches past the tool lists

A package **scope rename** is a pin bump that also changes the package *name*, so it
splits into three categories that must be handled differently:[^reconciliation]

| Category | Action |
|---|---|
| **Functional — must migrate** | the `plugin.json` pins **and** every skill's `metadata.expects.mcp.package`, which drives the audit's version probe. Also revisit each `minVersion` floor: the new scope's first-published version may exceed the old floor, so it is a deliberate keep-vs-raise call, not an automatic copy. |
| **Live prose — should migrate** | version and scope mentions in agent bodies, `plugin/CONVENTIONS.md`, `plugin/docs/c3/toolchain-config.md`, `CLAUDE.md`, and the grounding/reconciliation docs, whose `npm pack` commands must name the live scope. |
| **Historical records — must NOT rewrite** | past `plugin/CHANGELOG.md` entries and `wiki/decisions/*.md`. They record the scope that *shipped at the time*; rewriting them falsifies history. Only the new `[Unreleased]` entry names the new scope. |

The old scope stays **resolvable** (frozen, not unpublished), so a version probe
against the stale package still "works" — **pack both old and new and diff their
registration names** rather than trusting a "no change" claim.[^reconciliation]

## A resource repath reaches past the tool lists too

Everything above verifies **tools**. A server can leave its tool surface
byte-identical and still ship a breaking change, because MCP **resources** are a
separate capability that no tool-side check touches.

The chef `1.1.0` → `1.2.0` bump is the worked example. `reg("…")` was **36 at both**
versions with byte-identical name sets, and the `READ_ONLY`/`MUTATE` split was 25/11 at
both — so every check in this page passes, and none of them sees the actual change:
every `docs:///` resource name repathed when chef retired its flat `docs/` tier into a
recursive `wiki/` bundle. `docs:///cli` became `docs:///reference/cli`; `docs:///TOC`
became `docs:///index`.

**The dangerous sentence in a bump issue is "no tool was added, removed, or renamed."**
It is usually true and it reads as *nothing to reconcile*. The question to ask is **"did
anything a consumer addresses by name move?"**, not "did the tool list change?"

### Verify resource names against a live `resources/list`

Not against the issue's rename table, and not only against the tarball.

- The **issue's table** is an assertion, exactly like its tool table — this page's core
  rule applies unchanged.
- The **tarball** is better but is still a *derivation*: you must read the server's
  `exposeDocs(...)` call for its `docsDir` and `recursive` options and then reproduce the
  name computation (relative path, POSIX separators, `.md` stripped) in your head. Each
  step is a place to be wrong.
- A **live `resources/list`** skips all of that and returns the names the server actually
  serves.

Run the kept probe, `scripts/mcp-surface.mjs` (#134), with the old and new pins
side by side:

```bash
node scripts/mcp-surface.mjs @genvidtech/c3-domain-manager@0.10.1 @genvidtech/c3-domain-manager@0.11.0
```

For each spec it installs the package into a sealed temp dir and starts it over stdio
with `server`. It then sends `initialize` and the `notifications/initialized`
notification, followed by `tools/list`, `resources/list` and `resources/templates/list`.
It prints each spec's counts and sorted names, then the added/removed set difference
between consecutive specs. Always pass the **old** pin as well as the new one. The old
arm reproducing its recorded count is the control that the probe discriminates; a new
arm alone proves nothing. Before #134 this probe was rewritten from scratch on four
bumps (#88/#89, #107, #120, #130).

It fails loudly, with the server's stderr, when the server exits early, times out,
returns a JSON-RPC error, or lists no tools or no resources. It never prints a count of
0 as a result. `--server <cmd…>` probes an already-installed server offline (put
`--timeout`/`--keep` before it).

The script handles the setup facts that each cost an iteration at #130. Keep them in
mind when reading its code, or if you ever probe by hand:

- **A packed tarball carries no `node_modules`.** The script sidesteps this by running
  `npm install <spec> --omit=dev --ignore-scripts` rather than `npm pack`, which also
  needs no `tar` binary. It seals the temp dir with a `{}` `package.json` first, because
  `%TEMP%` is itself an npm project.
- **Resolve the server's script path to absolute when you also set the child's `cwd`.**
  A relative `<dir>/package/dist/cli.js` resolves against the *new* cwd and points
  nowhere. With the child's stderr discarded, the probe sees no reply and reports only
  its own timeout: the discarded-stderr trap above, firing on the instrument rather
  than the measurement.
- **On Windows, wait for the server to exit before removing its temp dir.** The dir is
  the child's cwd, so removing it right after `kill()` fails with `EPERM`. This was
  measured on the script's first live run.
- **c3-domain-manager needs no project to answer `resources/list`.** With no
  `project.c3proj` marker it warns, falls back to its cwd, and serves normally, so no
  fixture project is required.

Measured this way on 2026-09-01, before rewriting any reference:

| Pinned server | `resources/list` entries |
|---|---|
| `@genvidtech/construct3-chef@1.2.0` | **51** — 50 documents under `wiki/` plus a static `readme` |
| `@genvidtech/construct3-chef@2.0.0` | **59** — re-probed 2026-09-18 (#120); purely additive, all 8 new entries are `docs:///decisions/0034-…` through `0041-…`, nothing repathed or removed |
| `@genvidtech/c3-domain-manager@0.9.0` | **37** |
| `@genvidtech/c3-domain-manager@0.10.1` | **40** — re-probed 2026-09-15 (#107) |
| `@genvidtech/c3-domain-manager@0.11.0` | **41** — probed 2026-09-23 (#130); purely additive, the one new entry is `docs:///decisions/0030-classification-coverage-gate`; nothing repathed or removed. The 0.10.1 arm, re-probed in the same run, still returned 40 — the control that the harness discriminates |
| `@genvidtech/c3-domain-manager@0.11.1` | **42** — probed 2026-10-08 (#147) with `scripts/mcp-surface.mjs`; purely additive, the one new entry is `docs:///reference/key-dependencies`; nothing repathed or removed. The 0.11.0 arm, re-probed in the same run, still returned 41. Tools 15 → 15 with identical names, templates 1 → 1 |
| `@genvidtech/construct3-chef@2.1.0` | **74** — probed 2026-10-20 (#162); purely additive, the 15 new entries are `docs:///architecture/addon-tooling`, `docs:///process/canonical-fixture`, `docs:///process/verification-traps` and `docs:///decisions/0042-…` through `0053-…`; nothing repathed or removed. The 2.0.0 arm, re-probed in the same run, still returned 59. Tools 38 → 38 with identical names, templates 1 → 1 |
| `@genvidtech/c3-domain-manager@0.11.2` | **44** — probed 2026-10-20 (#163); purely additive, the two new entries are `docs:///decisions/0031-pre-connect-log-stderr-fallback` and `docs:///process/documentation-conventions`; nothing repathed or removed. The 0.11.1 arm, re-probed in the same run, still returned 42. Tools 15 → 15 with identical names, templates 1 → 1 |
| `@genvidtech/construct3-chef@2.2.0` | **84** — recorded in PR #178 (#171), merged 2026-11-02; purely additive, the 10 new entries are `docs:///decisions/0054-…` through `0063-…`; nothing removed. Tools 38 → 38 with identical names, templates 1 → 1. Row added at #183/#184 from the figures recorded in PR #178 |
| `@genvidtech/c3-domain-manager@0.12.0` | **44** — recorded in PR #178 (#170), merged 2026-11-02; unchanged from 0.11.2. Tools 15 → 15 with identical names, templates 1 → 1. Row added at #183/#184 from the figures recorded in PR #178 |
| `@genvidtech/construct3-chef@3.0.0` | **91** — probed 2026-11-05 (#184); purely additive, the 7 new entries are `docs:///decisions/0064-…` through `0070-…`; nothing repathed or removed. Tools 38 → 38 with identical names, templates 1 → 1 |
| `@genvidtech/c3-domain-manager@0.13.0` | **45** — probed 2026-11-05 (#183); purely additive, the one new entry is `docs:///decisions/0032-link-safe-walks`; nothing repathed or removed. Tools 15 → 15 with identical names, templates 1 → 1 |
| `@genvidtech/construct3-chef@3.1.0` | **9** — probed 2026-11-29 (#214); the first bump that **removes** chef resources outright, with no new name for them (at `1.2.0` every name moved, see "A resource repath reaches past the tool lists too" above). The package ships only its external docs (construct3-chef#387): 83 entries are gone, every `docs:///decisions/*` (`0001`–`0070` and `index`), `docs:///process/*` (5), `docs:///architecture/*` (4), `docs:///log`, `docs:///wiki-schema` and `docs:///local-verification-practice`. The one new entry is `docs:///reference/mcp`. What stays: `docs:///index`, `docs:///readme` and the six other `docs:///reference/*` pages. No plugin citation moved, because every chef URI the plugin cites is among them. The 3.0.0 arm, re-probed in the same run, still returned 91. Tools 38 → 38 with identical names, templates 1 → 1 |

Both 2026-09-01 figures matched the counts the bump issues claimed, which is worth
noting in the other direction: **the probe is cheap enough that confirming a correct
issue costs almost nothing**, and it is the only thing that would have caught a wrong
one before 26 citations were rewritten against it.

**And at the very next bump it caught one.** #107 asserted *"Resource surface:
unchanged since 0.9.0 — no `docs:///` URI was added, renamed, or removed in 0.10.0 or
0.10.1."* The probe returned **40** against 0.9.0's 37. Three URIs were **added**
(`docs:///acceptance-criteria-failure-modes`,
`docs:///decisions/0028-mcp-server-multi-project-support`,
`docs:///decisions/0029-txid-rejection-diagnostics`); the removal-direction set
difference was empty, so nothing moved and no citation reconciliation was owed. The
issue's *conclusion* survived; its *argument* did not. Note this is the inverse of the
chef `1.2.0` case above — there the tool surface was identical and the resources
repathed; here the resources were claimed identical and had grown. **Run the probe in
both directions rather than trusting either claim.** The same run also confirmed the four old flat stems
(`cli`, `ops`, `recipe-reference`, `TOC`) were **gone**, which a "names were added"
reading of the issue would not have established.

Two riders worth carrying forward:

- **`resourceTemplates`: both servers register exactly one template, `docs:///{+path}`.**
  The 2026-09-01 record said templates *"came back empty on both servers"*. A #107 probe
  returned 1 for c3-domain-manager, which left the two figures in conflict. #134 settled
  it on 2026-09-25 by calling `resources/templates/list` explicitly. It returned **1**
  (`docs:///{+path}`) at the **same versions** the empty reading was taken against:
  c3-domain-manager `0.9.0` (37 resources) and construct3-chef `1.2.0` (51 resources),
  both matching the table above. It also returned 1 at dm `0.10.1` and `0.11.0` and at
  chef `2.0.0`. So the empty reading was wrong, not a version difference. How it was
  taken is not recorded. **The actionable half still holds:** every probed version also
  lists its documents as concrete `docs:///…` entries in `resources/list`. Those URIs are
  what a consumer addresses and what a bump can move, so diff `resources/list`, not the
  template count.
- **Both bundled servers register the `docs` scheme.** chef serves
  `docs:///reference/cli`; c3-domain-manager serves
  `docs:///reference/domain-architecture`. A resource is therefore only addressable as
  the **pair** — server plus URI — which is what ADR 0013 makes normative.[^adr-0013]

## The count anchors

**These totals are the anchors the *next* bump greps against to sanity-check its own
diff.** Refreshing them is a checklist item, not a judgement call, because leaving them
stale doesn't break the bump that made them wrong — **it breaks the one after**, and
that failure mode is invisible at the time you cause it.[^reconciliation]

The checklist has two parts: the idiom counts in the table below, **and** a row per
new pin in the `resources/list` table under [Verify resource names against a live
`resources/list`](#verify-resource-names-against-a-live-resourceslist). The second
is the one that gets skipped. The chef `2.2.0` / dm `0.12.0` bump (#170/#171)
refreshed the idiom counts but added no `resources/list` rows. #183/#184 had to
backfill them from the figures PR #178 recorded, which made those rows inherited,
not measured.

**Packages pinned:** `@genvidtech/construct3-chef` and `@genvidtech/c3-domain-manager`,
in `plugin/.claude-plugin/plugin.json`'s `mcpServers`.

| Server | Idiom | Location | Count |
|---|---|---|---|
| construct3-chef | `regP("…")` (project-scoped) | `dist/mcp/server.js` | **37** at `3.1.0`, `3.0.0`, `2.2.0`, `2.1.0` and `2.0.0` — includes `list-ops`, moved in from `opsRegistry.js` at `2.0.0` |
| construct3-chef | `reg("…")` (unscoped) | `dist/mcp/server.js` | **1** at `3.1.0`, `3.0.0`, `2.2.0`, `2.1.0` and `2.0.0` — `list-projects` only. It starts its line, so a pattern that needs a character before `reg(` counts 0 |
| construct3-chef | total | — | **38** at `3.1.0` — identical name set to `3.0.0` (#214); **38** at `3.0.0` — identical name set to `2.2.0` (#184); **38** at `2.2.0` — identical name set to `2.1.0` (#171); **38** at `2.1.0` — identical name set to `2.0.0` (#162); **38** at `2.0.0` — was **37** at `1.2.0` (`reg()` **36** + `list-ops` **1**), **35**, **31** |
| c3-domain-manager | `registerProjectTool` + one direct `registerTool` | `dist/mcp/server.js` | **15** at `0.13.0` (14 + 1) — identical name set to `0.12.0`, `dist/mcp/server.js` byte-identical (#183); **15** at `0.12.0` (14 + 1) — identical name set to `0.11.2`, `dist/mcp/server.js` byte-identical (#170); **15** at `0.11.2` — identical name set to `0.11.1` (#163); **15** at `0.11.1` — identical name set to `0.11.0` (#147); **15** at `0.11.0` — identical name set to `0.10.1` (`regenerate` gained a parameter, not a tool); was **14** at `0.7.0` → `0.9.0`, **13** before |

> **dm changed its registration idiom at `0.10.0` — a bare `registerTool(` grep now
> returns 2, not 15.** Per-project tools register through a `registerProjectTool(name, …)`
> wrapper; only `list-projects` still calls `server.registerTool` directly, because it is
> the one tool exempt from the `project` selector. Count
> `registerProjectTool("…"` **plus** `server.registerTool("…"` and union the names. This
> is the dm-side instance of the silent-zero rule below — the surface **grew** by one
> while the old grep appeared to show it collapsing to 2.

> **chef changed its registration idiom at `2.0.0` — a bare `reg(` grep now returns
> 1, not 38.** The 37 project-scoped tools (`list-ops` among them, having moved out
> of `opsRegistry.js` at this bump) register through `regP("…", …)`; only
> `list-projects` still calls `reg("…")` directly, because it is the one tool exempt
> from the project selector. Count `regP("…"` **plus** `reg("…"` and union the
> names. This is the **second consecutive bump** where the registration idiom
> moved: dm `0.10.1` (above) switched to `registerProjectTool(`, reporting **2**
> against a surface that had grown; chef `2.0.0` now does the mirror-image thing,
> reporting a bare `reg(` count of **1** against a surface that also grew.
> **Discover the idiom empirically each time** — grep several candidate forms and
> compare counts across versions, rather than reusing the previous bump's pattern
> — and **diff the tool-name sets, not the counts.**

**A second-order trap from this same bump: `list-ops` briefly looked
newly-added.** Diffing tool-name sets extracted with the *old* `1.2.0`-side
pattern (`reg("…"` in `server.js` only) against a `regP("…"` extraction on the
`2.0.0` side shows `list-ops` present only on the new side — not because the
tool is new, but because the `1.2.0`-side pattern never matched its
`opsRegistry.js`-era `registerTool(` call to begin with. This is rule 2 above
(a spurious hit reads as evidence) firing in the *added* direction: a name
present in one side's extraction and absent from the other's can be an
extraction artifact rather than a real delta. Confirm with a
presence-anywhere grep over the raw `dist/` of **both** packed versions before
believing any "added" entry.

**Keep the installs you will grep.** These anchors are registration-idiom counts
over `dist/mcp/server.js`, not `tools/list` totals, so they need the installed
package on disk. Run `pin-bump-check.mjs --keep` for **both** servers. At #162/#163
only the dm run was kept, and chef 2.1.0 needed a second sealed install just to
count `regP`/`reg`. Remove the kept directories afterwards; the script prints them.

**Grep `reg(` and `regP(` in `server.js`, not raw `registerTool(`.** A bare
`registerTool(` grep still barely matches chef — the dynamic `op-<name>` wrapper
is the main exception — so it undercounts badly.[^reconciliation]

> **Distrust a silent zero.** If a surface grep returns **0**, or an implausibly small
> set, the registration idiom or the file moved — it does not mean the surface shrank.
> chef `1.0.0` relocated the registry to `dist/mcp/server.js`, so a bare `dist/server.js`
> grep now finds nothing at all. Re-confirm the `reg()`-vs-`opsRegistry.js` split before
> rewriting any number here, since a `server.js`-only grep is exactly what undercounts an
> ops bump.[^reconciliation]

## Ground-truth cross-check

`genvid-holdings/burbank` is the real embedded consumer. Its `.claude/settings.json`
allow-list — entries prefixed `mcp__plugin_gvt-construct3_<server>__<tool>` — is a useful
sanity check on which tools are *actually exercised in practice*. But it is a **subset**,
covering only what that project has needed, so treat the package's own registration list
as authoritative for completeness and burbank as confirmation of real usage.[^reconciliation]

[^claude-md]: CLAUDE.md, "Release status" and "A pin-bump issue's tool/surface
table is an assertion to test".

[^adr-0007]: ADR 0007 on verifying the `resolveRootFolder` mirror by package diff
rather than by inspection.

[^adr-0009]: ADR 0009 on discharging the `resolveRootFolder` mirror check when the
dependency range actually moves.

[^reconciliation]: `docs/tool-surface-reconciliation.md` (retired; its content now lives in this page) — the C3-specific
reconciliation anchors, the read/mutate split, and the scope-rename categories.

[^adr-0013]: ADR 0013 on addressing the chef docs resource by server and `docs:///`
URI — why the pair, not the URI alone, is the addressable identity.

[^adr-0015]: ADR 0015 on discharging the mirror when the closure diff is *not*
byte-identical — the four-axis decomposition, and byte-identity demoted from the pass
condition to a fast path.

## Related

- [The audit contract](/the-audit-contract.md) — where the `resolveRootFolder` mirror lives.
- [Doc inventories and the changelog](/doc-inventories.md) — a bump's CHANGELOG obligation.
- [Deferring issues upstream](/deferring-issues-upstream.md) — chef as the authoritative tool.
- [Grounding a claim in chef's package source](/grounding-in-chef-source.md) — the design-time counterpart to this maintenance check.

# Changelog

All notable changes to the `gvt-construct3` plugin (formerly `genvid-c3`) are
documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [3.6.0] - 2026-12-03

### Changed
- **The bundled `construct3-chef` pin moves `@3.0.0` → `@3.1.0`.** The same 38
  tool names register at both versions, so `c3-explorer`'s allow-list needs no
  change. The package now ships and serves only its external documentation: a
  live `resources/list` goes 91 → 9. The `docs:///decisions/*`,
  `docs:///process/*` and `docs:///architecture/*` tiers are removed, along
  with `docs:///log`, `docs:///wiki-schema` and
  `docs:///local-verification-practice`. `docs:///index`, `docs:///readme` and
  `docs:///reference/*` stay, and `docs:///reference/mcp` is new: a reference
  page for the MCP server's tools, response shape, `txId` concurrency, project
  selection, user-defined op tools and resources. Every construct3-chef URI the
  plugin cites is under `docs:///reference/` or is `docs:///index`, so no
  plugin citation moves. Agents may notice behaviour changes:
  - `validate-recipe` and `apply-recipe` refuse an expression in a boolean
    slot or a `"true"`/`"false"` choice slot, and the string `"true"`/`"false"`
    in a boolean slot. This covers the CLI and MCP, dry-run
    and apply, and user-defined ops, in function-call arguments, custom-action
    arguments and built-in ACE parameters. A recipe or op that passed before
    can now be refused; the refusal names each slot and the usual
    replacements. Run existing recipes and ops with `--dry-run` (or
    `validate-recipe`) to find them. `c3-implementer`'s cheat-sheet now says so
    (item 17), and `construct3-guide.md`'s "Keep Boolean Slots Constant" no
    longer says that construct3-chef does not reject an expression yet; the
    3.5.0 note saying so no longer holds.
  - A native boolean written into a `"true"`/`"false"` choice, such as the
    `value` of `set-boolean-eventvar`, is stored as the string. Before, it was
    stored as a native boolean, which the C3 editor does not accept as an item
    there.
  - An `id` action or condition given `"params": {}` writes no `parameters`
    key, as the C3 editor does.
  - `sync-project` and `validate-project` report a `project.c3proj` that is
    valid JSON but fails shape validation with c3source's own explanation and
    the manifest path, not as `Could not parse … as JSON`.

  Known limitations upstream: addon ACE parameters are not checked
  (construct3-chef#394), nor are call sites that a recipe turns boolean
  without writing them (construct3-chef#396); native booleans already on disk
  in a `"true"`/`"false"` choice are not repaired (construct3-chef#395); and
  `patch-action-param` with an empty `params` still writes an empty
  `parameters` key (construct3-chef#403).

  The `minVersion` floor holds at `1.2.0`, so no consumer is pushed onto a new
  floor, but some recipes that used to be accepted are now refused. ADR 0007
  part 2 passes: the `@genvidtech/mcp-utils` range stays `^0.14.0`. Its first
  launch after the update can hit the `CONNECT_TIMEOUT` described under 3.5.0
  Added; run `/mcp` to reconnect. (#214)

## [3.5.0] - 2026-11-06

### Added
- **The first-launch `CONNECT_TIMEOUT` after a pin-changing update is now
  documented.** After an update that moves a bundled server to a new pinned
  version, that server's first launch can fail with `CONNECT_TIMEOUT`, likely
  because `npx` is still downloading the new version, and its tools are missing
  from the session. Run `/mcp` to reconnect. The README, `CONVENTIONS.md` and
  the `audit-c3-conventions` skill now say so. (#166)
- **The audit reports when your repo's own copy of a bundled MCP server
  differs from the plugin's pin.** If `@genvidtech/construct3-chef` or
  `@genvidtech/c3-domain-manager` is installed under `node_modules` (in the
  repo root, or in the `paths.c3project` directory when that is elsewhere) at
  a version other than the one `plugin.json` pins, `audit-c3-conventions` now
  prints a `local-install` info finding naming both versions. Your npm scripts
  run the local copy while the agents run the pinned server, so their output
  can disagree. The finding is advisory and never changes the exit code; the
  MCP version check still reads only the plugin's pin. (#167)
- **The C3 docs now say how the editor scopes item names.** A new
  `construct3-guide.md` section, "Item Names Are Scoped by Kind, Ignoring
  Letter Case", states that object types and families share one project-wide
  name namespace, and that a layout's identity is its JSON `"name"`, not its
  file name. A duplicate in either scope, letter case ignored, makes the
  editor's name check throw. The facts come from a read of the C3 editor
  r495-2 bundle, not from a run; that the object-class check runs during
  project load is inferred, and other editor releases were not checked.
  `layout-reference.md` links to the section, and the guide's editor-errors
  list names both error messages. (#181)
- **The C3 docs now say that a boolean slot keeps only a constant.** A new
  `construct3-guide.md` section, "Keep Boolean Slots Constant", states that
  on load the C3 editor turns any truthy value in a boolean function argument
  or boolean ACE parameter into `true`, the string `"false"` included. It
  also states that the `value` of `set-boolean-eventvar` or
  `set-boolean-instvar` is a two-item dropdown: anything other than the item
  string `"true"` or `"false"` falls back to `"true"`. The load code raises
  no error, and the next save keeps the replacement. The section lists three
  ways to pass a computed boolean instead. The facts come from a read of the
  C3 editor r495-2 bundle, not from a run. `c3-implementer` is now told to
  write a native `true`/`false` in a boolean argument or parameter, and the
  item string in a `set-boolean-*` value. construct3-chef does not reject an
  expression there yet (construct3-chef#371). (#182)

### Changed
- **`c3-explorer` is now told to keep the files it saves out of your project
  tree, and to report any it creates.** Its instructions send content it saves
  to disk (another repo's file read through `gh api`, a decoded blob, a probe's
  output) to the session scratchpad under an explicit filename, or to a fresh
  temp directory when no scratchpad was given. They also have it run
  `git status --porcelain` at the start and end of a dispatch and list every
  new project-tree path in its report, without deleting it. These are prompt
  rules, not an enforced guard. `c3-implementer` gets the same scratchpad rule
  for files it fetches but doesn't ship. A c3-explorer dispatch had left a stray
  untracked file in a consumer's repo root, where a later `git add -A` could
  commit it. (#173)
- **The bundled `construct3-chef` pin moves `@2.1.0` → `@2.2.0`.** The same 38
  tool names register at both versions, so `c3-explorer`'s allow-list needs no
  change. A live `resources/list` goes 74 → 84, purely additive (ADRs
  0054–0063), so no resource citation moves. Agents may notice behaviour
  changes:
  - A recipe dry-run (`validate-recipe`, `apply-recipe --dry-run`) runs the same
    computation as apply, so both report the same first error. `apply-recipe` no
    longer refuses a recipe that `validate-recipe` passed because of a stale
    source-layout cache.
  - `scaffold-layout` refuses when `<extractedDir>/sid-registry.txt` is missing
    and names what to run first: the `regenerate` tool over MCP, or
    `construct3-chef generate --only sid-registry` on the CLI. MCP
    `scaffold-layout` still doesn't check whether the registry is stale.
  - `scaffold-sprite` and `scaffold-layout` refuse more bad inputs before
    writing. `scaffold-sprite` refuses an empty name or one containing `:`.
    `scaffold-layout` refuses an empty name or event sheet, an output path that
    is not a named `.json` file, and a directory `--source`.
  - `scaffold-sprite` finds its `--source` objectType in any `objectTypes/`
    subfolder. It refuses a name that matches only when letter case is ignored,
    or that exists in more than one location.
  - A recipe `objectTypes` CREATE refuses inputs it used to accept: a
    re-declaration in another subfolder or in another letter case, a `name` or
    `folder` that escapes `objectTypes/`, and an empty or `null` `folder`.
  - The MCP read tools (`read-dsl`, `read-dsl-index`, `read-event-sids`,
    `read-scripts`, `resolve-anchor`, `read-layout`) refuse a `sheet` or
    `layout` argument that escapes `eventSheets/` or `layouts/`.
  - MCP `sync-project` moves the `txId` only when it wrote `project.c3proj`.
  - `validate-project` and `sync-project` treat C3's nameless timelines
    `transitions` container as always present, so an editor-saved project no
    longer reports permanent drift. `validate-project` now reports a ghost
    entry whose name also exists in another folder of the same section, and
    `sync-project` removes it (from `@3.0.0`, only with `prune: true`; see
    below).
  - The MCP recipe tools seed new SIDs from the configured `extractedDir`.
  - `generate` / `regenerate` work on a project without `scripts/`, and the
    scripts, DSL and layout-summary generators no longer delete their existing
    `extracted/` outputs when a run fails partway.
  - `validate-addons` reports a run that checked no bundled addon as "nothing
    to validate" instead of "all consistent".

  The `minVersion` floor holds at `1.2.0`, so no consumer is pushed onto a new
  floor, but some inputs listed above that used to be accepted are now refused.
  Its first launch after the update can hit the `CONNECT_TIMEOUT`
  described under Added above; run `/mcp` to reconnect. (#171)
- **The bundled `c3-domain-manager` pin moves `@0.11.2` → `@0.12.0`.** The same 15
  tool names and the same 44 resources are live at both versions. The server's
  `@genvidtech/c3source` floor moves to `^3.0.0`, whose stricter section-item
  rule means a file named exactly `.json` in `eventSheets/`, `layouts/`,
  `objectTypes/` or `families/` is no longer listed by `list-uncategorized` or
  indexed in the domain index. The inert-override report in
  `list-stale-overrides` gives an override key named `.json` an empty-stem
  reason instead of treating it as a live file, and a key whose stem ends in a backslash (possible only on POSIX) its
  own reason instead of the false "has no .json extension". The `minVersion`
  floor holds at `0.6.1`. ADR 0007 passes: `dist/adapters/locations.js` is
  byte-identical and the `@genvidtech/mcp-utils` range stays `^0.12.0`. Its
  first launch after the update can hit the `CONNECT_TIMEOUT` described under
  Added above; run `/mcp` to reconnect. (#170)
- **The bundled `construct3-chef` pin moves `@2.2.0` → `@3.0.0`, a major
  release. The change upstream labels breaking: `sync-project` withholds
  removals unless it is called with `prune: true`** (CLI `--prune`). It used to drop a
  manifest entry as soon as its file was missing from disk. It now applies
  additions only. Every removal is still reported, with ` [withheld]`
  appended, and the entry stays in `project.c3proj`. This covers every kind of
  removal: a missing file, subfolder or section directory, a missing or moved
  name-section entry, a missing folder, and a stale duplicate.
  `validate-project` runs the same default sync, so it reports drift while any
  withheld entry remains. A file moved between subfolders of one section keeps
  its SID when pruned. The syncs after `scaffold-layout` and `scaffold-sprite`
  never prune. `c3-implementer` now says when to pass `prune: true`.

  The same 38 tool names register at both versions, so `c3-explorer`'s
  allow-list needs no change, but tool inputs and outputs changed:
  - `sync-project` gains `prune`, and MCP `validate-project` gains `section`,
    the same values as the CLI's `--section`.
  - `validate-project`, `validate-addons`, `scan-addon-usage`,
    `preview-addon-metadata-sync` and `sync-addon-metadata` list an
    `outputSchema` and return `structuredContent: { clean, report }`. `clean`
    is `false` exactly where the CLI exits 1 for the same inputs
    (`validate-addons`: the CLI without `--skip-gate`). `isError` stays reserved for
    tool failure, and MCP `scan-addon-usage` now returns it for an
    unresolvable `addon` or `from`. Both agents now say to read `clean`.

  A live `resources/list` goes 84 → 91, purely additive (ADRs 0064–0070), so
  no resource citation moves. Agents may notice other behaviour changes:
  - `validate-project` and `sync-project` print two advisory sections,
    `[duplicates]` and `[links]`, which never change `clean`.
  - `sync-project` syncs the `video` file section and adds unlisted files by
    the C3 editor's own rescan rule, not one extension per section.
    `files/` no longer adds a dotfile such as `.gitkeep`, one of the names the
    editor reserves directly under `files/` (the same names in a subfolder are
    still added), or a `.js` whose `.ts` twin is listed and present; an
    unlisted `x.ts` and `x.js` pair adds both.
  - A listed file is no longer reported missing because of its extension.
  - The c3source walks no longer follow a symbolic link or junction below a
    section root, so a linked layout, event sheet or objectType there is no
    longer seen by the c3source finders, and a link loop or dangling link
    under a name-section folder no longer fails `validate-project` or
    `sync-project`. Known divergence upstream (construct3-chef#375): the
    `walkFiles` of `@genvidtech/mcp-utils` still follows links, and
    `scaffold-sprite`, MCP `search`, generator outputs and CLI paths use it,
    so one linked file can be seen by some tools and not by others. A link
    under a file-section folder is not listed in `[links]`.
  - `scaffold-layout` refuses a name that differs from its output file name,
    or that matches another layout's JSON `name` ignoring letter case. New
    objectType names follow C3's name rules: they refuse an existing family's
    name, the reserved words `self`, `true`, `false` and `system`, System
    expression names such as `Time`, and names the editor rewrites on load,
    such as `My Sprite`.
  - Windows reserved device names (`NUL`, `con.txt`, `COM1`) are refused in
    every write target.
  - MCP `scaffold-layout` detects a stale `sid-registry.txt` and bumps `txId`.
  - On the MCP server, creating an editor-local file (such as a
    `*.uistate.json`) in a watched folder no longer bumps `txId`. A source file
    created in the same subfolder still does.

  The `minVersion` floor holds at `1.2.0`, so no consumer is pushed onto a new
  floor, but some inputs listed above that used to be accepted are now refused.
  Its first launch after the update can hit the `CONNECT_TIMEOUT` described
  under Added above; run `/mcp` to reconnect. (#184)
- **The bundled `c3-domain-manager` pin moves `@0.12.0` → `@0.13.0`.** The same
  15 tool names are live at both versions. A live `resources/list` goes 44 →
  45, purely additive (ADR 0032). The server's `@genvidtech/c3source` floor
  moves to `^4.0.0`, whose walks no longer follow a symbolic link or junction
  below a section root. So a file reached only through a link in
  `eventSheets/`, `layouts/`, `objectTypes/`, `families/` or `scripts/` is no
  longer listed by `list-uncategorized` or indexed in the domain index; a
  section root that is itself a link is still followed. A dangling link below
  `scripts/` no longer makes the walk fail. The inert-override report in
  `list-stale-overrides` gives a key reached through a link below its section root a link reason
  instead of reporting it as neither stale nor inert. The `minVersion` floor
  holds at `0.6.1`. Its first launch after the update can hit the
  `CONNECT_TIMEOUT` described under Added above; run `/mcp` to reconnect.
  (#183)
- **Both bundled servers now depend on `@genvidtech/c3source` 4.x** (chef
  `^4.1.0`, dm `^4.0.0`), so they apply the same c3source rules. Both also
  move `@genvidtech/mcp-utils` (chef `^0.14.0`, dm `^0.13.0`). The audit's
  `resolveRootFolder` mirror needs no change: the function and its one non-Node
  import are byte-identical across mcp-utils 0.12.0, 0.13.0 and 0.14.0. The two pins
  move together for that reason, as they did at `@2.2.0` / `@0.12.0`, when
  both moved to c3source `^3.0.0`. (#170, #171, #183, #184)

### Fixed
- **`c3-implementer` gotcha 13 no longer names an `add-function` op**, which the
  pinned `construct3-chef` doesn't ship. It said the shorthand ignores
  `category`, and in one consumer run an implementer followed it, left `category`
  and `description` out of the recipe and patched the JSON by hand. The `function-block`
  shorthand passes both through. The gotcha now says to set them in the recipe,
  because an omitted key is written as `""`. Chef's recipe reference doesn't list
  these keys yet (construct3-chef#353). (#168)
- **The `compare-boolean-eventvar` marker in `construct3-guide.md` now says
  what the sample confirms.** The guide said `construct3-sample` held no
  `compare-boolean-eventvar` condition at any tag. `construct3-sample@v1.3.0`
  holds one, and its keys match the guide's JSON example, so the marker now
  says the base shape is confirmed. No tag checked (`v0.1.0`–`v0.4.0` and
  `v1.3.0`) has an `isInverted` key, so the inverted form stays marked
  unverified. The JSON example is unchanged. If you authored a false check
  with `"isInverted": true`, confirm it against a real editor save. (#185)
- **`c3-implementer` gotcha 3 now says the `call` shorthand keeps booleans
  native.** It said `call` params are stringified, `true` included. The pinned
  `construct3-chef` 3.0.0 writes a boolean argument as a native JSON boolean
  and turns only other values, such as numbers, into strings. This matches the
  guidance to write a native `true`/`false` in a boolean slot. construct3-chef
  2.1.0 and earlier did stringify booleans. The C3 editor build traced for
  construct3-chef#371 (r495-2, read but not run) loads the string `"false"` in
  a boolean argument as `true`, so a `false` argument that `call` wrote with
  one of those versions can load as `true`. Check any recipe applied with
  them. (#189)

## [3.4.0] - 2026-10-20

### Changed
- **The bundled `construct3-chef` pin moves `@2.0.0` → `@2.1.0`.** The same 38
  tool names register at both versions, so `c3-explorer`'s allow-list needs no
  change. A live `resources/list` goes 59 → 74, purely additive (three new wiki
  pages and ADRs 0042–0053), so no resource citation moves. Agents may notice
  behaviour changes: a refused `apply-recipe` writes nothing (only a file-system
  error during the final writes can still leave earlier files written);
  `scaffold-layout` / `scaffold-sprite` refuse to overwrite existing project files;
  a `files` entry with `"create": true` over an existing event sheet is refused;
  and the txId no longer moves on a directory event alone, on the first read of a
  long-unread file on Windows, or on the tools' own writes, so stale-token
  rejections are rarer. The `minVersion` floor holds at `1.2.0` (ADR 0018), so
  this is *not* breaking for consumers. (#162)
- **The bundled `c3-domain-manager` pin moves `@0.11.1` → `@0.11.2`.** The same 15
  tool names register at both versions. A live `resources/list` goes 42 → 44,
  purely additive (`docs:///decisions/0031-pre-connect-log-stderr-fallback`,
  `docs:///process/documentation-conventions`). Log lines emitted before the MCP
  transport connects now go to the server's stderr instead of being dropped. The
  `minVersion` floor holds at `0.6.1`. ADR 0007 part 1 passes:
  `dist/adapters/locations.js` is byte-identical. (#163)
- **The reviewed `@genvidtech/mcp-utils` baseline widens to include `0.12.0`.** Both
  bumps move the range `^0.10.0` → `^0.12.0`, which fails ADR 0007 part 2
  procedurally. The ADR 0009 escalation passes: `dist/resolveRootFolder.js` and its
  only import `mcpError.js` are byte-identical between `0.10.0` and `0.12.0`, so the
  audit's discovery-check mirror needs no logic change. Only the `Reviewed baseline`
  comment in `audit.mjs` moves. (#162, #163)

## [3.3.1] - 2026-10-13

### Changed
- **The `@genvidtech/audit-core` pin moves `0.3.0` → `0.4.0` (#160).** A component
  file with no frontmatter block now fails the audit. audit-core 0.4.0 reports it as
  malformed with code `NO_FRONTMATTER` (GenvidTechnologies/audit-core#23); 0.3.0
  returned it with no error flag, so it gave zero findings and its expectations
  silently disappeared. That covers no `---` fence, an empty file, a BOM or blank line
  before the fence, an unclosed fence, and adjacent fences with nothing between them.
  The walk also follows symlinked skill directories, junctions and symlinked agent
  files, and reports a path it can't `stat` instead of skipping it
  (audit-core#19). A `skills/` or `agents/` tree that can't be read is reported
  against the tree itself. A file expectation whose path exists but can't be checked,
  or is the wrong kind, now says so (`could not be checked (<code>)`,
  `expected a file, found a directory`) instead of `not found`. The dependency stays
  `yaml ^2.9.0`. Every shipped component has frontmatter, and the audit output at the
  repo root is byte-identical before and after the bump.

### Fixed
- **`audit-c3-conventions` reports a malformed `metadata.expects` as an error
  instead of skipping it or crashing.** These declarations used to give zero
  findings: an `expects` (or `metadata`) that is not a mapping, and an unknown key
  such as `filez`. A key that is not a list (`files: abc`), an entry missing its
  `path`, or a non-string config `in` or mcp `minVersion` made the audit throw and
  exit 2, without naming the component.
  `config`/`tools`/`mcp` entries missing their required field gave findings with an
  `undefined` or `null` target. Each case is now one error finding naming the
  component file and the offending path, such as `metadata.expects.files[0]`. The
  component's well-formed entries are still evaluated. This affects only a plugin
  whose own frontmatter is malformed; every shipped component is well-formed, so a
  consuming repo's audit output is unchanged. The audit-core walk gaps from the same
  review were fixed upstream (GenvidTechnologies/audit-core#19) and arrive with the
  0.4.0 pin above. (#156)
- **`audit-c3-conventions` reports a misplaced or misspelled `expects` block as an
  error.** The audit reads expectations only from `metadata.expects`, so a block
  written anywhere else used to give zero findings and the component silently
  declared nothing. Now one error names the key for a top-level `expects`, and for a
  top-level or `metadata` key that is a near-miss of `expects`: case-insensitive,
  within edit distance 2 (`expect`, `Expects`, `expcts`) or starting with `expect`
  (`expectations`). Other `metadata` keys, such as `pillar`, are still allowed. A
  well-formed `metadata.expects` beside a near-miss is still evaluated. Every shipped
  component is well-formed, so a consuming repo's audit output is unchanged. See
  ADR 0025. (#157)

## [3.3.0] - 2026-10-13

### Changed
- **The bundled `c3-domain-manager` pin moves `@0.11.0` → `@0.11.1`.** No code
  under `dist/` changed: the packed `dist/` trees are identical (`diff -rq` exit
  0), and the same 15 tool names register at both versions, so `c3-explorer`'s
  allow-list needs no change. A live `resources/list` goes 41 → 42, purely
  additive (`docs:///reference/key-dependencies`, the server's dependency
  adoption history), so no resource citation moves. In `package.json` the `bin`
  entry changes from `./dist/cli.js` to `dist/cli.js`, which names the same file,
  so the `npx -y … server` launch is unchanged. The `minVersion` floor holds at `0.6.1`,
  so this is *not* breaking for consumers. The ADR 0007 mirror check passes
  cleanly: `dist/adapters/locations.js` is byte-identical, and
  `@genvidtech/mcp-utils` stays at `^0.10.0`, whose newest published version
  (`0.10.0`) is already in the reviewed baseline. (#147)
- **The `@genvidtech/audit-core` pin moves `0.2.1` → `0.3.0` (#152).** audit-core
  now parses frontmatter with the `yaml` package (YAML 1.2) instead of a hand-written
  subset parser (GenvidTechnologies/audit-core#4). It also hands back unreadable
  components instead of rejecting (audit-core#5). Its dependency stays `yaml ^2.9.0`.
  `audit-c3-conventions` now reports a component whose file can't be read, or whose
  frontmatter is malformed, as an **error** finding naming the file and the parser's
  `code: message`, and the audit exits 1. Under 0.2.1, an unreadable component
  crashed the whole audit, and malformed frontmatter was partly parsed. With 0.3.0
  but without this change, both kinds would have been skipped, and their
  `metadata.expects` would have silently disappeared from the report. One other
  parse change: `''` inside a single-quoted scalar now unescapes to `'`, where 0.2.1
  kept both quotes. No shipped frontmatter uses it. At the repo root the audit output
  is byte-identical before and after the bump.

### Fixed
- **`create-c3-op`'s `mcp` reason is no longer cut off at `(construct3-chef` (#151).**
  The reason was an unquoted YAML scalar containing ` #89`. A conforming parser reads
  ` #` as the start of a comment, so audit-core 0.3.0 would have dropped the rest of
  the reason. The value is now double-quoted. It parses to the same full string under
  0.2.1 and 0.3.0.

## [3.2.0] - 2026-10-05

### Added
- **`c3-implementer` treats positional renumbering as expected regeneration drift
  (#144).** Generated script names (`<Sheet>_Event<N>_Act<M>`) are positional.
  Inserting or removing an action renames later script actions in its block.
  Inserting or removing a counting event renumbers `Event<N>` for every later
  event in the sheet. The project-wide SID registry's location rows shift with
  them. A new subsection of "Finalizing regeneration" says this drift is caused
  by the change and is committed with it, never reverted. It links the counting
  rule as the `construct3-chef` server's `docs:///reference/generators` resource
  rather than restating it. "Before staging" now sorts `extracted/` drift into
  three classes (your change, positional renumbering, version-skew noise), and
  only the third is reverted. After an insert, the agent searches for each old
  generated name to confirm nothing still references it.
- **`c3-implementer` has a hand-back report (#144).** It lists what changed,
  every renamed generated identifier as old → new with the count of shifted
  SID-registry rows, any remaining references to old names, and any reverted
  noise. Recipe Workflow gains step 9, which points to it.
- **`CONVENTIONS.md` recommends how to word a regeneration-delta acceptance
  criterion (#144)** so that it allows positional renumbering and still checks
  it, with a template to paste into the consuming repo's `CLAUDE.md` or wiki.
  Planners read the consuming repo, not this plugin.

### Changed
- **`c3-implementer` gotcha #16 no longer names chef's internal `buildSidIndex`
  (#145).** It now describes the duplicate-SID failure in terms of what the agent
  observes, and mints the replacement SID with `generate-sids`. Behaviour is
  unchanged. ADR 0024 records the rule: agent bodies may name chef's MCP tools,
  never chef's functions, modules or source paths.

### Fixed
- **`c3-explorer` claimed DSL cross-references are "stable across edits"
  (#144).** They are positional: a generated script name, a DSL line number and a
  JSON path all change when an earlier event or action is inserted or removed.
  The explorer now gives each location's SID as the durable anchor, labels
  cross-references as positional, and warns when a finding is about to become a
  scope criterion. Both agents' `resolve-anchor` descriptions also called its
  output "stable"; they now say only the SID survives edits. **If a plan, report
  or criterion anchors on a `<Sheet>_Event<N>_Act<M>` name or a JSON path,
  re-anchor it on the SID.**
- **`c3-implementer` gotcha #14 told the agent to call `generateUniqueSid()` from
  `c3/sidUtils.js`, which chef no longer has (#145).** It now points to the
  `generate-sids` tool. Its precision, one-`sid`, and `sceneGraphData`-by-`uid`
  guidance is unchanged. #69 removed the same instruction from `docs/c3` but
  missed this agent body.

## [3.1.1] - 2026-09-30

### Fixed
- **`audit-c3-conventions` no longer prints a `DEP0190` deprecation warning on
  Windows, and its MCP probe can no longer be tricked by a malformed spec (#142).**
  On Windows, `probeMcpPackage` passed `npx` an args array together with
  `shell: true`. `npx` is `npx.cmd` there and needs a shell. Node 24 deprecates the
  combination because the arguments are joined into the `cmd.exe` line unescaped.
  So a spec carrying `& echo X` made an unreachable package read as reachable
  (status 0). The probe now rejects any spec that isn't `@scope/name@x.y.z` before
  it creates the probe directory, and it reports the rejection as the usual
  `not reachable via npx` finding. On Windows it passes `npx` one command string
  with no args array. On other platforms it passes an args array with no shell.
  Verdicts for the pinned specs don't change. ADR 0023 records the decision.
- **Dev workspace:** the `npm` fallback in `scripts/audit-diff.mjs` and
  `scripts/mcp-surface.mjs` had the same args-array-plus-shell pairing
  (`DEP0190`). Both now use the shared `scripts/lib/npm-invocation.mjs`, which
  allow-lists each argument before building a single `npm.cmd` command string on
  Windows (#142).

## [3.1.0] - 2026-09-28

### Added
- **The plugin subtree now carries a `package.json` and a committed
  `package-lock.json`.** Two new files — `plugin/package.json` and
  `plugin/package-lock.json` — so a host can perform a lockfile-gated dependency
  install. The manifest is `private`, declares `type: "module"`, and carries **no
  `version`** field: the plugin's version remains solely in
  `.claude-plugin/plugin.json`, so there is no second version string to drift.
  `dependencies` is **empty**, which means **consumers receive two files and zero
  bytes of third-party code**, and no `node_modules/` is created on install.
  Nothing about installing or using the plugin changes. This is the prerequisite
  for #95 (adopting the shared audit core): the manifest and lockfile must exist
  and be enforced *before* anything can be pinned in them, because a missing
  lockfile makes the install silently skip with nothing reporting it. (#119)
  *Superseded within this release:* #95 (under **Changed**) adds the first
  dependency, so consumers now receive third-party code and a `node_modules/`.

### Fixed
- **`audit-c3-conventions` no longer fails a repo because of what the repo has
  installed.** The MCP check now takes the server version from the plugin's own
  `plugin.json` pin (the server the agents actually talk to) instead of walking the
  consuming repo's `node_modules`. A repo carrying `@genvidtech/construct3-chef` as an
  older devDependency previously got four `construct3-chef is 0.11.2, needs >= 1.2.0`
  errors although the plugin launches `2.0.0`; it now audits green, and installing or
  removing the devDependency no longer changes the verdict. A pin that is genuinely
  below a floor still fails, naming the pin. (#124)
- **The MCP reachability probe no longer reports a healthy package as unreachable.**
  It now runs the exact pinned spec (`npx -y <package>@<pin> --version`, not the bare
  package, which resolved `latest`) from a fresh temporary directory holding an empty
  `package.json`. Run from a repo that publishes one of the bundled servers, npx
  previously treated the package as locally provided and failed to run it, producing a
  required `not reachable via npx` error. An unfetchable package still fails. The
  `SKILL.md` remediation that suggested adding a devDependency "to pin it locally" is
  removed, since a local copy no longer affects the check. (#126)
- Decision and measurements recorded in ADR 0021.

### Changed
- **`audit-c3-conventions` now runs on the shared `@genvidtech/audit-core`
  library.** The plugin's first runtime dependency is pinned exactly at `0.2.1` in
  `plugin/package.json` (adopted at `0.2.0`, bumped within this release; 0.2.1's
  shipped code differs only in a type-declaration comment and its `VERSION`
  constant, #139). It brings `yaml` as its only dependency of its own. Claude
  Code installs both into the plugin cache when it installs or updates the plugin;
  consumers run no command. From audit-core the audit takes component discovery,
  the frontmatter parser, dotted-key resolution, the existence probes and the
  `file`/`config`/`tool` evaluators, replacing the hand-copied versions. Path
  resolution, the ` (project root: …)` target suffix, the C3-specific checks, the
  `mcp` evaluator and the report stay local. The report reads the same: it was
  byte-identical on four fixture projects. Two visible differences:
  - Every `expects`-derived finding now carries a `required` boolean.
  - If the dependency cannot be imported, for example when running from a git
    checkout without `npm ci --prefix plugin`, the audit exits **2** with a message
    naming the package and the fix, not a module-resolution stack trace.

  The parser now also accepts block scalars (`|` / `>`) in frontmatter. **The plugin
  version must be bumped at release** because the shipped subtree gains a
  dependency. See ADR 0022. (#95)
- **The bundled `c3-domain-manager` pin moves `@0.10.1` → `@0.11.0`**, picking up
  its opt-in classification-coverage gate: `regenerate` accepts an optional
  `maxUnclassified` and returns an error result when more files than that are
  unclassified (the index is regenerated either way). `c3-implementer` now
  documents the parameter. The tool surface is unchanged — the same 15 tool names
  at both versions, verified against the packed tarballs — so `c3-explorer`'s
  allow-list needs no change. A live `resources/list` goes 40 → 41, purely
  additive (`docs:///decisions/0030-classification-coverage-gate`), so no resource
  citation moves. The `minVersion` floor holds at `0.6.1`: nothing here requires
  0.11.0, so this is *not* breaking for consumers. The ADR 0007 mirror check passes
  cleanly — `dist/adapters/locations.js` is byte-identical and `@genvidtech/mcp-utils`
  stays at `^0.10.0`, already in the reviewed baseline. (#130)

## [3.0.0] - 2026-09-19

### Added
- **`audit-c3-conventions` now has direct unit tests for its two shared
  helpers.** `scripts/lib/frontmatter.mjs` and `scripts/lib/config-resolve.mjs`
  are byte-identical copies of `gvt-dev`'s, and `gvt-dev`'s two test files for
  them are now mirrored here verbatim, plus a sibling
  `frontmatter-branches.test.mjs` for locally-authored branch cases. The mirrors
  are kept `sha256`-identical to upstream rather than appended to, so each stays
  diffable against its original — see ADR 0014. Suite goes 175 → 197 tests;
  `config-resolve.mjs` reaches 100% line and branch coverage, `frontmatter.mjs`
  97.83% / 90.91%. Test-only; no runtime behaviour changes. (#96)
- **The agents now read a consuming repo's LLM-wiki.** If the repo's
  `.gvt-agent.json` declares a `wiki` block (`wikiDir` / `rawDir`, as written by
  `/gvt-dev:maintain-wiki`), `c3-explorer` and `c3-implementer` look there for
  project-specific facts in addition to `CLAUDE.md` — reading `<wikiDir>/index.md`
  first and opening only the page whose `description` matches, and treating
  `<rawDir>/` as provenance-only. Neither agent ever writes to either directory.
  `audit-c3-conventions` reports the block at **`info`** severity when absent
  (a discoverability note; it does not affect the exit code). Entirely optional —
  `CLAUDE.md` remains the default home for project facts. See
  `CONVENTIONS.md` → "If your repo keeps an LLM-wiki".
- **`docs/c3/` is now an OKF v0.2 bundle.** Every doc opens with `type` / `title` /
  `description` / `tags` frontmatter, and the five docs swept in #63 additionally
  carry a machine-readable `sources` entry citing `construct3-sample@v0.4.0`. This
  makes the platform reference routable by the same wiki tooling a consumer uses on
  its own pages. **The prose content of the docs is unchanged.**

### Changed
- **The bundled `construct3-chef` pin moves `@1.2.0` → `@2.0.0`.** The MCP tool
  surface goes 37 → 38 — one addition, `list-projects` (`READ_ONLY`) — nothing
  removed or renamed. **`c3-explorer`'s hard `tools:` allow-list gains
  `mcp__construct3-chef__list-projects`** (25 → 26 entries); without it the new
  tool would be *uncallable* by that agent, a functional change rather than a
  doc one. The `docs:///` resource surface grows 51 → 59, purely additive —
  nothing repathed, so no citation needs updating. **`txId` is now a composite
  `<projectId>:<counter>` on both bundled servers**, not just
  `c3-domain-manager`; `c3-implementer`'s optimistic-concurrency guidance is
  unified into one top-level section stating the shared shape once, and the
  earlier claim that chef's `txId` was unaffected by the composite form is
  removed — it was wrong. `docs/c3/toolchain-config.md` now documents chef's
  opt-in `--discover-projects` multi-root mode (one server process, N roots
  fixed at launch, no fan-out); this plugin's own launch stays single-root.
  `validate-addons` gained a `--skip-gate <families>` CLI flag that exempts
  named families from the exit code without suppressing their findings, plus a
  per-family summary line. **The version floor is deliberately held at
  `1.2.0`** — chef 2.0.0 is purely additive, so nothing a skill depends on
  broke — see the decision record "Hold the Version Floor Through a
  Purely-Additive Major Upstream Bump". (#120)
- **The bundled `c3-domain-manager` pin moves `@0.9.0` → `@0.10.1`**, spanning two
  upstream releases (0.10.0 never got a follow-up issue). **`c3-explorer`'s hard
  `tools:` allow-list gains `mcp__c3-domain-manager__list-projects`** (40 → 41
  entries) — without it the new tool would be *uncallable* by that agent, a
  functional regression rather than a doc gap. The tool surface goes 14 → 15 with
  nothing renamed or removed, verified against the packed tarball rather than the
  issue's table. `list-projects` is `READ_ONLY` and is the one tool exempt from the
  new optional `project` selector the other 14 gained; single-project consumers —
  which is what this plugin configures — need no call-site change. Five
  version-bearing sites were swept, including `docs/c3/toolchain-config.md`, which
  is neither the manifest nor an agent doc. **The `c3-domain-manager` version floor
  is deliberately held at `0.6.1`:** the change is additive and nothing the plugin
  calls requires 0.10.1, so this is *not* breaking for consumers. (#107)
- **Two corrections to #107's own surface claims, both found by verification.** The
  issue stated the `docs:///` resource surface was unchanged; a live `resources/list`
  probe returned **40** against 0.9.0's **37**. The three are pure *additions* — no
  URI was renamed or removed — so the conclusion that no citation reconciliation is
  owed still holds, but by measurement rather than by assertion. Separately, dm
  0.10.0 moved its registration idiom to `registerProjectTool(…)`, so the documented
  `registerTool(` grep now returns **2** against a surface that grew to 15. Both are
  recorded in `wiki/pin-bump-verification.md`. (#107)
- **BREAKING — the plugin now requires `construct3-chef` ≥ `1.2.0`** (was `≥ 1.0.0`),
  and all four skills raise their declared `minVersion` to match
  (`audit-c3-conventions`, `author-navigation-patterns`, `build-reference`,
  `create-c3-op`). `audit-c3-conventions` **fails** against an older chef rather than
  warning. The floor moves because the plugin now cites chef's documentation resource
  by its path-shaped `docs:///` names, which exist only from `1.2.0`; below that they
  fail with `McpError(InvalidParams)` instead of resolving. If you pin chef yourself,
  bump it before taking this release.
- **Pinned MCP servers bumped: `construct3-chef` `1.1.0` → `1.2.0`, and
  `c3-domain-manager` `0.8.0` → `0.9.0`.** Neither release adds, removes, or renames a
  single MCP **tool** — verified by packing both versions of each server — so
  `c3-explorer`'s `tools:` allow-list is unchanged. What moved is each server's
  `docs:///` **resource** surface: both retired a flat `docs/` tier into a recursive
  `wiki/` bundle, so every served document is now addressed by its real relative path
  rather than a bare stem.
- **The plugin's citations of chef's documentation resource were malformed and are now
  corrected** (#86). Every reference was written as `construct3-chef://docs`, which
  transposes the server name and the URI scheme and **has never resolved** — 28
  occurrences across 13 shipped files and the dev workspace. They now name the pair:
  the `construct3-chef` server plus a `docs:///<path>` URI (for example
  `docs:///reference/recipe-reference`). **If you copied `construct3-chef://docs` into
  your own agents, skills, or docs, grep for that exact string — it does not work
  there either.** The two agents differ deliberately: `c3-implementer` is told to read
  the resource with `ReadMcpResourceTool`, while `c3-explorer` — whose hard `tools:`
  allow-list contains no MCP-resource tool — is told the resource is out of its reach
  and to hand the question to its orchestrator, rather than being handed an
  instruction it cannot execute. Recorded as ADR 0013, which amends ADR 0010's link
  form while leaving its capability-not-symbol rule intact.
- **`c3-domain-manager`'s schema doc is cited the same way** — `domain-architecture.md`
  becomes the `c3-domain-manager` server's `docs:///reference/domain-architecture`
  resource. Both bundled servers register the `docs` scheme, so every citation names
  its server; a bare `docs:///…` URI would not say which server it addresses.
- **`docs/c3/README.md` is now `docs/c3/index.md`** — the file is unchanged apart
  from the rename and the fixes below; it remains both the bundle index and the doc
  table. If you deep-link `docs/c3/README.md` from your own docs, repoint it.
  Links to the individual docs (`docs/c3/construct3-guide.md#anchor` and siblings)
  are **unaffected** — no doc was moved, and no heading anchor changed.

### Fixed
- **`scripts/audit.mjs`'s header comment stated MCP version floors that its own
  frontmatter contradicts** (#97). The comment claimed `construct3-chef >= 0.4.0` and
  `c3-domain-manager >= 0.1.1`, while `SKILL.md`'s `metadata.expects.mcp[].minVersion`
  declares `1.2.0` and `0.6.1`. Documentation-only — the script reads each floor from
  the frontmatter at run time (`entry.minVersion`, enforced via `semverGte`) and
  enforces the correct values, so the audit stayed green throughout and is
  structurally unable to detect a wrong comment. Rather than reset the numbers — they
  had already gone stale across **two** pin bumps by the same mechanism — the comment
  now names `metadata.expects.mcp` as the source of truth and states no version of its
  own, closing the drift surface rather than resetting it (ADR 0002). Two further
  defects in the same block were corrected alongside it: the MCP probe was listed as a
  *peer* of the `expects` walk when `evaluateMcp` in fact dispatches *inside* it, and
  the `1b.` discovery-ambiguity / `1c.` root-divergence checks were missing from the
  "Checks:" list altogether despite being one of the two deliberate baked-in exceptions
  (ADR 0006). **No floor moved and no runtime behaviour changed** — in particular
  `c3-domain-manager`'s floor stays deliberately below its pin, so this is not a
  breaking change for consumers.
- **The C3 platform reference stated one production project's house conventions as Construct 3
  rules, and named that project's sheets, layouts and helpers** (#70) — the last of the
  four-issue de-Burbanking family (#69, #72, #76). In
  `docs/c3/event-sheet-architecture.md`, the sections *"Layout Event Sheets vs Included Event
  Sheets"*, *"Per-Layout Event Sheet Pattern"* and *"Event Sheet Hierarchy"* prescribed one
  studio's include conventions in platform voice ("should", "never", "the preferred pattern")
  and named `CommonEvents`, `MainMenuEvents`, `HeroSelectionEvents`, `HeroSelectLayoutEvents`,
  `BattleLayout`, `HeroSelectLayout` and `startGameRequest()` / `callCloudScript`;
  `docs/c3/typescript-integration.md` told readers to *"always import from index files (e.g.,
  `common/public/index.js`)"* — a module layout that exists in no generic C3 project — and
  used `Functions.canAffordGame` and a `CloudScript` backend as its worked examples.
  **One of these was not merely house-specific, it was wrong:** the doc claimed that
  including a shared utilities sheet first "ensures common functions ... are available
  everywhere", which the same page contradicted fifteen lines later. C3 functions are global
  regardless of the include tree; what an include controls is whether that sheet's
  **triggers** are installed for the layout.
  **What it is now:** every platform mechanic in those sections is kept, and stated once
  instead of up to four times — one layout event sheet per layout (the `"eventSheet"`
  field), an included sheet's `on-start-of-layout` / `on-end-of-layout` firing for every layout
  whose include chain reaches it, statics surviving layout changes, triggers firing in
  include order, dispatched actions, action ordering within a block, and
  `wait-for-previous-actions` suspending the block rather than the tick. The house rules, the
  migration advice and the "5+ layouts" threshold are gone.
  **Structural note:** `## Per-Layout Event Sheet Pattern` is replaced by
  `## Trigger Installation and Execution Order`, and `## Event Sheet Hierarchy` — which
  contained no fact not already stated earlier in the same file — is removed. **The anchors
  `#per-layout-event-sheet-pattern` and `#event-sheet-hierarchy` no longer resolve**; update
  any external link into them. Nothing in `## Event Sheet JSON Structure` changed.
  **What to re-check:** if you ordered a layout event sheet's includes to put a shared
  utilities sheet first *so that its functions would be callable*, that was never what the
  include did — check instead which of that sheet's **triggers** your layout depends on. And
  grep your own project for `CommonEvents`, `HeroSelectionEvents`, `startGameRequest`,
  `callCloudScript`, `Functions.canAffordGame` and `common/public/index.js`: those are names
  from the project this reference was adapted from, and they exist only if you defined them.
- **The C3 platform reference told you to call two construct3-chef functions that
  no longer exist.** `docs/c3/construct3-guide.md` directed readers to
  `generateUniqueSid()` from `c3/sidUtils.js`, and to initialise a SID registry via
  `initSidContext(path)`. Both were **removed from chef** when the SID singleton was
  retired; the current entry point is `mintUniqueSid(usedSids)` in
  `src/c3/sidUtils.ts`, and the cited `.js` path was wrong as well. **If you wrote
  scaffolding against either name, it never resolved** — re-check any SID-minting
  code you based on that passage, and see `construct3-chef://docs` for the current
  API. The platform half of the passage was correct and is unchanged: SIDs must fit
  `Number.MAX_SAFE_INTEGER`, C3 refuses the layout with `Error: invalid SID`
  otherwise, and existing project SIDs sit in `[1e14, 1e15)`.
- **construct3-chef tooling facts removed from the C3 platform reference** (#69).
  `docs/c3` no longer restates chef's CLI commands (`generate`, `sync-project`,
  `scaffold-layout`, `navigation-graph`) or its MCP tools (`read-event-sids`,
  `read-dsl-index`, `list-global-layers`); each now links to
  `construct3-chef://docs`, which owns them. Nothing about C3 itself was removed —
  the global-layer `"global"` / `"overriden"` semantics, the template/replica rules
  and the SID range constraint all stay. Per ADR 0010, these docs now refer to the
  toolchain by *capability* and never by symbol name, so this class of rot cannot
  recur. The `global-layers.txt` report format and the `list-global-layers` tool
  were undocumented on chef's side too, and are filed as
  [chef#196](https://github.com/GenvidTechnologies/construct3-chef/issues/196).
- **Four dead links in the C3 platform reference index.** `docs/c3/README.md`
  pointed at `../recipe-reference.md`, `../generators.md`, `../cli.md`, and
  `../mcp-architecture.md` — paths inherited from the founding import out of
  construct3-chef, which have never existed in this plugin, so all four 404'd for
  every consumer since the reference first shipped. They now point at
  `construct3-chef://docs`, the actual home of the tooling reference. If you
  followed one of those links and concluded the tooling docs were missing, they
  were simply never here — see `construct3-chef://docs`.
- **Bumped both pinned MCP servers** — `construct3-chef` `1.0.0` → **`1.1.0`** (#73)
  and `c3-domain-manager` `0.7.0` → **`0.8.0`** (#74). Shipped together: both adopt
  the same upstream generation (`@genvidtech/c3source ^2.0.0`, `@genvidtech/mcp-utils
  ^0.7.0`), and running mismatched c3source majors against one `extracted/` tree is
  the coupling `docs/c3/toolchain-config.md` warns about. `minVersion` floors are
  unchanged — this is a pin bump, not a floor bump.
- **`list-layouts` now returns only `.json` files.** As of chef `1.1.0`, stray
  non-`.json` files under `layouts/` are no longer listed (fallout of c3source
  2.0.0's `.json` item policy). A file's absence from the output is therefore not
  evidence it is missing from disk. Noted in `c3-explorer`.
- **The C3 platform reference recommended a modal-input helper and a feature-flag
  getter that don't exist in Construct 3** (#76). `docs/c3/construct3-guide.md`
  told readers, at three sites, to call `toggleInteractiveLayers` to disable UI
  input under a modal, and named `Functions.GetFeatureFlagAsString(key, fallback)`
  as how flag values "are typically fetched" — both are project-specific helpers
  belonging to the production project this reference was originally adapted from,
  not C3 APIs. The `toggleInteractiveLayers` recommendation also linked to
  `layout-reference.md#modal-layer-management-toggleinteractivelayers`; git history
  confirms no revision of `layout-reference.md` has ever contained that heading —
  the link shipped broken in the founding import and was never valid, so it was
  **deleted rather than repaired** (no replacement section exists to point at; see
  `docs/decisions/0011-a-docs-provenance-note-is-part-of-the-move-cost.md`). Both
  passages now state the platform mechanism directly: use
  `System.set-layer-interactive(interactive=false)` on the layers beneath a modal,
  not `System.set-group-active(state=deactivated)`, which stops every event in the
  group including signal and timer handlers; and a neutral
  `Functions.GetFlagAsString(key, fallback)` placeholder, with the doc now saying
  plainly that C3 exposes no feature-flag primitive so the function must be
  project-defined. The platform half of each passage is unchanged — notably that
  layer re-enable must be deferred by at least one tick past the modal close, or
  the same physical tap passes through to the layer beneath. **If you wrote
  event-sheet logic or tooling calling `toggleInteractiveLayers` or
  `Functions.GetFeatureFlagAsString` on the strength of this reference, it was
  calling something that only exists if your own project defines it** — grep for
  both names. Separately, the guide's `## 7. C3 Conventions` section is renamed to
  `## 7. Platform Gotchas and Field Knowledge`, since a "Conventions" section in a
  platform reference invited readers to treat one project's house rules as C3
  rules; house-rule content was removed and every platform behaviour in it was
  kept. The section number is unchanged, but **the old anchor
  `#7-c3-conventions` no longer resolves** — update any external link into it.

### Added
- **`preview-addon-metadata-sync`** (chef `1.1.0`, `READ_ONLY`) added to
  `c3-explorer`'s `tools:` allow-list and tool inventory — a dry-run report of
  `version`/`author` drift between bundled `.c3addon` packages and
  `project.c3proj`'s `usedAddons` entries. Because that allow-list is a hard
  capability gate, this is a functional addition, not a doc update.
- **`sync-addon-metadata`** (chef `1.1.0`, `MUTATE`) documented in
  `c3-implementer` — only `direction: manifest-from-package` writes; the opposite
  direction is a read-only report. Documentation only: that agent has no `tools:`
  allow-list.

### Fixed
- **DSL-renderer behaviour is no longer stated as C3 platform behaviour** (#72) in
  `docs/c3/construct3-guide.md` and `docs/c3/event-sheet-architecture.md`. Five
  clauses described what an extraction/rendering tool does with event-sheet JSON as
  though it were what Construct 3 itself does. The worst used a *tool* implementation
  detail as the evidence for a *platform* scoping claim — variables being visible
  throughout their scope was attributed to an extractor pre-collecting them — leaving
  a reader unable to tell which was the platform rule. Two clauses named
  **`extract-scripts`, a tool that does not exist**: verified against the pinned
  `@genvidtech/construct3-chef@1.1.0` (`npm pack` + whole-tree grep, exit 1, with a
  `read-scripts` control at exit 0); the only registered `extract-*` MCP tool is
  `extract-template`. With no correct owner to point at, the clauses were **deleted
  rather than re-attributed**; the renderer behaviours are recorded upstream as
  [`c3source#81`](https://github.com/GenvidTechnologies/c3source/issues/81). Platform
  halves are preserved throughout — the `"language": "typescript"` requirement and its
  runtime consequence, and the visibility-vs-initializer-order rule. **No new ADR 0008
  `unverified` callout accompanies the last of these, deliberately**: it sits in
  `## 5. C3 Runtime Behavior`, which ADR 0008 §1 puts outside marker scope and the
  doc's own provenance note already covers by name — a marker there would have implied
  the rest of §5 was sample-verified. That corrects an acceptance criterion on #72
  itself, which had asked for one.
- **`"o"` is not a per-instance override flag** (#63) in `docs/c3/layout-reference.md`.
  It was documented as enabling per-instance property overrides on template children,
  with advice to set `"o": true` for runtime property changes. No such mechanism
  exists. `"o"` is two unrelated short keys: `transformOpacity` within
  `sceneGraphData.flags` (which maps 1:1 onto the SDK's `SceneGraphHierarchyOpts`),
  and a template-sync flag in the separate `template.components[world-instance]`
  namespace. **If you set `"o": true` expecting per-instance overrides, that edit did
  something else.**
- **Overridden layers do not have their content cleared** (#63) in
  `docs/c3/layout-reference.md`. The doc claimed a shadowed layer's `instances` "MUST
  be empty", that instances "are cleared" when a layer becomes overridden, and offered
  `git show` recovery for the supposed loss. All wrong, and wrong in the dangerous
  direction. `overriden` is **passive** — it marks the layer *being* shadowed by a
  same-named global layer elsewhere, joined by name — and that layer carries
  `"global": false`, keeps its own `sid`, and **retains its instances**, which are
  ignored at runtime and restored if the layer reverts to non-global. **Tooling that
  "repaired" shadowed layers by emptying them was destroying live data.**
- **`instanceFolderItem` and `scene-graphs-folder-root` do not exist** (#63) in
  `docs/c3/construct3-guide.md` and, more seriously, in the `c3-implementer` agent,
  which instructed it to replace an instance's SID in all three places. Neither key
  exists in C3 project JSON at any version. An instance has exactly one `sid`;
  `sceneGraphData` references relatives by `uid`, never by SID.
- **The `subLayers` "casing mismatch" was never a C3 fact** (#63) in
  `docs/c3/layout-reference.md`. C3 uses camelCase `subLayers` in JSON *and*
  camelCase `subLayers()` / `allSubLayers()` in the SDK — both methods. No lowercase
  `sublayers` form exists anywhere in C3; the mismatch described a consumer tool's own
  interface. The confirmed half (camelCase JSON key, positional sublayer membership)
  is preserved.
- **The `project.c3proj` registration rule listed directory names, not keys** (#63) in
  `docs/c3/construct3-guide.md`. Registration is by kind under *singular*
  `rootFileFolders` keys (`script`, `icon`, …), `models3d` and `video` were missing
  entirely, and the blanket "all files under these directories" rule has a live
  counterexample — `tilemapBrushes/` and `addons/` carry no manifest entry at all.
- **`importsForEvents.ts` imports rather than re-exports** (#63) in
  `docs/c3/typescript-integration.md`.

### Changed
- **Raised the baseline `construct3-chef` contract floor `0.11.2` → `1.0.0`** (#32),
  in `audit-c3-conventions`' `metadata.expects.mcp` and the `CONVENTIONS.md` contract
  table. Consuming repos on a chef older than `1.0.0` now fail the audit with an
  error. The floor moves here rather than with the pin bump (#61) because the pin
  alone required nothing new functionally — the `validate-addons` guidance added
  below does. The `c3-domain-manager` floor stays at `0.6.1`.
- **Bumped the pinned `construct3-chef` MCP server `0.11.2` → `1.0.0`** (#61) and
  the pinned `c3-domain-manager` MCP server `0.6.2` → `0.7.0` (#60), in
  `plugin.json` `mcpServers` plus the version prose in both agents and
  `plugin/docs/c3/toolchain-config.md`.

### Added
- **Verification provenance for the whole C3 platform reference** (#63). Each
  `docs/c3/` doc swept in this pass now carries a provenance note naming the ground
  truth (`construct3-sample@v0.4.0`, cross-checked against `v0.1.0`–`v0.3.0`), plus
  per-section *unverified* callouts in three forms — construct absent from the sample,
  key present but empty, and not observable from an on-disk project. The note states
  the invariant that makes a marker's **absence** meaningful: an unmarked section was
  confirmed against the sample or corrected to match it. `grep -rn construct3-sample
  plugin/docs/c3/` returns the complete inventory.
- **Completed JSON examples that previously omitted mandatory keys** (#63). Event-sheet
  blocks, conditions and actions now show their mandatory 15-digit `sid` (one example
  carried `"sid": 123`, which the SID range constraint forbids); a parameter-less
  condition now shows `parameters` omitted entirely rather than `{}`; the `variable`
  and `group` shapes are complete, including that a group's label key is `title` (not
  `name`) and that `initialValue` is a string even for numeric variables. The template
  block gains its five missing keys, its fifth `world-instance` component id, and the
  `templateName` / `sourceTemplateName` master-vs-replica swap. `instanceVariables` is
  documented as an array on a declaration but a map on an instance.
- **A consuming-repo recommendation to run chef's `validate-addons`** (#32) in
  `CONVENTIONS.md`. It is a CLI subcommand of the already-pinned package (no extra
  dependency), read-only, and exits non-zero on findings, so it chains with `&&`
  into `commands.validate`, a CI step, or an npm script. It covers package
  integrity, metadata drift against `project.c3proj`'s `usedAddons`, orphan /
  missing / duplicate packages, and each addon's `aces.json` / `properties` against
  its `lang/*.json`. Safe to add unconditionally: on a project that does not bundle
  addons it reports nothing and exits `0`, because the missing-package pass only
  considers `usedAddons` entries marked `bundled: true`. The MCP-only recon tools
  (`diff-addon-aces`, `scan-addon-usage`) are deliberately left to `c3-explorer` —
  they have no CLI subcommand. The plugin recommends and runs this tooling; it does
  not reimplement it, and `audit-c3-conventions` stays limited to contract
  presence/reachability.
- **Five new read-only tools on `c3-explorer`'s hard `tools:` allow-list**
  (30 → 35 entries). From chef `1.0.0`, a bundled-`.c3addon` inspection surface:
  `list-addons` (inventory of bundled packages + `project.c3proj` entries +
  editor-only addons), `validate-addons` (cross-checks each package's internal
  `addon.json` against its `usedAddons` entry; reports orphan / missing /
  duplicate packages — the version-drift check `validate-project` does not do),
  `diff-addon-aces` (ACE-contract diff between two addon versions), and
  `scan-addon-usage` (every call site of an addon's ACEs — the upgrade blast
  radius when paired with a diff). From dm `0.7.0`, `addon-inventory`
  (project-wide addon attribution: which addons are used, by which object types
  and domains). The existing `read-addon` also now decodes the bundled package's
  version/metadata directly, with no manual unzip.
- **ADR 0007** (`docs/decisions/0007-verifying-the-resolverootfolder-mirror.md`)
  — how to discharge the ADR 0006 `resolveRootFolder` hand-mirror obligation on a
  `c3-domain-manager` bump: diff `dist/adapters/locations.js` *and* prove the
  `@genvidtech/mcp-utils` range cannot resolve to an unreviewed version, rather
  than trusting release notes.
- **An `## Effects` section in `plugin/docs/c3/layout-reference.md`** (#59),
  promoted out of the global-layer section because the rules are general, not
  global-layer-specific. Documents the declare-vs-apply split (`usedAddons` entry,
  the `effectTypes[]` declaration on an object type / family / layer / layout, and
  the applied data), the differing applied shapes per host, and the
  `effectId` → renameable `name` → `effects` map-key join — cross-linked to its
  structural twin, the behavior chain in `event-sheet-architecture.md`. Carries the
  completeness gotcha it was filed for: a declaration without its applied data is
  *half-applied* and can **null-pointer the whole project on editor load**, while
  the addon stays valid, the JSON parses, and `validateForEditor` passes.

### Fixed
- **`CONVENTIONS.md` cited a stale baseline chef floor of `≥ 0.4.0`** (#32) on the
  `author-navigation-patterns` and `create-c3-op` skill rows, describing their own
  floors as sitting *above* it. The baseline had long since moved past `0.4.0`, and
  at `≥ 1.0.0` those per-skill floors are now **subsumed by** the baseline rather
  than above it. Both rows corrected.
- **The documented instance-level `effects` shape was wrong** (#59). It showed an
  array of objects carrying a `name` field; an applied effect is a **map keyed by
  the effect's name**, with `{ isEnabled, parameters }` values. Verified against
  the editor-validated `GenvidTechnologies/construct3-sample@v0.1.0`. Anything
  authored from the old snippet produced a half-applied effect — see the gotcha
  above.

### Notes
- **A floor tracks what a skill *needs*, not what is pinned.** That is why the pin
  bump (#61) left both `minVersion` floors alone and the chef floor moved only once
  #32 added guidance that functionally requires chef `1.0.0` — see *Changed* above.
  The `c3-domain-manager` floor stays at `≥ 0.6.1` in `audit-c3-conventions` and
  `CONVENTIONS.md`: nothing in this release requires more of it.
- **`audit.mjs` is untouched.** The ADR 0006 discovery mirror was verified
  drift-free by the ADR 0007 method, not assumed so.

## [2.2.1] - 2026-07-16

### Added
- **Documented the behavior-attachment serialization shape in the C3 platform
  reference** (`plugin/docs/c3/event-sheet-architecture.md`, new "Behavior
  attachment and ACE targeting" section): how a host (object type / family)
  carries a behavior via `behaviorTypes[]` (`behaviorId` addon-id join key vs.
  the renameable instance `name`), how an event-sheet condition/action targets a
  behavior instance via `behaviorType` (the instance name, not the addon id), the
  family-member `objectClass` subtlety (member name in the call while the behavior
  lives in the family's `behaviorTypes[]`), and the built-in-vs-third-party
  (`.c3addon` under `addons/behavior/`) packaging distinction. Cross-linked from
  `addon-package-reference.md`; the docs README table and `docs/TOC.md` coverage
  summaries updated to match. Facts verified against a real r-series export. (#56)

### Changed
- **Bumped the pinned `c3-domain-manager` MCP server `0.6.1` → `0.6.2`**
  (`@genvidtech/c3-domain-manager@0.6.2` in `plugin.json` `mcpServers`, plus the
  version citations in `c3-explorer.md`, `c3-implementer.md`, and
  `toolchain-config.md`). The patch is an internal file-discovery fix:
  `generate` / `domain-health` / `context-map` no longer crash with `ENOENT`
  on a C3 project that has no `scripts/` directory. **No MCP tool was added,
  renamed, or removed**, so the `c3-explorer` `tools:` allow-list needs no
  reconciliation and the audit's `resolveRootFolder` discovery mirror is
  unaffected. The `minVersion` floors stay at `0.6.1` (a plain pin bump does
  not raise the contract floor). (#55)

## [2.2.0] - 2026-07-13

### Added
- **`audit-c3-conventions` gains a second bespoke check, discovery ambiguity,**
  mirroring how `c3-domain-manager` auto-discovers its project root when the
  plugin launches it with bare args (no `--project-dir`): scanning the repo
  root's immediate child directories (depth 1) for `project.c3proj`. If the
  repo root itself has no `project.c3proj` but 2+ child directories each
  contain one, that server-side `resolveRootFolder` discovery aborts and the
  server fails to start with `-32000` — previously a failure the audit was
  green on. The check now surfaces it as a new advisory **`warning`**-severity
  finding (a tier between `error` and `info`) naming the colliding
  directories; warnings do not change the exit code (only errors → exit 1).
  A `C3_PROJECT_DIR` env override (or `--project-dir`) suppresses discovery,
  so the check does not fire when one is set, and a repo-root
  `project.c3proj` short-circuits discovery entirely. (#47)
- **Two refinements to the discovery-ambiguity check.** First, the
  discovery-ambiguity `warning` is now also suppressed when a workspace-root
  `.mcp.json` overrides the `c3-domain-manager` server entry with a
  `--project-dir` arg or `env.C3_PROJECT_DIR` — previously only the live
  `C3_PROJECT_DIR` env var suppressed it, so a repo pinning the root purely
  via `.mcp.json` saw a false-positive warning. Second, a new advisory
  **`info`**-severity finding (`discovery-divergence`) fires when
  `.gvt-agent.json` `paths.c3project` resolves to a different root than bare
  auto-discovery would pick — the server may operate on a different (but
  valid) project than the audit validated, which is not a guaranteed
  `-32000` crash and so is `info`, not `warning`. Neither refinement changes
  the exit code. (#49)
- **`docs/c3/addon-package-reference.md`**: new platform-reference doc, the
  companion to `ace-reference.md`, covering the addon package's on-disk
  layout — where properties are declared (the editor ROOT `plugin.js`, not
  `c3runtime/plugin.js`), the `lang/*.json` localization structure keyed by
  the addon `id`, and the opaque load-time error a missing language string
  produces. The Construct Addon SDK
  (`https://github.com/Scirra/Construct-Addon-SDK.git`, published by Scirra)
  is the canonical source. (#51)

### Changed
- **`c3-implementer` now guides finalizing `extracted/` regeneration with the
  consuming repo's repo-pinned generation command, not the MCP `regenerate`
  tool.** MCP `regenerate` / `apply-recipe` auto-regen runs the *plugin-bundled*
  `construct3-chef`, which can differ from a consumer's pinned
  `@genvidtech/construct3-chef`; a version skew re-renders DSL with annotations
  the consumer's CI baseline predates (e.g. `comparison=1` → `comparison=1 (≠)`),
  producing spurious drift across untouched event sheets that fails
  `extracted-fresh` / CI. A new "Finalizing regeneration" section (with
  cross-pointers at Recipe Workflow step 7, Commit Protocol, and the `regenerate`
  tool listing) tells the agent to finalize with the repo-pinned command (read
  from the consumer's `CLAUDE.md`; hand back if none is documented) and to revert
  any skew-only DSL drift before staging. Guidance stays generic. (#48)

## [2.1.1] - 2026-07-07

### Fixed
- **author-navigation-patterns preview helper now scans `--dsl` directories
  recursively.** `collectDslFiles` used a non-recursive `fs.readdir`, so
  pointing `--dsl` at a nested `extracted/` tree matched 0 files and
  misreported "0 captures" as a bad pattern. It now recurses (`{ recursive:
  true }`, building each path from the Dirent's `parentPath`) and warns to
  stderr when a `--dsl` directory contains no DSL files, distinguishing
  "scanned nothing" from "matched nothing". (#45)

## [2.1.0] - 2026-07-03

### Changed
- **Both bundled MCP servers moved from the `@genvid` npm scope to `@genvidtech`,
  with a version bump each:** `construct3-chef` `@genvid/…@0.10.2` →
  `@genvidtech/construct3-chef@0.11.2` (#39) and `c3-domain-manager`
  `@genvid/…@0.5.0` → `@genvidtech/c3-domain-manager@0.6.1` (#40). The old
  `@genvid` scope is frozen/deprecated (chef last published `0.11.1`, dm `0.5.0`);
  `@genvidtech` is the live scope. The bump also carries chef's adoption of
  `@genvidtech/c3source` 1.7.0 (comparison-operator DSL annotation, inherited
  transparently) and both servers' migration to `@genvidtech/mcp-utils`.
  **No MCP tool-surface change** — chef stays at 31 tools, domain-manager at 13;
  verified by diffing the `reg(…)` / `registerTool(…)` names of the old pins
  against the new (`0.10.2`↔`0.11.2`, `0.5.0`↔`0.6.1` both identical), so the
  `c3-explorer` `tools:` allow-list and the agents' tool enumerations are
  unchanged apart from the pinned-version prose.
- **`audit-c3-conventions` minimum-version floors raised to the new scope's
  first-published releases:** `construct3-chef` `≥ 0.4.0` → `≥ 0.11.2` and
  `c3-domain-manager` `≥ 0.1.1` → `≥ 0.6.1` (nothing is published below those
  under `@genvidtech`), reflected in both the `metadata.expects.mcp` entries and
  `CONVENTIONS.md`. The `expects.mcp.package` names across every skill
  (`audit-c3-conventions`, `build-reference`, `author-navigation-patterns`,
  `create-c3-op`) now probe the `@genvidtech` packages the plugin actually
  launches. (#39, #40)
- **`audit-c3-conventions` now reads a consuming repo's gvt-dev config as
  `.gvt-agent.json`**, falling back to the legacy `.genvid-agent.json` (with an
  info-severity deprecation finding) during the consumer transition, following
  the `genvid-dev`→`gvt-dev` / `.genvid-agent.json`→`.gvt-agent.json` rename.
  The C3-project marker check, project-root resolution, and `CONVENTIONS.md`
  contract are updated; un-migrated consumers are not broken (#42).

## [2.0.0] - 2026-06-29

### Changed

- **BREAKING: the plugin is renamed `genvid-c3` → `gvt-construct3`**, matching the
  repository rename (`claude-code-plugin-genvid-c3` → `claude-code-plugin-gvt-construct3`).
  This changes the plugin's identifier everywhere consumers reference it:
  - **Install id:** `genvid-c3@genvid-plugins` → `gvt-construct3@genvid-plugins`.
    Consumers must **uninstall the old plugin and install the new one** — a
    `/plugin update` does not rename it.
  - **Skill invocation:** `/genvid-c3:<skill>` → `/gvt-construct3:<skill>`.
  - **Agent dispatch:** `subagent_type: "genvid-c3:<agent>"` → `"gvt-construct3:<agent>"`.
  - The `audit-c3-conventions` report now labels the component `gvt-construct3`.

  Historical changelog entries below keep the `genvid-c3` name they shipped under.

## [1.6.0] - 2026-06-18

### Added
- **`audit-c3-conventions` now resolves `expects.files` entries relative to the
  C3 project root** when a file is annotated `base: project` in the component's
  frontmatter. The project root is derived from `.genvid-agent.json`
  `paths.c3project`, falling back to the repo root when absent. Four
  `expects.files` entries are annotated with `base: project`:
  `domain-config.json` in `audit-c3-conventions`, and
  `construct3-chef.config.json` in `author-navigation-patterns`,
  `build-reference`, and `create-c3-op`. Entries without `base:`
  continue to resolve against the repo root (no behavior change for rooted
  consumers). The `base:` field is now part of the data-driven `metadata.expects`
  contract; adding a new project-root file requirement needs only a frontmatter
  annotation, no audit-script change. (#26)
- **`docs/c3/toolchain-config.md`** rewritten: the stale "Non-Root C3 Project
  Limitation" section (which claimed no override existed) is replaced with an
  accurate "Non-Rooted C3 Projects" section covering the four-tier precedence
  (`--project-dir` > `C3_PROJECT_DIR` > depth-1 auto-discovery > cwd fallback),
  the zero-config single-project-subdir path, ambiguity divergence between the
  two servers, and the consumer escape hatches (`C3_PROJECT_DIR` or a
  workspace-root `.mcp.json` override entry). Also corrects `domain-config.json`
  placement from "workspace root" to "C3 project root" to match the actual
  resolution model. (#26)
- **ADR `docs/decisions/0005-non-rooted-c3-project-support.md`** (dev workspace,
  not shipped): records why `plugin.json` stays bare (static manifest cannot
  express a per-consumer subdir; `--project-dir ${CLAUDE_PROJECT_DIR}` suppresses
  auto-discovery) and why `metadata.expects.files` gains a per-entry `base:` field
  rather than a hardcoded filename allow-list or a per-skill base. (#26)
- **Backfilled four earlier architecture decisions as ADRs** (dev workspace, not
  shipped), dated from their original commits and recorded 2026-06-18: 0001 the
  three knowledge boundaries, 0002 the data-driven audit contract + minimal
  frontmatter parser, 0003 the two-agent capability split, 0004 the `plugin/`
  subfolder split + `git-subdir` marketplace source. The non-rooted ADR was
  renumbered 0001 → 0005 so the records read chronologically.

### Changed
- **Bumped bundled MCP server pins:** `construct3-chef` `0.10.1` → `0.10.2`
  (#28) and `c3-domain-manager` `0.4.0` → `0.5.0` (#27). Both releases add
  project-root resolution (`--project-dir` flag / `C3_PROJECT_DIR` env var /
  `project.c3proj` discovery, precedence in that order, falling back to `cwd`),
  letting the servers target a C3 project that is **not** at the launch cwd —
  the server-side groundwork for non-rooted C3 projects (#26). **No MCP tool
  surface change** (chef stays at 31 tools, domain-manager at 13; verified by
  diffing `registerTool` across both packages' `dist/`), so no agent
  `tools:` allow-list changes — only the pinned-version prose in
  `c3-explorer`, `c3-implementer`, and `docs/c3/toolchain-config.md` was swept.

## [1.5.0] - 2026-06-16

### Changed
- **`build-reference` now sources built-in ACE *shape* from the C3 editor CDN's
  `allAces.json`** instead of heuristic manual-PDF table parsing — shape (kebab `id`,
  `scriptName`/`expressionName`, params **with real types**, `kind`) is now
  deterministic with full coverage. The manual PDF is demoted to **descriptions +
  concept chunks**, joined onto the CDN shape via a two-tier name match (exact
  normalized, then token-subset, e.g. `IsAnimPlaying` ↔ "Is playing"). Adds two
  reusable scripts alongside `build-index.mjs`: `fetch-aces.mjs` (download
  `plugins/` + `behaviors/` `allAces.json` for an editor `--rev`, or `--input` a
  local file offline) and `merge.mjs` (join descriptions onto CDN shape with a
  plugin-name alias map + per-objectClass coverage report). `manualVersion` now
  records the editor revision + manual pull date (e.g. `r476-4+manual-2026-06-11`).
  Shape is authoritative for 100% of built-in ACEs; description-join coverage stays
  best-effort and is reported honestly. (Closes #24.)

## [1.4.0] - 2026-06-15

### Added
- **`build-reference` skill** (`/genvid-c3:build-reference`): produces
  construct3-chef's `c3-reference` cache (`<extractedDir>/c3-reference/index.json`)
  so `search-docs` can resolve **built-in plugin ACEs, layout/scripting docs, and
  the Expression language** — coverage that needs the cache (custom-addon ACEs
  already work live). Reads the version-pinned C3 manual PDF (the only
  machine-reachable source for built-ins; construct.net is Cloudflare-challenge-
  walled, so its URLs serve only as `canonicalUrl` anchors), extracts built-in ACE
  tables + concept prose, and writes a schema-valid cache via a bundled assembler
  (`scripts/build-index.mjs` + `scripts/lib/reference-index.mjs`, 21 unit tests).
  The bundled validator mirrors chef's `ReferenceIndexSchema` as a *preview*;
  chef's own `search-docs` is the authoritative check. The cache holds
  `source:"builtin"` ACEs + chunks **only** — chef reads `addons/*/aces.json` live
  and merges it, so caching addon ACEs would double-count them. Declares
  construct3-chef `minVersion 0.9.0` in `metadata.expects`. (Closes #13;
  construct3-chef#87.)
- `docs/c3/ace-reference.md`: new platform-reference doc for the ACE
  (action/condition/expression) metadata model — the `aces.json` structure for
  custom addons (category-keyed; params keyed by `id`; expressions use
  `expressionName`; `$schema` skipped) and why built-in/system plugins have no
  `aces.json` (C3 is a webapp — no install). The durable platform knowledge the
  `build-reference` skill relies on, documented once per the chef-owns-tooling /
  plugin-owns-platform split.
- `c3-explorer` and `c3-implementer` now document construct3-chef's **`search-docs`**
  MCP tool (new at `0.9.0`). It is `READ_ONLY` — looks up C3 ACE (action/condition/
  expression) reference (parameter names/types, expression syntax, condition/action
  ids). Custom-addon ACEs are always available (read from the project's `addons/`);
  built-in plugins, layouts, scripting, and the Expression language light up when the
  `c3-reference` cache is present. Added to `c3-explorer`'s `tools:` allow-list +
  "read & list" body, and to `c3-implementer`'s "Reading" list. (construct3-chef#87.)
- `c3-explorer` and `c3-implementer` now document construct3-chef's **user-defined
  ops** surface (new at `0.10.0`, construct3-chef#89). `list-ops` is `READ_ONLY` —
  lists the project's parameterized recipe-template ops (from the `ops/` dir) with
  their params; added to `c3-explorer`'s `tools:` allow-list + "read & list" body and
  `c3-implementer`'s "Reading" list. `apply-op` and the dynamically-registered
  `op-<name>` tools (one per op file, hot-reloaded) are `MUTATE` — documented as a
  class in `c3-implementer`'s mutation lists (the names are not fixed; enumerate via
  `list-ops`), and deliberately kept off `c3-explorer`'s read-only allow-list.
- **`create-c3-op` skill** (`/genvid-c3:create-c3-op`): authors and dry-run-validates
  a construct3-chef **user-defined op** — a parameterized recipe template (one JSON
  file in the ops dir whose filename is the op name). Elicits typed params (flagging
  the `required:false`-without-`default`, `default`/`type`-mismatch, and typed
  whole-value-vs-embedded-vs-object-key substitution pitfalls), places `{{PARAM}}`
  tokens, and writes the op-file shell on confirmation, then validates via chef's
  `list-ops` + `apply-op --dry-run` (the sole authoritative checks — no bundled
  helper script). Authors the op **wrapper only**; the recipe body defers to chef's
  `recipe-reference.md` + the `c3-implementer` agent, and the skill never runs a
  writing `apply-op`. Declares construct3-chef `minVersion 0.10.0` in
  `metadata.expects` (the feature floor — ops landed in #89). (Refs #21.)
- The README **and shipped `CONVENTIONS.md`** skill tables now list
  `author-navigation-patterns`, `build-reference`, and `create-c3-op` (both
  previously omitted `build-reference` and `create-c3-op`).

### Changed
- Bumped the pinned `construct3-chef` MCP server `0.8.0` → `0.9.0`. **Tool-surface
  reconciliation run** (`registerTool` diff, 29 → 30 tools): the only surface change
  is the added `search-docs` tool above — no tools were renamed or removed. The
  `construct3-chef` minimum-version floor in `CONVENTIONS.md` / `audit-c3-conventions`
  stays `≥ 0.4.0` — this is a pin bump, not a floor bump. Also swept the now-stale
  `@0.8.0` pinned-version strings in the `c3-explorer` / `c3-implementer` bodies and
  the `docs/c3/toolchain-config.md` example to `@0.9.0`.
- Bumped the pinned `construct3-chef` MCP server `0.9.0` → `0.10.1`. **Tool-surface
  reconciliation run**: the static `dist/mcp/server.js` `registerTool` surface is
  unchanged (30 tools), but chef `0.10.0` (construct3-chef#89) adds the
  user-defined-ops surface registered in `dist/mcp/opsRegistry.js` (the `list-ops` +
  dynamic `op-<name>` tools above) — a `server.js`-only grep diffs empty even though
  the surface grew, so `docs/tool-surface-reconciliation.md`'s count anchor now records
  where the ops tools live and their `READ_ONLY`/`MUTATE` split. No tools renamed or
  removed. The `construct3-chef` floor in `CONVENTIONS.md` / `audit-c3-conventions`
  stays `≥ 0.4.0` — pin bump, not a floor bump. Swept the now-stale `@0.9.0`
  pinned-version strings in the `c3-explorer` / `c3-implementer` bodies and the
  `docs/c3/toolchain-config.md` example to `@0.10.1`. (#21; supersedes #18.)

## [1.3.0] - 2026-06-11

### Added
- `c3-explorer` and `c3-implementer` now document c3-domain-manager's
  **`validate-editor`** MCP tool (new at `0.4.0`). It is `READ_ONLY` — an
  editor-strictness diagnostic that re-walks `eventSheets/` fresh (never the
  cached domain index) and reports what the C3 editor would reject. Added to
  `c3-explorer`'s `tools:` allow-list + "read & report" body (next to
  `validate-boundaries`), and to `c3-implementer`'s "Domain-config maintenance"
  section as a post-mutation editor-strictness check complementing
  `validate-project`. (c3-domain-manager#13, adopts `@genvid/c3source` 1.4.0
  `validateForEditor`.)
- `c3-explorer` can now call chef's **`navigation-graph`** MCP tool (added to its
  `tools:` allow-list and "MCP Tools Available" body list). It renders the layout
  navigation graph (every `System.go-to-layout` / configured nav call in the
  extracted DSL) as a `from sheet → target layout → line` table, or a PlantUML
  diagram via `format: "plantuml"`. The tool is `READ_ONLY`, so it belongs on the
  read-only explorer; it is not part of the recipe-mutation flow, so it is not
  added to `c3-implementer`. (`navigation-graph` was CLI-only at `0.7.0`;
  construct3-chef#85 exposes it as an MCP tool at `0.8.0`.)

### Changed
- Bumped the pinned `c3-domain-manager` MCP server `0.3.0` → `0.4.0`.
  **Tool-surface reconciliation run** (`registerTool` diff, 12 → 13 tools): the
  only surface change is the added `validate-editor` tool above — no tools were
  renamed or removed. The enriched cross-domain dependency graph
  (`domain-health` / `validate-boundaries` / `context-map` now also account for
  event-variable references, not just `include` edges — c3-domain-manager#14) is
  richer output with the same one-line tool purposes, so the agent descriptions
  are unchanged. The `c3-domain-manager` minimum-version floor in
  `CONVENTIONS.md` / `audit-c3-conventions` is unaffected — this is a pin bump,
  not a floor bump. Also swept the now-stale `@0.3.0` pinned-version strings in
  the `c3-explorer` / `c3-implementer` bodies and the
  `docs/c3/toolchain-config.md` example to `@0.4.0`.
- Bumped the pinned `construct3-chef` MCP server `0.7.0` → `0.8.0`. **Tool-surface
  reconciliation run** (`registerTool` diff, 28 → 29 tools): the only surface
  change is the added `navigation-graph` tool above — no tools were renamed or
  removed. The other `0.8.0` changes are runtime/behavioral and need no agent
  edits: single-block tool responses (`txId` folded into the success block,
  errors as a single `Error:` block — construct3-chef#80), `list-event-sheets` /
  `list-layouts` pagination (#82), and `validateForEditor` editor-strictness
  validation (#86). The `construct3-chef` minimum-version floor in
  `CONVENTIONS.md` / `audit-c3-conventions` stays `≥ 0.4.0` — this is a pin bump,
  not a floor bump.
- Corrected stale pinned-version strings in the agent/doc prose that still read
  `@0.6.0` after the `0.7.0` bump: `c3-explorer` and `c3-implementer` bodies and
  the `docs/c3/toolchain-config.md` example now read `@0.8.0`.

## [1.2.0] - 2026-06-05

### Added
- `author-navigation-patterns` skill (`/genvid-c3:author-navigation-patterns`):
  helps a user author and validate a construct3-chef `navigation.targetPatterns`
  / `definitionMarkers` convention for a project that routes navigation through a
  wrapper function. Inspects the extracted DSL, proposes a one-capture-group
  regex, previews captures/skips with a bundled helper, and validates against
  `construct3-chef navigation-graph`. Declares `construct3-chef` `minVersion
  0.7.0` in its `metadata.expects` (the config surface landed there), so
  `audit-c3-conventions` reports the requirement with no audit-script change.
- `docs/c3/layout-reference.md` now documents how navigation renders in the
  extracted DSL (built-in `System.go-to-layout` forms, wrapper call sites, and
  the call-site-vs-definition-line distinction) — the platform knowledge the new
  skill links to.

### Changed
- Bumped the pinned `construct3-chef` MCP server `0.6.0` → `0.7.0` (adds the
  configurable `navigation.targetPatterns` / `definitionMarkers` convention,
  construct3-chef#43). The MCP tool surface is **unchanged** between the two
  versions (verified via `registerTool` diff), so the `c3-explorer` /
  `c3-implementer` allow-lists need no edits. The `construct3-chef`
  minimum-version floor in `CONVENTIONS.md` / `audit-c3-conventions` stays
  `≥ 0.4.0` — this is a pin bump, not a floor bump.
- `c3-explorer` now enumerates the **full read-only tool surface** of both
  pinned servers (`construct3-chef@0.7.0`, `c3-domain-manager@0.3.0`) in its
  `tools:` allow-list and body. Newly available reads: chef
  `read-event-sids`, `read-sid-registry`, `resolve-anchor`,
  `list-global-layers`, `get-state`, plus the non-mutating helpers
  `validate-project` / `generate-sids`; and c3-domain-manager
  `glossary-check`, `validate-boundaries`, `domain-health`, `context-map`.
  Because the agent's `tools:` is a hard allow-list, these reads were
  previously uncallable (issue #4).
- `c3-implementer` documents the construct3-chef template/layer mutation
  recipes added at `@0.6.0` (`extract-template`, `templatize-in-place`,
  `clone-replica-to-layouts`, `replace-instance-with-replica`,
  `remove-layer`, `generate-sids`) and the mutation-flow reads
  `read-event-sids` / `read-sid-registry` / `resolve-anchor` /
  `validate-project`. Adds a "Domain-config maintenance" section covering
  c3-domain-manager's `set-overrides` / `remove-overrides` / `regenerate`,
  flagging that domain *content* is project-specific (issue #4).

## [1.1.0] - 2026-06-04

### Added
- `docs/c3/toolchain-config.md`: new reference doc explaining how
  `construct3-chef` and `c3-domain-manager` resolve configuration from the
  workspace root (the cwd model), the `extracted/` coupling between the two
  servers, and the non-root-project limitation.
- `audit-c3-conventions` now requires `domain-config.json` at the workspace
  root. `c3-domain-manager` resolves this file from cwd with no `--config`
  arg, so consumers satisfy the check by placing it at the repo root. The
  `evaluateFile` and `evaluateConfig` audit helpers are now exported and
  covered by unit tests.
- The plugin's MCP server launch args are intentionally left as bare `server`
  (no `--project-dir` / `--config` / `--extracted`): both servers resolve
  their config from the Claude-Code-provided workspace cwd, so consumers
  configure per-repo by dropping config files at the root rather than the
  plugin hardcoding paths. Monorepo non-root-subdir support requires upstream
  env-var support in both servers (tracked separately).

### Changed
- The shipped plugin now lives in the repo's `plugin/` subfolder, separate from the
  dev workspace at the repo root. The marketplace entry uses a `git-subdir` source
  (`path: "plugin"`). Consumers are unaffected — `${CLAUDE_PLUGIN_ROOT}` still resolves
  to the installed plugin subtree.
- MCP servers are now declared in `plugin.json` (`mcpServers`) instead of a bundled
  `.mcp.json`, using the **scoped** package names `@genvid/construct3-chef@0.6.0` and
  `@genvid/c3-domain-manager@0.3.0`, pinned and launched via `npx -y … server`.

### Fixed
- `audit-c3-conventions` reachability probe now resolves servers by their scoped
  package name (`npx -y @genvid/construct3-chef --version`) instead of the bare bin
  name, which npx treated as a package name and 404'd.

## [1.0.0]

### Added
- Initial release: `c3-explorer` and `c3-implementer` agents, the
  `audit-c3-conventions` skill, the C3 platform reference (`docs/c3/`), and the
  bundled `construct3-chef` / `c3-domain-manager` MCP servers.

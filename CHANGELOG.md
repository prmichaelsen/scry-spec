# Changelog

All notable changes to scry-spec will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- `lts.md` now points to `v1.2.md` (was `v1.0.md`). v1.2 is the
  version the reference Python implementations (scry-parse 1.2.x,
  scry-mcp) conform to. No spec text changed.

## [1.3.3] - 2026-12-24

### Added

- **FR1 "Closing Sentinel Line".** A line closes a block only if the
  sentinel `@scry.T.end` is all that remains after removing leading
  whitespace, one host comment-opening prefix and one host
  comment-closing suffix (`-->`, `*/`, `-}`, `*)`, `#>`). Text after the
  sentinel (`@scry.bind.end <id>`) and the sentinel inside a prose line
  do not close a block. The closing sentinel carries no data and is
  never used to pair a closer with an opening. FR2's forward scan and
  FR11.6 step 4 now refer to it.
- Tests 35 to 37 (trailing text, sentinel inside prose, host
  delimiters). Tests 30 to 34 are reserved by the v2.0 proposal.

### Parser Compliance

- scry-parse-ts already conforms (it compares the stripped line with
  the bare sentinel). Checked 2026-12-24 against Tests 35 to 37.
- scry-parse (Python) does not: it closes on `@scry.bind.end` anywhere
  on a line (`re.search`). On Test 35 it returns the note as a comment;
  on Test 36 it closes at the prose line and returns no comment.
- scry-mcp's own parser (`domain/markers.py`, `_BIND_END_RE`) has the
  same `\b` search and needs the same change.
- No file in the reflection corpus has text after a closing sentinel
  (25 lines containing `@scry.bind.end` counted, all either bare or
  prose mentions), so tightening changes no existing record there.

### Origin

Found while reviewing the range-marker change request
(`report.scry-spec-range-marker-cr-opinion~7c16f99e`). Decision logged
as `v1.3.3-closing-sentinel-line` in
`agent/runtime/tracks/scry-spec/state/decisions.yaml`.

## [1.3.2] - 2026-12-14

### Added

- **FR9 Scope Clarification.** Added a normative note clarifying that
  the `status` field describes the findability state of the marker
  record itself — not the operational lifecycle state of the artifact
  it annotates.

  When an artifact needs its own lifecycle vocabulary (e.g., a goal
  that progresses through active/blocked/met states), that state MUST
  be tracked via a kind-specific contract — typically a downstream spec
  that defines derived computation or a separate schema field — not by
  overloading the `status` field.

  Practical implication: `status: active` means "this marker is
  current and in use." It makes no claim about the artifact's own
  operational phase. Consumers needing operational state must consult
  the artifact's kind-level spec for the correct query pattern.

### Parser Compliance

No conformance change. This is a clarification patch. No parser
updates required; no new validation rules introduced.

### Origin

CR from originator 2026-05-23T23:32Z:
`cr-scry-marker-status-field-semantics-collide-with-reader`.
Disposition: option 3 (spec clarification). Decision logged at
`agent/runtime/tracks/scry-spec/state/decisions.yaml` as
`v1.3.2-status-scope-clarification`.

## [1.3.1] - 2026-12-14

### Changed

- **INV-GOAL-COMPLETION widened from denylist to allowlist.** A
  `kind: goal` marker MUST now store exactly one of `{draft,
  abandoned}` in the `status` field. `active`, `active-blocked`,
  and `met` are now explicitly invalid — all three are view-computed
  states and were already semantically invalid; this change closes
  the enforcement gap. The `valid=False` + `INV-GOAL-COMPLETION`
  path is unchanged; the check now fires on three values instead
  of one.
- Corrected the goal-kind semantics description: prior text listed
  `draft` as a view-computed (derived) value alongside `active`,
  `active-blocked`, and `met`. This was incorrect. `draft` is a
  valid authored status (the initial state of a new goal); only
  `active`, `active-blocked`, and `met` are derived.

### Added

- Consumer note on `kind=goal` querying: since all stored goal
  markers carry `{draft, abandoned}` only, filtering on
  `status = 'active'` returns zero rows. The note directs
  consumers to `spec.goal §FR2` for the view-based query pattern.

### Origin

CR from spec-writer 2026-09-21T21:03Z:
`cr-inv-goal-completion-extend-to-active-statuses`. Amendment from
architect 2026-09-21T21:51Z:
`cr-amendment-inv-goal-completion-add-consumer-note`. Preceded by
architect adjudication that MUST-reject is correct (option a,
2026-09-21T21:00Z). scry-worker pre-implemented the paired
scry-parse + scry-mcp changes (committed, unpublished, pending this
CR acceptance) on 2026-09-21T22:00Z.

### Parser Compliance

No new parsing capabilities required. Implementations that
currently validate `INV-GOAL-COMPLETION` by checking only
`status: met` SHOULD widen their check to also reject `active` and
`active-blocked`. Conformance tests CT-NEW-1 and CT-NEW-2 cover
the two new cases:

- **CT-NEW-1**: `kind=goal` + `status: active` → `valid=False` +
  `INV-GOAL-COMPLETION`.
- **CT-NEW-2**: `kind=goal` + `status: active-blocked` →
  `valid=False` + `INV-GOAL-COMPLETION`.

Non-validating parsers are unaffected; FR8 preserve-as-is behavior
applies as before.

## [1.3.0] - 2026-12-13

### Changed

- Extended `{kind}` pattern in the Notation / Format Variables table
  from `[a-z]+` to `[a-z]+(-[a-z]+)*`. Single hyphens between
  lowercase words are now valid in kind identifiers. No leading,
  trailing, or doubled hyphens.
- Updated FR7 validation regex from
  `^[a-z]+\.[a-z0-9-]+~[a-f0-9]{8}$` to
  `^[a-z]+(-[a-z]+)*\.[a-z0-9-]+~[a-f0-9]{8}$`.
- Added kind-field pattern note to FR8: the `kind` field MUST match
  `[a-z]+(-[a-z]+)*` — the same pattern used in the id's kind segment,
  and the two MUST agree.

### Added

- Tests 26–29 covering hyphenated kinds: valid (`security-audit-finding`),
  leading-hyphen invalid, trailing-hyphen invalid, doubled-hyphen invalid.

### Origin

Downstream design (per-person memory store) needed custom kinds such
as `security-audit-finding` and `deployment-runbook`. FR10 Design
Guidelines already recommended hyphenated custom kinds as safe and
specific, but FR7's regex rejected them because the kind segment only
allowed `[a-z]+`. Originated 2026-12-13.

### Parser Compliance

Backward-compatible: all previously valid IDs remain valid. This
change only accepts IDs that conforming parsers previously rejected.

Implementations that validate the kind segment in the `id` field
or validate the `kind` field directly SHOULD update their patterns
to `[a-z]+(-[a-z]+)*`. Implementations that do not validate these
patterns are already conformant.

The following implementations are known to validate the kind pattern
and need a follow-up update:

- **scry-parse-py** (`scry_parse/consts.py` — `ID_REGEX`):
  `r'^[a-z]+\.[a-z0-9-]+~[a-f0-9]{8}$'` → allow hyphenated kind segment.
- **scry-parse-ts** (`@prmichaelsen/scry-parse`, `dist/index.js:627` —
  `ID_REGEX`; also `mintId` strips non-`[a-z]` from kind at index.js:741,
  which would remove hyphens from hyphenated kinds at mint time).
- **scry-mcp** (Python MCP server): depends on scry-parse-py for
  `validate()` calls; also carries `SCRY_SPEC_VERSION = "1.2.0"` in
  `src/scry/domain/markers.py` which should be bumped to `"1.3.0"`.
  `mint.py`'s `_validate_prefix` already accepts hyphens in prefix
  (`[A-Za-z0-9._-]+`) — no regex change needed there.
- **scry-vscode** (VS Code extension): uses scry-parse-ts; needs
  an update when scry-parse-ts ships the new regex.

## [1.2.0] - 2026-05-21

### Added

- `kind: goal` to the FR8 baseline kind enumeration. A `goal` marker
  declares an objective; its completion is *derived* from a
  deliverable set, not declared on the goal marker itself.
- `satisfies` to FR4 Truly Optional Fields. Array of goal IDs that
  this artifact satisfies. Array form only; scalars rejected per
  FR4 v1.0.3 rule.
- `satisfies` to the FR12 predicate vocabulary. Materialized as a
  typed edge from artifact → goal in conforming backends.
- Invariant **INV-GOAL-COMPLETION**: write-time validators MUST
  reject hand-edited `status: met` on a `kind: goal` marker.
  Met-ness is computed from the deliverable set, never declared.
  `abandoned` remains the only authoritative goal-status value
  carried on the goal marker itself.

### Origin

CR from the architect track (2026-05-21T21:10Z), bundling two
additive changes jointly required to unblock the goal-centric
planning model (design.goal-centric-planning~e2112421). Originator
confirmed Q1 G-A (`kind=goal`), Q2 R-A (`predicate=satisfies`),
Q3 (`abandoned` only — derive everything else) on 2026-05-21.

### Parser Compliance

Additive change. v1.1 markers remain fully conformant. Conforming
parsers v1.2.0+ MUST:

- Recognize `satisfies` on `@scry.entry` body and reject scalar
  values (array form only).
- Materialize each `satisfies` element as a typed edge with
  predicate `satisfies` in the implementation's relation surface.
- Preserve `kind: goal` markers per FR8 (never coerce). Parsers
  MAY (but are not required to) enforce INV-GOAL-COMPLETION at
  write time; validating implementations MUST.

The full `spec.goal` (FR/INV/CT structure for the goal marker) is
authored downstream by the consumer adopting the goal-centric
planning model.

## [1.1.2] - 2026-05-21

### Added

- New non-normative section "Recommended Operating Discipline"
  defining five named disciplines that describe how scry is *used
  effectively*, as distinct from how markers are written and parsed:
  - **D1** — Orient by scry before reading files.
  - **D2** — Search for a prior lesson before fixing an unexpected
    failure.
  - **D3** — Mark every created artifact.
  - **D4** — Author marker fields for the queries that will hit
    them (references FR4.A).
  - **D5** — Use bindings to connect implementations to what they
    fulfill (references FR14).
- "Canonical Minimal Form" subsection: a verbatim text block intended
  for inclusion in scry-consumer tool surfaces (MCP `instructions`
  field, CLI help text, agent-SDK system-prompt fragments) so the
  operating discipline travels with the tool rather than being
  reinvented in each consumer's own documentation.

### Origin

CR from the substrate (2026-05-21T06:39:59Z): a project that mounts
the scry MCP server should not need to hand-author scry-usage
discipline in its own CLAUDE.md / wake.md. Operating discipline that
is true for every scry consumer belongs in the spec, not duplicated
per consumer. scry-spec authors the canonical content; consumer
tools surface it.

### Parser Compliance

- No conformance change. v1.1.0 / v1.1.1 parsers are fully v1.1.2
  conformant without modification.

### Implementer Guidance (Non-Parser)

- Tool implementations that already expose an `instructions`-type
  surface (MCP servers in particular) SHOULD update that surface to
  carry the Canonical Minimal Form. Existing consumers that
  hand-authored similar guidance MAY trim their own copies to a
  pointer once the tool surfaces the discipline natively.

### Migration

- None required.

## [1.1.1] - 2026-05-19

### Changed

- Overview section rewritten to present scry's two purposes as
  co-equal: discovery and recall by meaning (via `@scry.entry`),
  and traceability between artifacts (via `@scry.bind`). Prior
  framing led with bidirectional traceability and treated
  discovery as implicit; the rewrite makes recall — the universal
  affordance carried by every `@scry.entry` — first-class.
  Originated as a framing CR from the substrate while drafting
  scryspec.com landing copy: the existing intro made scry sound
  narrower than it actually is.
- FR14 "Recommended Idiom" subsection sharpened. Introduces an
  explicit **structural edge** definition — a relationship a
  future reader will plausibly traverse backward (*"what points
  at this?"*) or by type (`depends_on` / `implements` /
  `supersedes`) — as the concrete test for when to promote a
  soft reference to a formal `@scry.bind`. Incidental prose
  mentions of scry IDs remain soft references; FR14's existing
  guarantees about soft references are unchanged.

### Parser Compliance

- No conformance change. v1.1.0 parsers are fully v1.1.1
  conformant without modification.

### Migration

- None required.

## [1.1.0] - 2026-05-19

### Added

- FR4.B (Extras Field — Structured Metadata): a new optional
  `extras` field on `@scry.entry` markers. The field carries a
  single-depth YAML mapping of string keys to scalar values
  (string, number, boolean, null) — designed for artifact-with-
  measurements records such as deliverable ledgers, benchmark
  results, cost rollups, and similar. Nested maps and lists are
  NOT permitted in v1.1; this constraint may relax in a future
  minor version once query patterns stabilize.
- Size cap: serialized `extras` MUST NOT exceed 4 KB per marker.
  Parsers SHOULD warn at the cap; MAY reject; MUST NOT silently
  truncate. The cap is a guardrail against the body-bloat /
  index-store-corruption failure mode that lesson.scry-db-bloat-
  corruption recorded.
- SHOULD-level queryability expectation: backends that index
  markers into a queryable store SHOULD expose `extras` as
  structured queryable data (typically a JSON column with path
  access — JSON1 in SQLite, JSONB in PostgreSQL, etc.).
- Non-normative canonical key conventions for common cases
  (`cost_usd`, `duration_seconds`, `tokens_*`, `wakes`, `turns`,
  `model`) — informative guidance to reduce cross-marker drift,
  not a normative requirement.

### Parser Compliance

- Conforming parsers MUST recognize `extras` as a known field
  (no longer just pass-through under FR11.5).
- Conforming parsers MUST preserve `extras` structurally in
  their output — as a map, not a stringified blob.
- Conforming parsers SHOULD warn on nested values, list values,
  and oversized payloads. The MUST-level rule is non-truncation.

### Backward Compatibility

- Additive: `extras` is optional. Markers authored against v1.0
  remain fully conformant under v1.1.
- Forward-compatible: v1.0 parsers will not error on markers
  that include `extras` (FR11.5 already permitted unknown
  fields); they will simply pass the field through as
  unstructured data.

### Notes for Implementors

- Reference parsers `scry-parse-py` and `scry-parse-ts` should
  bump to a minor version adding `extras` to the known-field
  set with structured-output semantics.
- Backends (e.g., scry-worker's SQLite index) should add an
  `extras` JSON1 column on `scry__doc` and surface it through
  the standard query interface. Backfill is not required —
  legacy markers carry NULL.

## [1.0.7] - 2026-05-19

### Clarified

- FR4: added `rationale` semantics note. The `rationale` field states
  *why an artifact exists* — the problem it solves or the role it
  fills. Explicitly rules out findability claims ("invisible to scry
  without this") and consequence-of-not-reading framing. For lessons,
  "to prevent X" is valid because that is the reason the lesson was
  written; for designs and specs, the rationale is the role the
  artifact plays. Updated FR4 example to illustrate correct form. No
  parser conformance change; no parser updates required.

## [1.0.6] - 2026-05-15

### Fixed

- Test suite cleanup: removed three orphaned duplicate tests (old Tests 14, 15, 16) that were left in the Tests section from before block-form binding tests were inserted. The duplicate Test 14 (markdown header resolution) was already covered by Test 15. The duplicate Test 15 (emphasized text resolution) contradicted FR6's explicit guidance that emphasis is NOT a recommended definition pattern. The duplicate Test 16 (list-item resolution) was useful — retained as new Test 25, properly numbered in sequence.

## [1.0.5] - 2026-05-15

### Added

- FR4.A (non-normative): Field Authoring Quality. Documents the ranking model (marker fields improve rank, not findability — body FTS handles findability), and four authoring patterns: `Also:` keyword cluster at the end of `summary`, classifier+bare-keyword dual-form `tags`, verb-shaped `applies` phrases, and dual-form `seeded_questions` (full questions + fragment queries). No conformance change; no parser updates required.

## [1.0.4] - 2026-05-15

### Clarified

- FR11.6 step 5: single-line binding `trailing-content` MUST have host-language comment closing delimiters stripped (e.g., ` -->` in HTML comments, ` */` in C-style block comments) before being stored as the `comment` field. Applies the same host-syntax removal as FR11.2 mandates for declarative marker bodies. The comment field carries authored content only, never host comment syntax. Affects single-line `@scry.bind` markers hosted inside HTML or C-style block comments.
- Added Tests 23–24 covering HTML and C-style comment closer stripping.

## [1.0.3] - 2026-05-15

### Changed

- FR4: `implements` and `supersedes` fields are now formally specified as arrays (`[]` default), not scalars (`null`). Conforming parsers MUST reject scalar values for these fields. Aligns spec with both reference implementations (scry-parse-ts v1.0.6, scry-parse-py v1.0.6) which already enforced array form.

## [1.0.2] - 2026-05-15

### Clarified

- FR11.7: added a non-normative note on host-language string-literal exclusion, distinguishing parsers that declare host-language support (expected to exclude that language's string literals) from pure-markdown parsers (conformant without host-language detection).
- FR11.7: added a normative "Behavior on match" clause — marker syntax inside an inert region MUST produce zero records and MUST NOT emit diagnostics, regardless of syntactic completeness.

No conformance change; both clarifications document already-implemented reference behavior.

## [1.0.1] - 2026-05-15

### Added

- FR11.7 (Inert Context Detection): parsers MUST NOT extract markers from fenced code blocks or inline code spans; SHOULD NOT extract from host-language string literals. Codifies behavior already implemented in scry-parse v1.0.4.
- Tests 20–22 covering inert-context detection.

## [1.0.0] - 2026-05-14

### Added

- Initial release of scry-spec.
- Marker taxonomy: `@scry.entry`, `@scry.anchor`, `@scry.bind`.
- Two semantic categories: declarative markers and binding markers.
- 14 functional requirements (FR1–FR14) covering syntax, parsing, references, kinds, statuses, relationships, and soft references.
- Baseline kinds: design, pattern, spec, lesson, internal, task, milestone, report, audit, research, code.
- Baseline statuses: draft, active, deprecated.
- Loose-mode and strict-mode reference resolution.
- Comment field on bindings (single-line or block form).
- Soft references explicitly defined as out-of-scope formal references.

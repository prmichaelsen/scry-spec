# Proposal: a top-level `lifecycle` field, and `status` as a fixed enum

This is a proposal for scry-spec v2.0.0. It is a breaking change and it
is open for review; nothing here is adopted until the maintainers merge
it. The spec text is in [v2.0.md](v2.0.md): FR9 (Status), FR9.B
(Lifecycle), the revised `goal` kind semantics in FR8, the Migration
and Compatibility section, and Tests 30 to 34.

It was written by the maintainers of reflection, a consumer of scry
that has 23,217 markers in one index (counted 2026-12-18).

## 1. The use case

Markers for task, decision, spec and opinion documents each describe a
thing that has its own workflow, separate from whether the document is
current. Sample values per kind, from reflection's use:

| Kind                        | Workflow values                                |
|-----------------------------|------------------------------------------------|
| task, deliverable           | `open`, `in_progress`, `blocked`, `done`, `cancelled` |
| design, decision document   | `proposed`, `open`, `decided`, `rejected`      |
| research, opinion           | `open`, `answered`                             |
| spec                        | `proposed`, `accepted`, `implemented`          |

The vocabulary is per kind and open, in the same way `kind` is open
(FR8): the spec names no required values and parsers do not error on
unknown ones. A consumer defines the words for the kinds it writes.
The table above is a non-normative sample in the spec.

Consumers that need these values are dashboards (a list of open
tasks), ledgers (closed deliverables), and agents that ask "which
designs are decided?" before acting.

## 2. Evidence of misuse today

v1.3.2 says `status` is not for workflow state (FR9 scope
clarification), but it gives writers no other place. Reflection's index
shows what happened. Counted with `scry_sql` on 2026-12-18:

- 23,217 markers, 24 distinct `status` values.
- 22,103 are `active`, 207 `draft`, 66 `deprecated`, 9 `superseded`.
- 832 markers (3.6%) hold something else. `complete` alone is 751;
  then `skip` (17), `closed` (13), `ephemeral` (13), `done` (7),
  `stale` (7), `archived` (6), `final` (5), `parked` (2), and one each
  of `abandoned`, `blocked`, `completed`, `frozen`, `met`, `proposed`,
  `ready`, `rejected`, `retired`, `seed`, `withdrawn`.
- By kind: 767 are reports, 22 code, 10 designs, 10 tasks, 6 lessons,
  3 audits, 14 others.

These are workflow words written into the only field that every marker
has. The writers were following v1.x FR9, which allows custom values.

## 3. How it pairs with `status`

`status` answers "is this document current?" and `lifecycle` answers
"where is the thing it describes in its own workflow?". They vary
independently. A design can be `lifecycle: decided` and later `status: superseded`.
Both facts stay true, and the marker still shows that the design was
decided before it was replaced.

| Document                 | `status`     | `lifecycle`   |
|--------------------------|--------------|---------------|
| Design being drafted     | `draft`      | `proposed`    |
| Design in force          | `active`     | `decided`     |
| Design replaced          | `superseded` | `decided`     |
| Task being worked        | `active`     | `in_progress` |
| Finished report          | `active`     | `done`        |

## 4. Why a separate field and not more values in `status`

With one field, each fact erases the other.
If `status` is overloaded with workflow words, setting `complete` will erase the knowledge that the document is current.
Replacing a decided design will erase `decided`.

The second cost is on readers.
Consumers cannot filter for current documents without knowing every workflow word that any writer has used.
In the index above, "current documents" would have to be a `status NOT IN (...)` list of 20 words, and it is wrong again the next time a writer invents a word.
With two fields, "current" is one predicate on a small fixed set, and workflow is one predicate on a per-kind set.

## 5. Why top level and not `extras`

`extras` (FR4.B) is for implementation-specific measurements: cost
pairs, benchmark results, counters. `lifecycle` is not
implementation-specific. Most kinds that have a workflow need it, and
different consumers need to read each other's values: a dashboard
filters on a state that another tool wrote.

Putting it in `extras` also has concrete costs. It is a JSON value
inside a column, so each backend has to know to extract it. Two
consumers can pick different keys (`lifecycle`, `state`, `phase`) with
no way to see the clash. Consumers writing `extras.lifecycle` today
(reflection does, as a stopgap) have no interoperable meaning for it.
A top-level field gets the same indexed-column treatment as `status`.

On goals: FR9's goal convention stores `draft` or `abandoned` in
`status` and computes `active`, `active-blocked` and `met` from
deliverables. Under this proposal `abandoned` moves to `lifecycle` and
`status` on a goal means what it means on every other kind. That removes
the v1.3.1 consumer warning that `status = 'active'` on goals always
returns 0 rows. It does not remove the computed states; they stay
view-computed. This is the part of the proposal that touches the
downstream `spec.goal`, so it is listed under open questions.

## 6. `status` as a fixed enum

`status` becomes `draft`, `active`, `deprecated`, `superseded`.
`superseded` is added because designs and decision documents already
use it and it pairs with `supersedes` (FR12). Parsers warn, not error,
on other values, and preserve them as-is. The custom-status extension
point of v1.x is removed.

This is the breaking part. A v1.x marker with `status: complete` was
conformant; in v2 it is non-conformant and warns. Adding `lifecycle`
alone would be a minor version.

FR9 includes a migration table. For example `complete`, `completed`,
`done`, `closed` and `final` become `status: active` with `lifecycle:
done`; `proposed`, `ready` and `seed` become `draft` with `lifecycle:
proposed`; `stale`, `archived` and `retired` become `deprecated`.

The reference parser scry-parse-py already warns on statuses outside
`draft`, `active`, `deprecated` (`BASELINE_STATUSES` in `consts.py`),
so the warning exists in practice; v2 makes it normative and adds
`superseded`.

## 7. Migration and compatibility

Full text is in the Migration and Compatibility section of
[v2.0.md](v2.0.md). In short:

- Markers carry no spec version, so a v2 parser applies v2 rules to all
  markers. v1.x markers are read and preserved; those with custom
  statuses warn. None is rejected on read.
- A v1 parser reading a v2 marker carries `lifecycle` through as an
  unknown field (scry-parse-ts documents that rule in `markers.ts`).
  One exception: a v2 goal with `status: active` fails a v1.3.1
  INV-GOAL-COMPLETION check, so parsers should be upgraded before goal
  markers are migrated.
- scry-parse-py and scry-parse-ts: add `superseded`, add `lifecycle` to
  the known fields, revise the goal check.
- scry index: add a nullable `lifecycle` column (the same migration
  pattern as the `extras` column) and index `(kind, lifecycle)`; read
  `extras.lifecycle` as a fallback until markers are rewritten.
- MCP surface: document the column, list the field in the mint schema,
  refuse non-enum `status` on new markers.
- Consumers rewrite markers with the FR9 table. In reflection's index
  that is 832 markers, mechanical apart from `skip`, `ephemeral` and one
  goal marked `met`.

This PR changes none of the parsers, the index or the MCP server.

## Open questions for reviewers

1. Should the goal change (section 5) be part of v2.0, or should goals
   keep `{draft, abandoned}` in `status` as a documented exception? The
   exception is simpler to ship and keeps `status` unlike every other
   kind.
2. Should the spec name a minimum cross-kind set (for example `done`),
   or stay fully per-kind? This draft stays per-kind.
3. Should `lifecycle` be indexed for full-text search? In the reference
   index `status` is not in `scry__doc_fts` either, so this draft asks
   only for the same column treatment as `status`.
4. Should the `skip` and `ephemeral` statuses become something in the
   spec, since they describe how the index treats a file? This draft
   drops them from `status` and gives no replacement.

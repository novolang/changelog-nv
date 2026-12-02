# Changelog

All notable changes to changelog-nv are recorded here. The format is
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this
package follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html)
with the pre-1.0 rule that a breaking change bumps the MINOR number.

## 0.1.1 — 2026-12-02

### Changed

- Internal: the document code calls `int.clamp(at, 0, n)` in place of the private `clamped`, at fourteen sites. The upper bound is always the length of a string, so the answers are those of the private function. No public signature and no answer changed.

This release requires novo 0.26.10 or later.

## 0.1.0 — 2026-10-12

The **implementation**.  0.0.3 published the signatures with `todo()`
bodies; every one of them is a body now.  `stability` moves from
`draft` to `experimental`, the `novo` floor to the `>= 0.20.2` this was
built and verified against, and the manifest's description loses its
interface-only tail.  Sixty-four tests over six suites pass, 98% of the
1186 instrumented lines under `src/` are covered by them, the remaining
fourteen regions are excused with a `cov: skip` marker naming a reason,
and every module is clean under the linter's checks.

### Added

- `tests/clogdoc_edge_tests.nv` — twelve tests, and the corpus is
  `../lsm-nv/CHANGELOG.md` itself, embedded verbatim because the
  publish shard runs these suites in a tree that holds this package
  alone and a test that opened the path would fail there.
  `parse(document(parse(text)))` equals `parse(text)` for a file another
  package in this repository wrote — em-dash dated headings, a
  `### Known` heading outside the six, bullets with no kind heading over
  them, multi-line bullets — and `promote` is pinned as a **splice**:
  every byte of the pending section, nested bullets and fenced code
  included, arrives at the release untouched, every other byte of the
  file stays where it was, and the whole growth is the two headings and
  one link line the release adds.  The suite also pins every heading
  form this tree writes, that the date is an **argument** rather than a
  clock (a `2035` release is one of the cases), and the three refusals
  that precede a write.
- `tests/clogsurface_tests.nv` — eight tests over the surface a
  **caller** builds by hand, which is what the oracle alone does not
  reach: every one of the seventeen findings and the six errors answers
  for itself with a sentence and, where it has one, a place; a document
  carrying all nineteen faults reports each one at the line and column
  it is on; a heading shape no writer here produces (a closing `#` run,
  trailing spaces, an en dash, an unterminated `[`, a file with no
  final newline); the three link fallbacks; the six kinds and the four
  bumps round-tripped by name; a commit message read for its body and
  its footers; a release assembled in memory rendered and spliced; and
  `add_entry` opening the section a document has not got.  Its last two
  cases pin the date rule in both directions: a document dated newest
  first has nothing to say about it, and a release dated before one
  below it is reported on the release whose date is the earlier one.
- **Five declarations the bodies needed**, each a reported gap in the
  0.0.3 interface rather than a convenience:
  - `clogdoc.ClogEntry.text` — the entry's own words, because an entry
    built from a commit by `clogrender.release_from_commits` has no
    document to be a byte range in.
  - `clogdoc.ClogSection.at` — where the section's `###` heading
    begins, which a finding needs to name its own line rather than its
    release's, and which `add_entry` needs to splice a new heading into
    the standard's order.
  - `clogdoc.ClogRelease.version_text` — the version as the heading
    wrote it, brackets off: `version: None` alone does not say whether
    a release is Unreleased or carries a version that did not parse, and
    a finding quotes what the document says rather than what this
    package made of it.
  - `clogdoc.ClogRelease.date_text` — the same for the date, whose text
    is what a finding quotes when it does not parse.
  - `clogcheck.ClogIssue.ClogVersionNotNewer` — `check_for_publish`'s
    third question, and deliberately not `ClogVersionOrder`: a document
    whose releases are out of order is untidy, and an Unreleased section
    whose version is not greater than one already cut is a release about
    to overwrite another.  Must-fix, which the first may not be.

### Changed

- `clogrender.heading_size` counted the `[YANKED]` marker as eight
  bytes.  It is nine — the space in front of the eight inside the
  brackets — so a caller that sized one buffer with `release_len` and
  copied with `release_into` came up a byte short of the bytes the same
  function wrote.  The edge suite's yanked case found it.
- `promote` reads the version that was newest **before** the cut off the
  document it was handed.  The spliced result already carries the
  release being cut, so asking that result for its latest version
  answers the version being cut itself; both non-`HEAD` spellings of a
  compare URL would have silently produced no link definition at all.
  `clogdoc.url_for` therefore takes `prev` as an argument, and the
  document the caller passed is the only place that knows it.

### Fixed

- **`clogcheck`'s date rule read its rule backwards.**  It reported a
  release whose date was *later* than the one above it, so every release
  below the first of a document already in the standard's order was
  flagged — this package's own `CHANGELOG.md` and `../lsm-nv/CHANGELOG.md`
  among them — while a document with a release genuinely dated before
  one below it was reported as clean.  The finding is now on the release
  whose date is the earlier of the two, which is what the variant's own
  comment and message say, and it is carried beside the date it came
  from, so a release with no date in between cannot lend it a name.  The
  oracle's fixtures never hold two dated releases in one document, so
  neither direction was pinned; two real files were what found it, and
  the supplementary suite now pins both directions.
- `clogdoc.add_entry` spliced a bullet onto the end of a file whose last
  line was never terminated, making two entries into one — the first of
  them silent, and the file still parsing.  The splice now supplies the
  newline it needs, and the case is pinned in the surface suite, which
  is what found it.

### Known

- Fourteen lines under `src/` are branches no input reaches, each with a
  `cov: skip` marker naming its reason: match fallthroughs and walk skips
  for nodes the same parser had already produced or checked, clamps for
  offsets this package computed itself, a definition's whitespace skip
  and the slice after a `<` no `>` closes, the empty span `replace_span`
  cannot be handed, a dot `ordered_marker` has already found, the
  trim-first order `parse_subject` relies on, and a tail `all_trailers`
  has already read.
- **An inline `!`-unwrapped `Result` leaks an object under 0.20.2, and
  every date in the supplementary suite is bound to a `let` for it.**
  `tests/clogdoc_edge_tests.nv` passed every assertion and failed the
  run — two leaked objects at each `civil.date(…)` used as a
  sub-expression, and none for the same value bound first.  Filed as
  `bugs/an-inline-unwrapped-result-leaks.md`, with both probes and the
  A/B measurement; the workaround is one `let` per unwrap site.
- **The open codegen defect 0.0.1 records still stands.**  Comparing a
  `?ClogRelease` against `None` reaches a phi LLVM refuses, so
  `tests/clogcheck_tests.nv` keeps the filing's documented `match`
  workaround; the oracle suites are not edited, and the bodies avoid
  the shape rather than working around it.
- **`novo pkg publish` does not enforce a changelog rule today**, and
  this package is the call that would: `clogcheck.check_for_publish` is
  the three questions in one, and no publish gate asks it yet.

This release requires novo 0.23.0 or later.

## 0.0.3 — 2026-09-28

The dependency ranges move to the dependencies' current releases.  A
pre-1.0 caret range admits only the release it names, so the old
ranges held this package on interface releases, and a program could
not take this package beside those packages' current releases.  No
signature in this package changed.

- calendar-nv: `^0.0.2` to `^0.2.0`.
- markdown-nv: `^0.0.1` to `^0.1.0`.

## 0.0.2 — 2026-09-15

README rewritten to the package README style guide (docs/writing-a-readme.md); no change to the interface.

## 0.0.1 — 2026-09-11

The **interface**: every signature and every effect row, and no bodies.
`stability = "draft"`, and the release is recorded `implemented = false`.

### Added

- `clogdoc` — `ClogRelease` with an optional version, the six closed
  kinds, entries as byte ranges into the document, the link
  definitions, and the three edits: `promote`, `add_entry`, `set_link`.
- `clogconv` — the Conventional Commits parse with both spellings of a
  breaking change, and `ClogMap` as a value with `unmapped_types`
  beside it.
- `clogbump` — `bump_of` for the commits alone and `next_version` for
  the answer under the pre-1.0 rule, with `bump_at_least` for the
  breaks no commit message mentions.
- `clogrender` — `*_into` / `*` / `*_to<W: Write[e]>` for the document
  and for one release, the heading alone, and `release_from_commits`.
- `clogcheck` — sixteen findings with a severity each, and
  `check_for_publish`, the three questions a publish asks in one.
- `clogerr` — the six things that are not a changelog at all.

### Known

- **Unreleased is a release with no version**, which is what makes
  `promote` a two-field change and what lets the same check and the
  same renderer serve both.
- **The commit-type mapping is a value**, because neither standard
  defines one and a hard-coded mapping drops a project's own types
  silently; `unmapped_types` is the call that reports it before the
  changelog is written.
- **`next_version` takes the current version**, because below 1.0.0 a
  breaking change is a minor bump and a function over commits alone is
  answering half the question.
- **`check` cannot fail.** A non-conforming changelog is the answer,
  and `ClogSeverity` splits what a consumer will read wrongly from what
  is merely untidy — so a publish gate can be turned on for a project
  that already has a file.
- Three `core` dependencies, each for a type that crosses the boundary:
  semver-nv for the version, calendar-nv for the date, markdown-nv for
  what counts as a heading.
- **`@tier(embedded)` is not claimed**, and the README says why.
- **`novo pkg publish` does not enforce a changelog rule today.** The
  README names the finding and the call that would.
- **An open codegen defect was hit and not designed around.** Comparing
  a `?ClogRelease` against `None` emits a phi LLVM refuses, because the
  payload carries optionals of its own; the type stayed as it is, the
  suite uses the filing's documented `match` workaround, and the
  sighting went on the filing.
- The scaffold's `src/changelog.nv` was dropped for six prefixed
  modules.

### Design notes

- `docs/publishing.md` has no Changelog section. The rules are spread
  across "What ships" (the allow-list) and "Choosing the version"
  (record the answer), and neither is checked at publish time.
  `clogcheck.check_for_publish(doc, cutting)` is the call that would
  check all three: the document conforms, the Unreleased section
  carries something, and the version being cut is greater than every
  version already in the document.
- `docs/releases.md` is a changelog in a different shape: prose
  bullets under `##` headings rather than six kinds under `###` ones.
  Adopting this package for it means either moving that file to the
  standard's shape or growing a second document profile here.
- The clock is the one tension with the `core` layer, and it resolves
  the way sarif-nv's did: `promote` takes the date as a parameter.
  calendar-nv would not have helped, because it has no clock either.
  The dependency is for the type and the comparison, not for "now".

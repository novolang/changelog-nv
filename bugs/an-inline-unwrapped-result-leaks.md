---
package: changelog-nv
title: An inline `!`-unwrapped Result temporary leaks an object, and a bound one does not
slug: an-inline-unwrapped-result-leaks
status: open
discovered: 2026-10-12
fixed:
version: 0.1.0
toolchain: 0.20.2
platform: linux/x86_64
fixed_in:
class: leak
refs: []
upstream:
related: []
area:
discovered_during: changelog-nv-0.1.0-implementation
duplicate_of:
tracker:
---

# An inline `!`-unwrapped Result temporary leaks an object, and a bound one does not

## Symptoms

A `@test` function that passed every assertion exits 23 and the run
reports leaked objects:

```
── novo --leak-check: LEAKED objects ──
   tag        allocs      reclaims        leaked
    61            26            25             1
  1003            26            25             1
novo --leak-check: 2 object(s) leaked — exit 23
  ✓ test_probe_l_inline_date_not_in_optional
```

`NOVO_DUMP_STRUCT_TAGS=1` names tag 61: `struct CivilDate`.  Tag 1003 is
not in the type dump at all, so it is an internal allocation and not a
type of the program's.

One leaked `CivilDate` per unwrap site, and one more object beside it.

## Repro

Two test functions, differing only in whether the unwrapped `Result` is
bound to a `let` first:

```novo
use std.list
use std.test
use civil

@test
fn test_inline() [io]
    let dates = [civil.date(2026, 1, 1)!]
    test.assert(list.len(dates) == 1)

@test
fn test_bound() [io]
    let day = civil.date(2026, 1, 1)!
    let dates = [day]
    test.assert(list.len(dates) == 1)
```

The two functions were written into one file under `tests/` of this
package (the probe was deleted after the measurement), and run
separately:

```
$ novo test --run test_inline tests/<the probe>.nv
novo --leak-check: 2 object(s) leaked — exit 23
  ✓ test_inline

$ novo test --run test_bound tests/<the probe>.nv
  ✓ test_bound
```

expected: both runs are clean, or both leak the same amount
instead: the inline one leaks two objects per unwrap, the bound one
nothing.

The same split appears in every other shape measured, on novo 0.20.2,
linux/x86_64:

- `test.assert(r.date == Some(civil.date(2026, 1, 1)!))` — leaks;
  `let when = civil.date(2026, 1, 1)!` then
  `test.assert(r.date == Some(when))` — clean.
- `test.assert(day == Some(civil.date(2026, 1, 1)!))` — leaks.
- `let dates = [civil.date(2026, 1, 1)!]` — leaks.
- `test.assert(semver.parse("1.2.3") != None)` — clean, so an inline
  `Result` that is NOT unwrapped is not the trigger.
- `test.assert(r.version == Some(v1()))`, a plain call in a `Some(...)`
  — clean, so an inline temporary of a type is not the trigger on its
  own.
- `test.assert(r.date != None)` where `r` is a local — clean.

## Cause

Not established.  The shape is: the value produced by a postfix `!` used
as a sub-term of a larger expression is never released, while the same
value bound by a `let` is.  `CivilDate` is a struct of three `Int`s, and
what the second leaked object is has not been identified.

## Workaround

Bind the unwrapped value before using it.  Every `civil.date(…)` in
`tests/clogdoc_edge_tests.nv` is bound to a `let` for this reason, and
the comment at the first site says so; `tests/clogdoc_tests.nv` binds
its date for reasons of its own and was clean by accident.

A caller cannot see this from the source, because both spellings are
correct novo and only the leak checker separates them — the first
version of that suite passed every assertion and failed the run.

## Fix

(Filled in when `status` becomes `fixed`.)

## History

- 2026-10-12 — filed

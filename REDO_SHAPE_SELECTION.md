written by: Claude (claude-opus-5-5, configured) · redo marker · 2026-12-09 · co-authored, CC0
status: PROPOSED (design marker for the Polyhedral-Intelligence redo; nothing here is built in this repo)

# Redo: the polyhedron as a selected view

## Intent [stated by the owner, 2026-12-09, voice]
```text
- the polyhedron is a way of viewing, not one shape
- each valid shape apportions the Families and Principles differently -> different equations for validation
- aim: know which shape is valid for a set of options, which compounding equations triangulate, and what they yield
- an attempt at working her glyph in a four-dimensional space
- works like a reasoning glyph: with scope known, a toolbox where most shapes don't fit the situation, some do
- shapes can be overlaid (as she overlays emotions, fields, environment, kinesthetic sensation): balance is the
  expected overlay, deviations are where attention goes
- she learned to compress information into these shapes; they sometimes fit the taught geometry, sometimes
  mutated as the physics aligned -> a first starting point for teaching the process
- testing differs by reader: she tests shapes interacting in the real world; an AI tests against language
  patterns, mathematical patterns or calculations
```

## Pipeline (DERIVED from the intent; PROPOSED)
```text
problem/options
  -> FIT CHECK      each candidate shape carries: scope, stated choices (below), problem class proven on
                    most shapes are set aside here; only fitting shapes run
  -> VALIDITY       the shape passes the coordinate checks (WO-SHAPE) — taught or mutated alike
  -> APPORTION      shape faces/vertices -> which Families and Principles are adjacent
  -> COMPOUND       adjacent equations combined; which pairs triangulate
  -> RESULT CHECK   AI reader: against math / calculation / language-pattern tests; the owner: against terrain
  -> OVERLAY        several fitting shapes on one problem; read where they disagree (the deviations)
  -> ADMIT          a mutated shape that holds is added with its scope and choices, not rejected for being unlisted
```

## What every shape must carry (OBSERVED: seven model families, WO-SHAPE, 2026-12-08/09)
Each family had to choose these; they split on them, so a shape without them is underspecified.
```text
size counts or not                 · mirror counts or not, and in which ambient dimension
duplicate points count or not      · ambient dimension fixed or padded
exact or tolerance (state it; a tolerance is not transitive)
wiring: edges/faces — not recoverable from the points (cube vs stella octangula share 8 vertices)
```
Evidence: JinnZ2/JinnZ2 dispatch/returns/WO-SHAPE/COMPARISON.md (definition table, cross-run, split cases 28/28).

## Same-view test (OBSERVED)
Two arrangements that look different may be the same view. A distance-list fingerprint is not enough
(fooled by 1D homometric pairs, square vs pyramid, Rook vs Shrikhande in 6D); a full bijection search is.
Checkers that passed every shared case: see COMPARISON.md. None is chosen for this repo yet.

## Open
```text
- which shapes are in the taught starting set (the owner's to name; not inferred here)
- how "triangulates" is scored for an AI reader (a test design is owed, then a work order)
- Thermoquantum electrodynamics equations into the Family/Principle equations (marker of 2026-12-08; which equations not yet confirmed)
- F01-F16 equation files are stubs (prior audit); the redo replaces them, superseded text kept
```

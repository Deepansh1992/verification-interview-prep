# Assertions and constraints

All questions are original practice exercises. State clock, reset, sampling, and protocol assumptions before coding.

## AC-01 — Easy: bounded response
Write an SVA property that requires a response 1–4 cycles after an accepted request, disabling on reset. Define whether overlapping requests and one response satisfying multiple attempts are allowed.
**Grading points:** implication timing, range, reset semantics, overlap and non-vacuous tests.

## AC-02 — Tricky: stability under backpressure
Write a property for valid/data stability until a valid/ready handshake. Explain what happens when ready is already high and what reset does.
**Grading points:** sampled clock semantics, correct termination, valid and data stability, reset.

## AC-03 — Hard: overlapping protocol obligations
Multiple requests can be outstanding, each with a tag. Explain whether a simple temporal assertion is sufficient to enforce one-to-one response matching, then design a suitable assertion plus support logic or checker.
**Grading points:** per-attempt state, tag capture, uniqueness, response consumption, reset and timeout.

## AC-04 — Medium: legal random burst
Write constraints for a burst length in 1–16 and aligned start address such that the transfer does not cross a 4 KiB boundary. Specify byte count per beat and integer widths.
**Grading points:** alignment, boundary calculation, width/overflow, satisfiability and edge tests.

## AC-05 — Tricky: distribution and implication
Generate packet types with a desired weighted distribution and constrain payload length by type. Explain the difference between implication and equivalence in constraints and how `dist` weights ranges.
**Grading points:** legal syntax, `:=` vs `:/`, intended conditional behavior, coverage and `randomize()` failure.

## AC-06 — Hard: unique randomized layout
Randomize a fixed-size set of nonoverlapping memory regions with aligned starts and variable lengths inside a bounded address space. Avoid arithmetic overflow and explain solver scalability and infeasible configurations.
**Grading points:** pairwise nonoverlap, alignment, end bounds, width, satisfiability and practical solver strategy.

## AC-07 — Tricky: less-used SVA constructs
Compare `$past`, `$rose`, `throughout`, and `first_match` using small meaningful examples. Explain initial-history, vacuity and multiple-match pitfalls.
**Grading points:** sampled values, history validity, sequence semantics, coverage and test cases.

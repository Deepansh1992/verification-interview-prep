# SystemVerilog

All questions are original practice exercises.

## SV-01 — Easy: assignment timing
Predict values after a clock edge when two clocked processes exchange variables using blocking assignments, then nonblocking assignments. Explain races and how to sample results reliably.
**Grading points:** scheduling regions, nondeterministic blocking order, NBA updates, sampling.

## SV-02 — Tricky: fork and loop variables
Write a loop that starts four concurrent workers, each printing its own index after a delay. Explain variable lifetime, fork/join variants, and when the parent proceeds.
**Grading points:** automatic per-iteration capture, scheduling, joining and safe termination.

## SV-03 — Medium: polymorphic copy
Implement a base transaction and derived transaction with a deep-copy operation. Show why assigning or shallow-copying a class handle can corrupt a queued transaction.
**Grading points:** handles, dynamic type, nested objects, copy contract and tests.

## SV-04 — Tricky: four-state logic
Compare `==`, `===`, `==?`, and `inside` for values containing X/Z. Explain how each can affect a checker, and define an explicit unknown-value policy.
**Grading points:** operator semantics including wildcard direction, unknown propagation, policy and simulator/standard assumptions.

## SV-05 — Medium: queue and associative array
Use an associative array of queues to track outstanding requests by ID. Implement insert, pop and cleanup, including missing keys and empty queues.
**Grading points:** key existence, queue operations, cleanup, type declarations, error paths.

## SV-06 — Hard: event scheduling
A driver sets a signal and monitor samples it on the same positive edge in separate processes. Explain how races arise and propose a clocking-block-based interface contract with suitable input/output skew.
**Grading points:** scheduler, sampling vs driving, explicit skew, reset, demonstrable behavior.

## SV-07 — Tricky: less-used language features
Explain practical verification uses and limitations of `unique`/`priority` case, streaming operators, and `std::randomize` with inline constraints. Give a small example and a pitfall for each.
**Grading points:** correct semantics, widths and packing order, randomization failures, no overclaiming tool support.

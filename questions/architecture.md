# Architecture, debugging, and interview practice

Questions are original practice exercises unless otherwise attributed.

## ARCH-01 — Medium: verification plan
Given a FIFO with parameterized depth, asynchronous reset, independent read/write enables, and full/empty flags, propose a verification plan with a reference model, assertions, coverage, corner cases, and a signoff argument.
**Grading points:** precise clock/reset assumptions, boundary and simultaneous operations, coverage, error policy, end-of-test.

## ARCH-02 — Hard: address translation
Design a verification strategy for a generic multilevel address translator, including permission checks, faults, invalidation, concurrent requests, and a reference model. Clearly identify assumptions.
**Grading points:** mapping model, ordering/invalidation, fault injection, coverage, concurrency and diagnostics.

## ARCH-03 — Medium: elusive failure
An intermittent mismatch appears only after a reset during concurrent requests. Describe a reproducible debugging workflow, experiments to separate DUT and testbench causes, and the final regression test.
**Grading points:** seed and artifacts, timeline, reset contract, transaction ownership, minimal reproduction and regression.

## ARCH-04 — Hard: coverage closure
Functional coverage is high but a rare error recovery scenario never occurs. Describe how to identify why, target stimulus safely, assess whether the hole is legal, and distinguish coverage closure from verification completeness.
**Grading points:** reachability, constraints, targeted fault injection, cross coverage, checking, evidence.

## ARCH-05 — Easy: project story
Choose a real project and explain the design goal, your specific contribution, a difficult bug, how you investigated it, and the measurable outcome. Do not invent details or disclose confidential information.
**Grading points:** ownership, technical depth, clear evidence, decision tradeoffs, concise narrative.

## ARCH-06 — Medium: review a checker
A checker compares outputs only when both expected and actual queues are nonempty and prints a final pass. Identify ways it can falsely pass and describe specific tests that expose each problem.
**Grading points:** unmatched transactions, timeouts, resets, comparison failures, test completion and diagnostic counts.

## ARCH-07 — Hard: numerical datapath verification
Plan verification for a generic signed integer multiply-accumulate pipeline. Choose and state widths, rounding or truncation rules, latency, throughput, reset and overflow behavior. Design a reference model, directed corner cases, coverage and an approach for diagnosing mismatches.
**Grading points:** independent numerical model, signedness and width, boundary values, pipeline timing, backpressure, reset, coverage and diagnostics.

## ARCH-08 — Medium: regression triage script
Write a script in a language of your choice that reads a text regression log from standard input, groups failures by test name and seed, and prints deterministic counts. Specify the log format, handle malformed lines and an empty log, and describe tests.
**Grading points:** parsing contract, correctness, missing fields, reproducible output, complexity and tests.

## ARCH-09 — Hard: hardware-only intermittent failure
How would you investigate an intermittent timing or signal-integrity problem that occurs on hardware but not in simulation?
**Grading points:** reproduction and observability, clocks and resets, voltage and temperature variation, measurement limitations, isolation of hardware versus RTL causes, and regression.
**Source:** User-supplied question; public source not independently verified.

## ARCH-10 — Medium: validating changes on a constrained device
What tests would you run before trusting a firmware or RTL change on a resource-constrained device?
**Grading points:** change impact and requirements, functional and negative tests, resource limits, timing and power, hardware integration, regression, and rollback criteria.
**Source:** User-supplied question; public source not independently verified.

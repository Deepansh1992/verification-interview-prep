# Scoreboards and checkers

Original practice questions; grading points are for evaluating an attempt, not complete solutions. Assume SystemVerilog/UVM unless stated otherwise.

## SB-01 — Easy: in-order stream
Implement a UVM scoreboard for input and output transaction streams, with exactly one expected output per input, in order. Specify how the expected value is calculated, how transactions reach the scoreboard, what happens for an unexpected output, and how you detect missing outputs at end of test.
**Grading points:** analysis connections, transaction ownership, reference model, queue underflow, comparison and useful diagnostics, end-of-test accounting.

## SB-02 — Tricky: transaction reuse
A monitor reuses the same transaction object for every `analysis_port.write()`. Your scoreboard queues the handle. Explain the failure and write the receiving code that preserves the sampled values.
**Grading points:** handles vs copies, clone/copy implementation and type checking, mutable nested fields, ownership contract.

## SB-03 — Medium: out-of-order completion
Design and implement matching for requests and responses with IDs. Responses can arrive out of order across IDs, but remain ordered within an ID. IDs may be reused after completion. Detect duplicate, unexpected, missing and malformed responses.
**Grading points:** per-ID queues, lifecycle and reuse, reset, comparison, unmatched responses and completion checks.

## SB-04 — Hard: split response and backpressure
Write a checker for requests producing multiple response beats, possibly interleaved by ID, under arbitrary backpressure. Define the sampling handshake, legal beat order, completion condition, timeout policy and reset handling. Design at least six directed tests.
**Grading points:** only accepted handshakes counted, per-ID state, final-beat checks, overflow/duplicate/missing beats, timeout assumptions, reset and tests.

## SB-05 — Tricky: same-cycle events
An input request and matching output response can both be accepted on the same clock edge. Two monitors independently publish transactions in nondeterministic order. Design a scoreboard that neither reports a false unexpected response nor masks a real one.
**Grading points:** explicit timing contract, deterministic event ordering or deferred matching, bounded wait, true orphan detection, zero-latency and reset tests.

## SB-06 — Long: memory reference model
Implement a sparse byte-addressed memory reference model and scoreboard for reads and writes with byte enables. Define endianness, uninitialized bytes, overlapping writes, reset semantics, same-cycle read/write ordering, response ordering and errors. Include tests and diagnostic output.
**Grading points:** explicit model contract, masked updates, addresses and alignment, unknown values, concurrency, error policy, end-of-test and directed tests.

## SB-07 — Hard: retry and cancellation
Create a checker for tagged requests that may be retried, canceled, or completed. Define legal state transitions and precisely when an ID becomes reusable. Include duplicate completions, late responses, retry limits and reset.
**Grading points:** state machine, ordering, unambiguous ID reuse, cancellation races, timeout and negative tests.

## SB-08 — Medium: debugging a hang
The scoreboard uses blocking `get()` calls to fetch one expected and then one actual transaction. The test hangs after reset. Diagnose plausible causes and propose an implementation and a termination strategy.
**Grading points:** independent arrival rates, reset flushing, shutdown coordination, unmatched accounting, no lost transactions or infinite waits.

## SB-09 — Hard: tagged accumulation checker
A pipelined unit accepts signed operands and a tag on each valid/ready input handshake. It accumulates products for each tag and emits a result when an accepted input has `last` set. Responses may be reordered across tags; no tag is reused until its result is accepted. Define operand and accumulator widths, overflow behavior, output handshake and reset semantics, then implement a checker and targeted tests.
**Grading points:** explicit arithmetic contract, per-tag state and completion, handshake-only sampling, output matching, reset, overflow and end-of-test accounting.

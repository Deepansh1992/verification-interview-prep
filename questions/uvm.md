# UVM

All questions are original practice exercises.

## UVM-01 — Easy: analysis flow
Sketch how a monitor sends transactions to two subscribers, including a scoreboard. Explain whether `write()` blocks and whether subscribers can safely modify the same object.
**Grading points:** analysis port connections, function semantics, shared handles, copying.

## UVM-02 — Medium: two inputs to a scoreboard
Implement two independent analysis inputs, one for expected and one for actual transactions, using either analysis FIFOs or appropriately declared analysis implementations. Explain ordering and ownership.
**Grading points:** legal UVM declarations, connections, concurrent collection, comparison and end-of-test.

## UVM-03 — Tricky: configuration
An agent unexpectedly runs active in one environment and passive in another. Diagnose configuration scope and timing using `uvm_config_db`; describe how to make failures visible.
**Grading points:** set/get timing, instance patterns, precedence, default behavior, diagnostics.

## UVM-04 — Hard: objections and draining
A test drops its objection when the last sequence ends but the DUT still has outstanding responses. Propose a safe completion and timeout strategy, explaining objection ownership and why a fixed drain time alone is insufficient.
**Grading points:** completion contract, scoreboard quiescence, timeout, reset and phase termination.

## UVM-05 — Medium: factory overrides
Describe type and instance overrides and build a small example where a base driver is replaced only for one agent. Explain how to diagnose an override that does not take effect.
**Grading points:** factory creation, instance paths, timing, type compatibility, debugging.

## UVM-06 — Tricky: lesser-used APIs
Explain `try_next_item` versus `get_next_item`, and `try_get` versus blocking `get` on a TLM FIFO. Describe a realistic pitfall with each and how item completion works.
**Grading points:** blocking behavior, null/empty handling, sequencer handshake, starvation and termination.

## UVM-07 — Long: reusable environment
Design a reusable UVM environment for a request/response interface supporting active and passive modes, multiple agents, randomized stimulus, coverage, a reference model and out-of-order matching. Explain reset and test completion.
**Grading points:** component boundaries, data flow, configuration, scoreboarding, coverage, reusable tests and diagnostics.

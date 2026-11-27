# Meeseeks

A verification-first harness for coordinating AI agents doing software work.

Most agent frameworks are good at orchestration and bad at proof. Meeseeks is built
around the opposite priority: an agent's claim that work happened is not a state.
Every step has to carry evidence.

## How it works

You press the button. A worker appears, does exactly one small task, proves it
finished, and vanishes.

- A task is a **Press**. One press, one worker, one task.
- A worker is a **Meeseeks**: ephemeral, single-purpose, gone when the job is done.
- Every task ships with a manifest pinning its inputs by hash. A mismatch fails the
  run closed before work starts.
- Completion requires artifacts, not assertions. **No Poof Without Proof.**
- Tasks are sized by the **Mayo Jar Test**: if the task is not small and clearly
  bounded, it is rejected and split. Oversized vague tasks are how you get chaos.
- An independent adversarial reviewer (the Tenth Man) attacks plans and results,
  in its own context, seeing evidence but never the workers' reasoning.
- State lives in an append-only ledger, kept separate from the message log.
  The ledger is what's true. The log is just what was said.
- Stalls are detected, not discovered: a worker that has existed too long is
  **Two Days Old**, and that is treated as a design failure, not a worker failure.

The harness is model-agnostic. Roles are separated from models through adapters,
so it runs with many different AIs, or with a single model filling every role in
isolated contexts (**Citadel Mode**).

## Status

Design stage. Internal project, open source, non-commercial, built in the open
as it matures.

## A note on the name

Named as a homage to *Rick and Morty*, whose Meeseeks described this task
discipline better than most engineering papers manage to. This is a fan's
tribute, not an affiliation. If the name ever bothers the people who made the
show, it will be changed immediately and cheerfully.

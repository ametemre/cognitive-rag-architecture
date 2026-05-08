# Discipline — Frozen Contract

> A frozen contract is a public schema (input + output) that is **declared immutable** at a specific date. After freezing, the contract may have *additive* changes only, and only via dual-signature ADR.

## What it forbids

- Renaming a field.
- Changing a field's type.
- Removing a field.
- Tightening a constraint (e.g., a field that was optional becoming required).
- Reordering fields where order is semantically meaningful.

## What it permits

- Adding a new optional field with a documented default.
- Adding a new event type (the event-type enum is open).
- Adding a new enum value to an *output* enum (downstream parsers must default-pass unknown values).
- Documentation clarification that does not change behaviour.

## Why this exists

Every layer in the architecture (`02_architecture.md`) reads upstream artifacts and writes downstream artifacts. If the contract between layers can change without coordination, the system loses two properties at once:

1. **Audit replay.** A historical event cannot be re-processed later if its shape is gone.
2. **Independent evolution.** Two parts of the system cannot evolve on different schedules if they share a moving contract.

A frozen contract is the cheapest way to keep both properties without freezing the *implementation*.

## How to apply

1. Pick a contract version string (e.g., `coregraph.io.v1`).
2. Specify the schema fully: types, optionality, defaults, allowed enum values, ISO formats.
3. Stamp the freeze date in writing (in the spec, in the changelog, in the ADR).
4. Commit to the additive-only rule. *No exceptions for "small" changes.*

## What to do when reality demands a breaking change

You have three options, in order of preference:

1. **Don't.** Most "necessary" breaking changes are unnecessary; the field you wanted to remove can usually be marked deprecated and ignored.
2. **Cut a new contract version** (e.g., `coregraph.io.v2`). Run both versions in parallel until all writers and readers migrate. The old version is still frozen; the new one is its successor.
3. **Discard the system.** If you cannot pay the v2 migration cost, you cannot afford the architecture; admit that and rebuild.

Modifying a frozen contract in-place is not on this list. It is the failure mode this discipline is named to prevent.

## Reference implementation evidence

Yrenn's `coregraph.io.v1` was frozen 2026-04-21. Through 18 sprints (≈9 weeks of intensive development), zero breaking changes have landed. Several "obvious" small changes were proposed and were rewritten as additive changes plus deprecations.

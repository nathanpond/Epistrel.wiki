# Architecture

This page is the as-built picture through M5. The full design, including parts not built yet, is [`docs/02-technology-architecture.md`](https://github.com/nathanpond/Epistrel/blob/main/docs/02-technology-architecture.md). The reasoning behind each decision is in the [ADR log](https://github.com/nathanpond/Epistrel/blob/main/docs/05-adr-log.md) (173 entries so far, append-only).

## Two layers in one service

Epistrel is a FastAPI service (`src/epistrel/api`) over two layers:

- **Engine Core** (`src/epistrel/core`) is the deterministic layer: the event log, projections, canon, memories, beliefs, visibility, retrieval, commit and erasure. It makes no model calls.
- **The Orchestrator** (`src/epistrel/orchestrator`) runs turns: it assembles prompts, calls models through the Model Access Layer (`orchestrator.models`), and hands the results to Core to verify and commit. Background workers (`orchestrator.jobs`) own every timer and sweep.

`epistrel.core` may not import `epistrel.orchestrator` or `epistrel.api`; `uv run lint-imports` enforces this in CI (the `core-does-not-import-orchestrator-or-api` contract in `pyproject.toml`).

The only infrastructure is PostgreSQL 16 with pgvector; migrations are Alembic, under `migrations/versions`. Models are external: the transport is the `openai` SDK against any OpenAI-compatible endpoint (ADR-150), and no model runtime may be a runtime dependency (`check-deps`).

## The event log is the truth

Every change is an event, appended as part of an operation (`core.events`). Everything else, including transcripts, canon, memories and beliefs, is derived from the log and can be rebuilt from it. Only four things remove events: erasure, opt-in compaction (planned for M7), audit-record retention expiry and whole-story deletion. Erasure and compaction leave markers. Undo, regenerate, truncate and fork never hard-delete; they move the story's timeline instead.

Concurrent turns are made safe by optimistic revalidation rather than locks (`core.concurrency.run_with_revalidation`). A turn records the keyed reads its result depends on. If a concurrent change touches one of those reads before commit, the whole turn is regenerated instead of committing a stale result.

## Engine profiles: Lite and Structured

A story runs under one engine profile: a versioned set of capability modules and dials, layered as deployment defaults, then the profile, then the story's overrides. Two profiles are seeded. Their full step-by-step guarantees are in [`docs/guarantees.md`](https://github.com/nathanpond/Epistrel/blob/main/docs/guarantees.md), generated from `epistrel.core.profiles.guarantees.GUARANTEES`.

**Lite** (`orchestrator.lite.pipeline.respond`) is one generation call per turn, plus guardrail checks when the story's rating requires them. Its context is the rating guidance, instructions, pinned memories, a rolling summary and recent messages. It has no knowledge separation between characters, no audience filtering and no verification of the reply.

**Structured** (`orchestrator.structured.pipeline.respond`) runs plan → render → detect → verify → repair → compose → commit:

- **Memory and retrieval (M4).** Memories come in tiers, with consolidation (`core.memory`). Retrieval is hybrid lexical and vector, filtered by the reading character's viewpoint (`core.retrieval`).
- **Propositions and canon (M4).** Claims are normalized into propositions and checked against a bitemporal canon (`core.canon`), which records both when a fact is true in the story and when the engine learned it.
- **Verification and repair (M4).** The claims detected in a reply are verified against the record (`orchestrator.verify`). A failure goes through a repair ladder (`orchestrator.repair.ladder`) before the turn's single commit. Only detected claims are checked; the guarantee says nothing about the rest of the prose.
- **Character knowledge (M5).** Each modeled character has its own knowledge partition (`core.epistemic`). Whether a viewpoint may read a record is decided by its visibility scope alone: `objective`, `public`, `engine` or a list of characters (ADR-167, `core.visibility`). Beliefs are a derived table written only through one function, `core.epistemic.transitions.transition` (ADR-168), so a false belief and a lie are recorded coherently.
- **Perception (M5).** `core.epistemic.perception.route_perception` is a pure function over authoritative scene state that decides, for each beat, who perceives its content, who perceives only that something happened, and who perceives nothing. It writes one memory per perceiver (ADR-169). The consumer's scene roster is never an input to it. Hearing a claim is recorded separately from believing it; belief in testimony is a gated step that depends on trust, prior knowledge and apparent sincerity (ADR-170).
- **Multi-character play (M5).** A turn can render several characters in sequence, each from its own context (`orchestrator.structured.multi`). The message is then composed from only the beats the output viewpoint perceived (`orchestrator.compose.compose`, over the audience filter in `core.epistemic.audience`); a character viewpoint never receives another character's `think` or `latent` beats.

## Privacy model

Privacy is structural first: a character's generation context is built only from what that character could know. Output scanning (protected-content matching, claim detection) is a secondary, measured check, not proof that nothing leaked (NFR-PRIV-4). By default, operational logs, metrics and traces carry identifiers, counts and durations, never story text. Content logging is opt-in, time-limited and shows on `/health`.

## What we measure, and where it falls short

The deterministic steps are proven by tests. The model-dependent steps are measured by evals (`epistrel.evals`, `docs/evals/`) against floors in `docs/03-requirements-spec.md`. On the local reference model tier, several of those floors still miss after the engine-side fixes, and were moved to M9: Performance tuning rather than passed silently (ADR-164, ADR-166). The zero-leak floor (NFR-QUAL-1) was not eligible for that move: a live leak blocks its milestone.

## Not built yet

Story States, the world clock, external-data providers and staged write-capable effects are M6. Under Structured, the guarantee table lists State effect validation as "not provided (M6)". Profile switching with backfill, the Standard/Full/Max presets, history rewrite, compaction and export/import are M7. Images are M8.

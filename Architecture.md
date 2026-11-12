# Architecture

This is how the engine is actually built today, through M9. It's the tour, not the blueprint. The full design, including the parts that aren't built yet, is [`docs/02-technology-architecture.md`](https://github.com/nathanpond/Epistrel/blob/main/docs/02-technology-architecture.md). The reasons behind each decision are in the [ADR log](https://github.com/nathanpond/Epistrel/blob/main/docs/05-adr-log.md), which has 186 entries and only ever grows.

---

## The big picture

Epistrel is one FastAPI service (`src/epistrel/api`) built from two layers.

- **The Engine Core** (`src/epistrel/core`) is the part that never guesses. It holds the event log, canon, memories, beliefs, who-can-see-what, retrieval, commits and erasure. It makes no model calls at all.
- **The Orchestrator** (`src/epistrel/orchestrator`) runs the turns. It builds prompts, calls models through the Model Access Layer (`orchestrator.models`), and hands the results back to the Core to check and save. Its background workers (`orchestrator.jobs`) own every timer and sweep.

The Core is never allowed to import the Orchestrator or the API. CI enforces that with `uv run lint-imports` (the `core-does-not-import-orchestrator-or-api` contract in `pyproject.toml`).

**What it runs on:**

- **PostgreSQL 16 with pgvector** is the only infrastructure. Migrations use Alembic, in `migrations/versions`.
- **Models are always somebody else's server.** Calls go out through the `openai` SDK to any OpenAI-compatible endpoint (ADR-150). A model runtime can never become a dependency; `check-deps` blocks it.

---

## The event log is the source of truth

Every change in a story is an event, appended as part of an operation (`core.events`). Everything else is worked out from those events: the transcript, canon, memories and beliefs. Any of it can be rebuilt from the log.

Only four things ever remove events:

1. erasure (right to be forgotten);
2. pruning, which a story has to opt into;
3. audit records reaching the end of their retention period;
4. deleting a whole story.

Erasure and pruning leave a marker behind, so you can see something was removed. Undo, regenerate, truncate and fork never delete anything. They just move the story onto a different timeline.

**Two turns at once.** Rather than locking, the engine re-checks before saving (`core.concurrency.run_with_revalidation`). Each turn notes exactly what it read. If something it relied on changed before it could commit, the turn is generated again rather than saving a stale answer.

---

## Engine profiles: how hard the engine works

Each story runs under one **engine profile**: a versioned bundle of features and settings. The layers stack in this order: deployment defaults, then the profile, then the story's own overrides.

Exactly what each profile promises, step by step, is in [`docs/guarantees.md`](https://github.com/nathanpond/Epistrel/blob/main/docs/guarantees.md). That page is generated from `epistrel.core.profiles.guarantees.GUARANTEES`, so it can't drift from the code.

### Lite

**Lite** (`orchestrator.lite.pipeline.respond`) is one model call per turn, plus guardrail checks when the story's rating needs them. The prompt holds:

- the rating guidance and your instructions;
- pinned memories;
- a rolling summary of older turns;
- the most recent messages.

**What Lite doesn't do:** it doesn't keep characters' knowledge apart, it doesn't filter what each person in the scene sees, and it doesn't check the reply. It's fast and simple, and it's honest about being simple.

### Structured

**Structured** (`orchestrator.structured.pipeline.respond`) runs each turn through **plan → render → detect → verify → repair → compose → commit**. The pieces:

- **Memory and retrieval.** Memories come in tiers and get consolidated over time (`core.memory`). Search combines keywords and meaning, filtered to what the reading character could know (`core.retrieval`).
- **Facts on a timeline.** Claims become structured facts in a canon (`core.canon`). It records both when something is true in the story and when the engine learned it, so you can ask "what did we think was true at turn 40?"
- **Checking the reply.** Claims found in a reply are checked against the record (`orchestrator.verify`). A failure goes through a repair ladder (`orchestrator.repair.ladder`) before the turn's single commit.
  - **The catch:** only the claims we detect get checked. We make no promise about the rest of the prose.
- **Each character's own knowledge.** Every modeled character has a private knowledge partition (`core.epistemic`). Whether a character may read a record depends only on that record's visibility: `objective`, `public`, `engine`, or a named list of characters (ADR-167, `core.visibility`).
  - Beliefs, including wrong ones, are only ever written through one function, `core.epistemic.transitions.transition` (ADR-168). That's what keeps a false belief and a lie consistent.
- **Who saw what.** For every beat of a turn, `core.epistemic.perception.route_perception` decides three things from the real scene state: who perceives the content, who only notices that something happened, and who misses it entirely. Each perceiver gets their own memory (ADR-169).
  - The app's own idea of who's in the room is never an input; only the engine's scene state counts.
  - Hearing a claim is recorded separately from believing it. Whether a character believes it depends on trust, what they already know, and how sincere it sounded (ADR-170).
- **Several characters in one turn.** A turn can render several characters in sequence, each from its own context (`orchestrator.structured.multi`). The final message is put together from only what the reader's viewpoint actually perceived (`orchestrator.compose.compose`, filtered by `core.epistemic.audience`). One character never sees another's private thoughts.

**The Standard, Full and Max presets** are ready-made Structured setups. Each one is "certified" for a set of quality floors on a particular model, and loses that the moment it's edited. Right now none of them is certified on `main`. See [Home](Home) for why.

---

## Images (M8)

Image generation sits behind a port, `ImageGenerator`. It comes with one adapter, for OpenRouter (`orchestrator/images/adapters/openrouter.py`), and you can add others.

**What can have pictures:**

- catalog characters and scenarios;
- scenes in a story;
- since M9, "subjects" that live outside any story or catalog (`core.images.subjects`).

**How an image is made safely** (`core.images.safety`, `orchestrator/images/`):

1. **The prompt is checked before anything is generated.** The minors check uses the characters' *true* ages, not how they look.
2. **The image is generated into private staging.** At this point nothing can link to it, read it, or show it.
3. **The finished image is checked.** Only an image that passes becomes visible.
4. **If a check can't reach a verdict, the image is refused.** Every check fails closed.

**Seeing what you're allowed to see.** A story scene image is built only from what the audience's viewpoint could know: whispers, hidden people and unknown identities stay out.

**Costs** are tracked per story, per catalog entry and per deployment (`core.images.costs`). A cost the provider didn't tell us is reported as unknown, never as zero.

---

## Consumer purposes (M9)

Apps built on Epistrel can register their own model **purposes**: a named prompt template plus an output schema (`/admin/purposes`). They call them with no story (`POST /purposes/{name}/calls`), or inside a story, from one character's point of view (`POST /stories/{id}/purposes/{name}/calls`).

The point is that every model call an app makes can go through Epistrel, so model config, guardrails, content ratings and the minors policy all apply in one place.

**What keeps these templates safe:**

- **They run in a sandbox.** Templates use sandboxed Jinja2, and are checked when you save them (`core.purposes.validation.check_template`), never when they're called. The check refuses:
  - private attributes;
  - includes and imports;
  - filters that aren't Jinja's built-ins;
  - any variable other than `inputs`, `viewpoint` and `story`.
- **Inside a story, a call sees only the character's viewpoint.** It never sees another character's private partition.
- **Some broken templates still save.** A template that can only fail when it runs, such as one calling a method that changes its inputs, can still get through the save check today. The call then fails with a clean 422. M10 tightens this (#857, #858).

---

## Big casts and benching (M9)

**Cast size.** A story's cast is capped by `max_story_cast`: 50 by default, adjustable up to 200. Only full (`major`) characters count. Minor characters a turn invents never do.

**Benching.** You can bench a character to take them out of play while keeping their memories:

- **`sequestered`:** gone from the scene entirely. Costs storage but no work per turn.
- **`present`:** still perceives what happens around them, but never speaks.

Benched characters don't count against the cast limit.

**What a big cast costs.** The README's [Large casts](https://github.com/nathanpond/Epistrel#large-casts) section has the measured numbers. In short, cost follows the characters who actually speak in a turn, not the size of the cast.

---

## Privacy

Privacy starts with structure. A character's prompt is only ever built from what that character could know. Scanning the output afterwards, for protected content and suspicious claims, is a second check that we measure. It isn't proof that nothing leaked (NFR-PRIV-4).

**What the logs see.** By default, logs, metrics and traces carry IDs, counts and timings, never story text. Content logging is opt-in, switches itself off after a while, and shows up on `/health` while it's on.

---

## What we measure, and where it falls short

**Tests prove the parts that never guess.** The parts that depend on a model get measured instead, by evals (`epistrel.evals`, results in `docs/evals/`) against the floors set in `docs/03-requirements-spec.md`.

**Where a floor still misses on a real model,** we move it to the performance-tuning milestone (M11) and say so, rather than quietly passing it (ADR-164, ADR-166, ADR-184). The one exception is the zero-leak floor (NFR-QUAL-1), which can't be moved: a real leak blocks its milestone.

**Speed.** The budgets are measured weekly on GitHub's runners and published in [`docs/perf.md`](https://github.com/nathanpond/Epistrel/blob/main/docs/perf.md). Those runners aren't the reference host, and retrieval there is currently over budget. See [Home](Home).

---

## Coming next

**M10** is planned in full, and changes a few things on this page:

- **Every story gets its own slice of the memory table.** Today all stories share one table with one search index for meaning. With thousands of near-identical memories in other stories, that index can fail to find a story's only memory. Giving each story its own slice (a Postgres partition, with its own search index) fixes that for good (#784, #865, #866, #867). It changes the database layout, so upgrading an existing deployment will mean stopping the engine while its memories are moved into their new slices.
- **Canon reads get cheaper.** Today, checking whether a fact is still current costs one index lookup per candidate row. That check moves to a stored marker (#471).
- **The weekly performance run stops failing every week.** On GitHub's runner, budgets will be reported rather than pass/fail, and retrieval there gets a 200 ms target (#793, #868).

**After that:**

- **M11** tunes the model-dependent quality and re-certifies the presets.
- **M12** is the audit.

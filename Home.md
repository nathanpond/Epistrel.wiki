# Epistrel Engine

Epistrel is a viewpoint-aware memory engine for character/actor GenAI: it tracks what each character knows and believes, and how characters stand in relation to one another and the truth. This repository is the service (Engine Core + Orchestrator). It has no UI; the human-facing test harness is [Epistrel-Console](https://github.com/nathanpond/Epistrel-Console).

The authoritative design is in the repository's [`docs/`](https://github.com/nathanpond/Epistrel/tree/main/docs) folder: the whitepaper, architecture, requirements (stable `FR-`/`NFR-` IDs), testing plan and ADR log. The [README](https://github.com/nathanpond/Epistrel#readme) is the reference for the API surface and configuration. This wiki is the shorter orientation.

## Where things stand

Milestones M0–M7 are closed (M7 on 2026-11-06), and `[tool.epistrel.gates] current_milestone` in `pyproject.toml` is 7. **v0.2.0 shipped on 2026-11-06 and covers M2–M7** ([release](https://github.com/nathanpond/Epistrel/releases/tag/v0.2.0)). M8 (images, plus a set of carried fixes) is next.

What works today, on `main`:

- Two seeded engine profiles. **Lite** runs one generation call per turn over a rolling summary and recent messages. **Structured** adds propositions, a bitemporal canon, memory tiers with hybrid retrieval, verification and repair of the claims detected in a reply, per-character knowledge partitions, beliefs, perception routing and multi-character renders. The **Standard/Full/Max** presets build on Structured; they are certified on one model so far (`claude-haiku-5-5`). [Architecture](Architecture) has the as-built picture.
- The catalog (characters, scenarios, companions), personas, media, ratings and guardrails, ownership and offboarding, message feedback, and right-to-be-forgotten erasure.
- Story States, the world clock and scheduled events, external-data providers, and write-capable effects with a staged lifecycle and outbox (M6).
- Natural-language history rewrite, directives and amendments, profile switching with backfill, pruning, and story export/import (M7).
- Every model call goes to an external OpenAI-compatible endpoint you configure; Epistrel runs no model of its own.

What does not work yet, or is known to fall short:

- Images and the as-recorded history view are M8. `GET /engine-profiles/schema` lists what this deployment has actually delivered.
- Several model-bound quality floors miss on the local reference model tier and were moved to M9: Performance tuning (ADR-164, ADR-166). They are NFR-QUAL-2 (false-contradiction rate), NFR-QUAL-3 (consolidation faithfulness), NFR-QUAL-4 (seed variance on recall/precision), NFR-QUAL-7 (generation conformance) and NFR-QUAL-14. The engine-side causes were fixed in M4; the remaining misses depend on the model.
- On the local reference tier, a three-character sequential turn does not fit the matrix's 300 s deadline (#588, planned for M9).
- The newest release is v0.2.0 (2026-11-06): `ghcr.io/nathanpond/epistrel:0.2.0` (also `0.2`, `0`, `latest`; amd64 and arm64). The `edge` image (`ghcr.io/nathanpond/epistrel:edge`) tracks `main` and is unstable.

## Milestones

| Milestone | State | Link |
|---|---|---|
| M0: Infrastructure | done | [milestone/1](https://github.com/nathanpond/Epistrel/milestone/1) |
| M1: CI & milestone gates | done | [milestone/2](https://github.com/nathanpond/Epistrel/milestone/2) |
| M2: Lite core | done | [milestone/3](https://github.com/nathanpond/Epistrel/milestone/3) |
| M3: Catalog & product surface | done | [milestone/4](https://github.com/nathanpond/Epistrel/milestone/4) |
| M4: Structured memory & verification | done | [milestone/5](https://github.com/nathanpond/Epistrel/milestone/5) |
| M5: Character knowledge & multi-character play | done | [milestone/6](https://github.com/nathanpond/Epistrel/milestone/6) |
| M6: The world | done | [milestone/7](https://github.com/nathanpond/Epistrel/milestone/7) |
| M7: History, profiles & portability | done | [milestone/8](https://github.com/nathanpond/Epistrel/milestone/8) |
| M8: Images | next | [milestone/9](https://github.com/nathanpond/Epistrel/milestone/9) |
| M9: Performance tuning | planned | [milestone/12](https://github.com/nathanpond/Epistrel/milestone/12) |
| M10: Bug fixes & testing | planned | [milestone/10](https://github.com/nathanpond/Epistrel/milestone/10) |
| M11: Audit | planned | [milestone/11](https://github.com/nathanpond/Epistrel/milestone/11) |

M2–M7 shipped in v0.2.0. M11 has no audit run yet.

## Pages

- [Getting Started](Getting-Started): run it, point it at a model, develop and test locally
- [Architecture](Architecture): the as-built shape and the decisions behind it
- Planning: [Issues](https://github.com/nathanpond/Epistrel/issues) and [Milestones](https://github.com/nathanpond/Epistrel/milestones)

# Epistrel Engine

Epistrel is a memory engine for AI characters. It keeps track of what each character knows, what they believe (including things that aren't true), and how they relate to each other and to what actually happened in the story.

This repo is the engine itself: one FastAPI service with no user interface. If you want to poke at it by hand, use [Epistrel-Console](https://github.com/nathanpond/Epistrel-Console), our test harness.

**Where to look for what:**

- **This wiki** gives you the short version: what works, how to run it, and how it's put together.
- **The [README](https://github.com/nathanpond/Epistrel#readme)** is the API and configuration reference.
- **The [`docs/`](https://github.com/nathanpond/Epistrel/tree/main/docs) folder** is the full design: the whitepaper, architecture, requirements, testing plan and decision log. When this wiki and `docs/` disagree, `docs/` wins.

---

## Where things stand

*Updated 2026-12-15.*

- **Built and verified: M0 through M10.** M8 (images) closed on 2026-11-09, M9 (consumer requests) on 2026-11-11 and M10 (bug fixes and testing) on 2026-11-16.
- **Released: v0.4.5** ([release notes](https://github.com/nathanpond/Epistrel/releases/tag/v0.4.5), 2026-12-15). It covers M12 fix rounds 16–45. Turns can now be delivered progressively, one speaker at a time: staged commits, deferred settlement and the delivery stream API. Under the Interactive preset, `stream` is the default and the first speaker's lead arrives early. It also fixes false refusals from the checker, adds the places API and `directive_support`, and closes verify rounds 16–22. The 3–4 s per-message target of epic #1101 is not yet met. `/n8-verify M12` round 23 passed at 5665eb54 (6,774 tests, no blocking bug). It is the `latest` image and ships uncertified under an ADR-208 waiver, as v0.4.0–v0.4.4 did.
- **Earlier: v0.4.4** ([release notes](https://github.com/nathanpond/Epistrel/releases/tag/v0.4.4), 2026-11-28 UTC). It reads the scene as each turn starts (#1060) and widens the model-call revision guard.
- **Earlier: v0.4.1** ([release notes](https://github.com/nathanpond/Epistrel/releases/tag/v0.4.1), 2026-11-23). It is a patch for #1009: structured calls to api.anthropic.com failed for large nested schemas. It ships uncertified under an ADR-208 waiver, as v0.4.0 did.
- **Released: v0.4.0** ([release notes](https://github.com/nathanpond/Epistrel/releases/tag/v0.4.0), 2026-11-23). It covers M11, performance tuning. It is **uncertified**: the owner moved the exit certification (#819) to v2 and waived the release gate for this version only (ADR-208). Known issues #994, #996, #998–#1005 and #924 ship with it. v0.3.0 covered M8–M10, and v0.2.0 covered M2–M7.
- **In progress: M12, real-use fixes and interactive latency.** It holds the M11 test gaps and carries, bugs found in real use (ADR-207), and epic #1101 (3–4 s per visible message). Verification round 23 passed, and the milestone stays open for more fix rounds. Open, not blocking: #1233 and #1239–#1241 (medium) and #1242 (low). The audit is M13.

---

## What works today

Everything below is on `main`.

**Two ways to run a story**

- **Lite** makes one model call per turn. It keeps a rolling summary of the conversation plus the most recent messages.
- **Structured** is the full engine:
  - it turns claims into facts and keeps a timeline of what was true when;
  - it holds memories in tiers, searched by keywords and by meaning;
  - it checks what the model wrote, and repairs it if needed;
  - every character gets a private set of knowledge and beliefs;
  - several characters can take part in one turn, each seeing only what they could see.
- **The Standard, Full and Max presets** are ready-made Structured setups.

**The world around a story**

- Story states, a world clock, scheduled events, and outside data feeds.
- Actions that reach the outside world, with a safe, staged commit (M6).

**History you can change**

- Rewrite history in plain language, steer a turn with directives, and amend earlier facts.
- Switch a story's profile mid-story, with a backfill that catches the old turns up.
- Prune old history, and export or import a whole story (M7).

**Images (M8)**

- Generate images for catalog characters, scenarios and story scenes. This goes through the bundled OpenRouter adapter, or any adapter behind the same interface.
- Every image goes through safety checks.
- Image usage and cost reports.

**For apps built on Epistrel (M9)**

- **Your own model "purposes".** Register a named prompt template with an output schema (`/admin/purposes`) and call it with or without a story. These calls go through the same guardrails, content ratings and minors policy as everything else.
- **Images of people who aren't in any story** (`/subject-images`), such as a game's player portraits.
- **Bigger casts.** The operator sets the limit: 50 by default, up to 200.
- **Benching.** Take a character out of play without losing their memories, and bring them back later.

**The basics**

- A catalog of characters and scenarios, personas, media, ratings and guardrails.
- Ownership, offboarding and message feedback.
- Right-to-be-forgotten erasure.

**One rule that never bends:** every model call goes to an outside, OpenAI-compatible endpoint that you configure. Epistrel never runs a model itself.

---

## What doesn't work yet, or falls short

We'd rather you hear it here than find out the hard way.

- **No preset is certified on `main` right now.** Standard, Full and Max were certified on `claude-haiku-5-5` in M7. M8 changed every preset's fingerprint (#760), which voided those records ([`docs/evals/INDEX.md`](https://github.com/nathanpond/Epistrel/blob/main/docs/evals/INDEX.md)). M11 moved the fingerprints again. The exit certification (#819) is now in v2, so v0.4.0 through v0.4.5 ship uncertified (ADR-208). Each of v0.4.1–v0.4.5 moved the fingerprints again (`MODEL_CALL_REVISION` is now 17).
- **Some quality targets still miss on real models.** False contradictions, summary faithfulness, run-to-run variance and instruction following all fall short. Those are model problems, not engine bugs, so they belong to M11, the performance-tuning milestone (#747, #748, #749 and friends).
- **The image checker isn't certified.** With `claude-haiku-5-5` as the checker, the nudity check missed nothing, but it flagged 9.8% of clean images, against a 10% limit. That counts as a fail, because the rule adds the run-to-run spread before comparing (9.8% + 0.8% is over 10%). The minors check can only be certified by an outside attestation, so for now it's an uncertified backstop (ADR-182).
- **Retrieval is slower on GitHub's runners than our budget allows.** At 50,000 memories, a search takes about 290 ms against a 150 ms budget. On a local Mac it took about 119 ms ([`docs/perf.md`](https://github.com/nathanpond/Epistrel/blob/main/docs/perf.md)). M10 brings the runner figure down to 200 ms (#868), and treats runner numbers as reported, not pass/fail (#793).
- **Our local reference model is too slow for one case.** A three-character turn doesn't finish within 300 seconds there (#588, M11).
- **A few tests fail at random.** The worst one stopped the `edge` image from publishing for the last M9 merge. M10 fixes the known ones and then hunts for more (#834, #816, #864).

---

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
| M8: Images | done | [milestone/9](https://github.com/nathanpond/Epistrel/milestone/9) |
| M9: Consumer requests | done | [milestone/14](https://github.com/nathanpond/Epistrel/milestone/14) |
| M10: Bug fixes & testing | done | [milestone/10](https://github.com/nathanpond/Epistrel/milestone/10) |
| M11: Performance tuning | done (v0.4.0) | [milestone/12](https://github.com/nathanpond/Epistrel/milestone/12) |
| M12: Real-use fixes | in progress (verified round 23; shipped through v0.4.5) | [milestone/15](https://github.com/nathanpond/Epistrel/milestone/15) |
| M13: Audit | planned | [milestone/11](https://github.com/nathanpond/Epistrel/milestone/11) |
| v2 | planned | [milestone/13](https://github.com/nathanpond/Epistrel/milestone/13) |

The milestones were renumbered on 2026-11-09 (ADR-184), so that performance tuning comes after bug fixes and the audit comes last. That's why the link numbers don't line up with the names.

---

## More pages

- **[Getting Started](Getting-Started):** run the engine, point it at a model, and work on it locally.
- **[Architecture](Architecture):** how the engine is built, and why.
- **Planning:** [issues](https://github.com/nathanpond/Epistrel/issues) and [milestones](https://github.com/nathanpond/Epistrel/milestones) on GitHub.

# Getting Started

This page gets you from zero to a running engine, then covers how to work on the code. If you want to play a first story with `curl`, the [README](https://github.com/nathanpond/Epistrel#readme) walks you through it.

---

## Run it with Docker

This is the quickest way in. You get the engine and a database in one go.

```bash
docker compose up            # starts the engine + PostgreSQL 16 with pgvector, migrates, serves http://localhost:8000
curl localhost:8000/health   # should say "ok", with database and worker checks
docker compose down -v       # stops everything and deletes the database volume
```

**Before you use this anywhere but your own machine:** the compose file comes with throwaway values for the database password, the service credential and the config key. Set your own `EPISTREL_DATABASE_URL`, `EPISTREL_SERVICE_CREDENTIALS` and `EPISTREL_CONFIG_KEY`.

**About authentication.** Every API call needs the service credential, with a few exceptions:

- the open routes: `GET /health`, `/metrics`, `/openapi.json`, `/docs` and `/redoc`;
- media fetched through a signed URL.

The full list lives in `epistrel.api.auth` (`EXEMPT_ROUTES`, `SIGNED_ROUTES`). Calls that change something also send an `X-Epistrel-Principal` header, which says who's acting.

**One process or two.** The container runs everything in one process: the API plus a couple of background worker loops (`EPISTREL_WORKER_CONCURRENCY`, default 2). Image jobs have their own cap (`EPISTREL_IMAGE_WORKER_CONCURRENCY`, default 2), so a slow image never holds up a turn. For a bigger setup, run `epistrel serve --mode api` and `epistrel serve --mode worker` separately.

Postgres is the only thing Epistrel depends on. There's no message broker, cache or scheduler to set up.

**Want the latest unreleased code?** Pull `ghcr.io/nathanpond/epistrel:edge`. It tracks `main`, so it has M8 and M9 in it, but it can break without warning. The latest release is `ghcr.io/nathanpond/epistrel:0.2.0`, also tagged `0.2`, `0` and `latest`.

---

## Point it at a model

Epistrel never runs a model itself. Every call goes out to an OpenAI-compatible server that you choose: LM Studio, Ollama, vLLM, or a hosted provider.

You set the model up at runtime, per "purpose" (generation, guardrail checks, summaries, and so on):

```bash
PUT /admin/model-config/{purpose}           # base URL, model, parameters
PUT /admin/model-config/{purpose}/api-key   # the key (stored encrypted, never shown again)
```

Every purpose falls back to `default`, so setting `default` alone is enough to get going. If the model server runs on your machine and Epistrel runs in Docker, the address is `host.docker.internal`.

**To check that a model server answers**, before you wire it in:

```bash
uv run python -m epistrel.tools.model_probe generation "Say hello" \
    --base-url http://localhost:1234/v1 --model <loaded model> --api-key lm-studio
```

**No model handy?** Set `EPISTREL_MODEL_ADAPTER=stub`. You get a predictable fake model that needs nothing. CI uses it for everything except the runs against real models.

**Images** need an image adapter configured as well. The bundled one talks to OpenRouter. Without it, the image routes answer `not_configured`.

---

## Work on it without Docker

You'll need [uv](https://docs.astral.sh/uv/) and Python 3.14, the only version we support (ADR-148).

```bash
uv sync                                       # makes .venv and installs everything
cp .env.example .env                          # then fill in EPISTREL_DATABASE_URL and EPISTREL_SERVICE_CREDENTIALS
uv run --env-file .env alembic upgrade head   # brings your database up to date
uv run --env-file .env epistrel serve         # http://127.0.0.1:8000
```

---

## Tests and checks

The everyday set:

```bash
uv run pytest                 # unit and integration tests
uv run ruff check             # lint
uv run ruff format --check    # formatting
uv run mypy                   # types (strict)
uv run lint-imports           # the core layer must not import the orchestrator or the API
```

**Fair warning: the full suite is big.** Run start to finish on one machine, it takes many hours. CI splits it into parallel shards and finishes in roughly 40 to 60 minutes. While you work, run the tests for the area you touched, and let CI run the rest.

**The database.** Integration tests (marker `integration`) need PostgreSQL. If Docker is running, they start a throwaway database for you. If you'd rather use your own, set `EPISTREL_TEST_DATABASE_URL` (see `tests/conftest.py`).

**Opt-in suites.** Some suites only run when you ask for them by marker with `-m`:

- `live_model` runs against a real model; it needs `EPISTREL_LIVE_BASE_URL`, `EPISTREL_LIVE_MODEL` and `EPISTREL_LIVE_API_KEY`.
- `redteam_long`, `perf_long`, `perf_weekly`, `perf_capacity`, `soak` and `smoke` are the slow ones.

`pyproject.toml` describes each marker under `[tool.pytest.ini_options]`. The scheduled workflows in `.github/workflows/` run these on their own timetable: chaos, perf, red-team and soak.

**The milestone gates.** CI also checks that the design docs, the tests and the code still agree:

```bash
uv run python -m tools.gates check-assignment      # every requirement belongs to exactly one milestone
uv run python -m tools.gates check-parts           # every test part names a valid milestone and requirement
uv run python -m tools.gates check-lexicon         # no test uses a feature from a later milestone
uv run python -m tools.gates check-traceability    # the testing plan matches the requirements and the code
uv run python -m tools.gates check-deps            # no model runtime, broker, cache or scheduler sneaks in
uv run python -m tools.gates check-licenses        # every dependency has an Apache-2.0-compatible license
```

`uv run python -m tools.gates --help` lists a few more architecture checks.

**Generated docs.** CI also checks these are up to date. Run them without `--check` to regenerate:

```bash
uv run python -m epistrel.tools.openapi --check          # docs/openapi.json
uv run python -m epistrel.tools.guarantees --check       # docs/guarantees.md
uv run python -m epistrel.tools.model_guide --check      # docs/models.md (the model guide)
uv run python -m epistrel.tools.capability_map --check   # docs/capability-map.md
uv run python -m epistrel.tools.predicates --check       # docs/predicates.md
uv run python -m epistrel.evals --check                  # docs/evals/INDEX.md
```

`check-deps` and `check-licenses` enforce two of the project's hard rules: no model runtime or infrastructure client among the dependencies, and nothing with a GPL-style license. The test-part checks enforce a third: every requirement and every test belongs to exactly one milestone. `docs/04-testing-plan.md` §13 and `tests/README.md` explain how that works.

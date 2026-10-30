# Getting Started

This page covers running the engine and working on it. The [README](https://github.com/nathanpond/Epistrel#readme) has the full API walkthrough, including a first story and turn played with `curl`.

## Run it with Docker

```bash
docker compose up            # Engine + PostgreSQL 16/pgvector; migrates, then serves http://localhost:8000
curl localhost:8000/health   # status ok, with database and worker checks
docker compose down -v       # stop and drop the database volume
```

The compose file's database password, service credential and config key are dev-only defaults. Set `EPISTREL_DATABASE_URL`, `EPISTREL_SERVICE_CREDENTIALS` and `EPISTREL_CONFIG_KEY` yourself for anything but local use. Every route needs the credential except `GET /health`, `/metrics`, `/openapi.json`, `/docs`, `/redoc` and media content fetched with a signed URL (`epistrel.api.auth.EXEMPT_ROUTES`, `SIGNED_ROUTES`). Every mutating call also sends `X-Epistrel-Principal`.

The container runs in `all` mode: the API plus `EPISTREL_WORKER_CONCURRENCY` worker loops (default 2, `epistrel.config`, `worker_concurrency`) in one process. `epistrel serve --mode api` and `epistrel serve --mode worker` split them. Postgres is the only infrastructure; there is no broker, cache or scheduler.

## Point it at a model

Epistrel runs no model itself. Every call goes to an OpenAI-compatible endpoint (LM Studio, Ollama, vLLM or a hosted provider), configured at runtime per purpose with `PUT /admin/model-config/{purpose}` and `PUT /admin/model-config/{purpose}/api-key`. Every purpose falls back to `default`, so one entry configures them all. From inside the container, a server on the host is `host.docker.internal`.

To check an endpoint directly:

```bash
uv run python -m epistrel.tools.model_probe generation "Say hello" \
    --base-url http://localhost:1234/v1 --model <loaded model> --api-key lm-studio
```

`EPISTREL_MODEL_ADAPTER=stub` swaps in a deterministic stub that needs no endpoint. CI uses it for everything except the live-model runs.

## Develop without Docker

You need [uv](https://docs.astral.sh/uv/) and Python 3.14, the single supported version (ADR-148).

```bash
uv sync                                       # create .venv and install dependencies
cp .env.example .env                          # then set EPISTREL_DATABASE_URL and EPISTREL_SERVICE_CREDENTIALS
uv run --env-file .env alembic upgrade head   # bring the database to the current schema
uv run --env-file .env epistrel serve         # http://127.0.0.1:8000
```

## Tests and checks

```bash
uv run pytest                 # unit + integration
uv run ruff check
uv run ruff format --check
uv run mypy                   # strict
uv run lint-imports           # epistrel.core must not import orchestrator or api
```

Integration tests (marker `integration`) need PostgreSQL. They start a throwaway container through testcontainers when Docker is available, or use `EPISTREL_TEST_DATABASE_URL` when it is set (`tests/conftest.py`). Several suites are deselected unless you name their marker with `-m`: `live_model` (needs `EPISTREL_LIVE_BASE_URL`, `_MODEL` and `_API_KEY`), `redteam_long`, `perf_long`, `perf_weekly`, `perf_capacity`, `soak` and `smoke`. `pyproject.toml` (`[tool.pytest.ini_options]`) describes each one. `chaos`, `perf`, `redteam`, `soak` and the release workflows under `.github/workflows/` run them on a schedule or before publishing.

CI (`.github/workflows/ci.yml`) also runs the milestone gates and checks generated documents for staleness:

```bash
uv run python -m tools.gates check-assignment
uv run python -m tools.gates check-parts --json   # writes build/parts.json, which check-lexicon reads
uv run python -m tools.gates check-lexicon
uv run python -m tools.gates check-traceability
uv run python -m tools.gates check-deps
uv run python -m tools.gates check-licenses
uv run python -m epistrel.tools.guarantees --check
uv run python -m epistrel.tools.openapi --check
```

`check-deps` and `check-licenses` enforce two of the project's invariants: no model runtime and no broker, cache or scheduler client among runtime dependencies, and an Apache-2.0-compatible license on each one. The test-part checks enforce that every requirement and every test part belongs to exactly one milestone (`docs/04-testing-plan.md` §13, `tests/README.md`).

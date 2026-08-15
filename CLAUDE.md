# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

`AGENTS.md` holds the shared agent conventions (repo layout, connector tiers, working conventions). Read it too — this file covers architecture depth and environment specifics rather than repeating it.

## Environment

Python >=3.11. Always work inside the repo virtualenv. `AGENTS.md` gives the POSIX form; **this checkout is Windows**, so:

```powershell
.\.venv\Scripts\Activate.ps1          # PowerShell
# or call the interpreter directly, which avoids activation entirely:
.\.venv\Scripts\python.exe -m pytest
.\.venv\Scripts\pipe.exe validate
```

Plugin discovery goes through `entry_points`, so nothing is visible to the CLI until the package is installed (`pip install -e .`). If `pipe list` or `pipe validate` can't see a connector, that's the first thing to check.

## Commands

```bash
pipe validate                  # THE gate: contract + hygiene + every unit suite. CI runs exactly this.
pipe validate --skip-tests     # contract + hygiene only (seconds)
pipe validate gdrive           # one connector
pipe validate --install        # pip install -e any missing/broken connector dirs first
pipe validate --json           # machine-readable report (what CI uploads)

pytest                         # framework suite only (testpaths = tests)
pytest tests/test_pipeline.py -v
pytest tests/test_pipeline.py::TestPipeline::test_run -v   # single test

ruff check .
mypy src
```

Connector suites need **one pytest process each** — every connector ships a `tests` package and they collide in a shared process:

```bash
cd connectors/gdrive && pytest tests -v
```

`pipe validate` handles this by shelling out one subprocess per connector with `cwd` pinned so the connector-local `tests` wins.

## Architecture

### The data path

Everything moving through the system is a `DataEnvelope` (`core/envelope.py`): `content_type` (MIME), `data` (bytes/str/dict), `source_id`, plus optional `metadata`, `schema`, and `stream` for large payloads. Sources yield them; sinks consume them; nothing else crosses the boundary.

`Pipeline.run()` (`core/pipeline.py`) is the orchestrator, and the per-envelope order matters:

1. **validate configs** (all sources + sink) — raises `ConfigValidationError` before any I/O
2. **pull** — single source streams directly; multiple sources require a `MergeStrategy` (`core/merge.py`)
3. **type match** via `TypeMatcher` (`core/types.py`) — EXACT → WILDCARD → CONVERTER, best (lowest enum) wins; `MatchLevel.NONE` raises `TypeMismatchError`
4. **convert** if the match was CONVERTER
5. **metadata check** against the sink's `metadata_spec` — *warn only*, never fatal
6. **`sink.accepts()`** then **`max_size()`** check
7. **push**

Per-envelope failures are caught and accumulated into `PipelineResult.errors` — one bad envelope does not abort the run. `Pipeline.dry_run()` does steps 1 and 3 only and returns a `CompatibilityReport`; that's what `pipe check` surfaces.

Config resolution is uniform and easy to miss: each connector gets `config.get(connector.name, config)` — a per-connector sub-dict when present, otherwise the whole config object.

### Connectors

`core/connector.py` defines `SourceConnector` (`pull`, `validate_config`), `SinkConnector` (`push`, `validate_config`, `accepts`), and `DuplexConnector` for both. Required class attrs: `name`, `version` (semver), `auth_type`, and `output_types`/`input_types` as MIME lists supporting `*/*` and `type/*` wildcards.

Each connector under `connectors/<name>/` is an independently published package (`aisquare-pipe-<name>`) with its own `pyproject.toml` and version. The established internal split — see `connectors/gdrive/` as the reference implementation:

- `connector.py` — the Source/Sink classes; envelope construction, param handling, policy
- `client.py` — the vendor REST wrapper (auth, retry/backoff, pagination, streaming). **This is the mocking boundary** — connector tests patch here, never the network
- `constants.py` — MIME maps, size thresholds, API bases, retry tuning
- `tests/helpers.py` — builders for mock API payloads; `tests/conftest.py` — credential-shaped fixtures

Connectors compose through the framework, never by importing each other — hygiene enforces this with an AST scan.

### Validation: four layers, one gate

`pipe validate` (`cli/validate.py`) is the whole quality story. Understanding its layers explains most of the repo's structure:

| Layer | Where | What |
|---|---|---|
| **A contract** | `testing/validation.py` | in-process spec + behavior checks, per installed connector |
| **B hygiene** | `testing/hygiene.py` | packaging/isolation/install-state rules over `connectors/<dir>/` (repo checkout only) |
| **C unit** | connector `tests/` | one pytest subprocess per connector |
| **D live** | `tests/test_live.py` | opt-in `--live`; self-skips without env creds |

The key design point: **Layer A checks are plain functions returning `list[CheckResult]`**, so the exact same logic backs three consumers — `pipe validate`, the root `tests/test_connector_contracts.py`, and `connector_compliance_suite()` in `testing/compliance.py`, which connector suites subclass. Add a rule in `validation.py` and all three inherit it. Compliance method names are treated as stable API; new strictness lands in *new* method names, never by tightening an existing one.

**Everything is hermetic by default.** Contract checks run under `no_network()` — a socket guard that blocks INET/INET6 sockets, `create_connection`, and DNS, records each attempt, and then raises. So a connector must answer `validate_config({})` → `False`, `pull({})` → clean error or empty iterator, and `push(garbage, {})` → `PushResult(success=False)` *without* network or credentials. Errors raised on these paths must be `PipeError` or `ValueError` (`CLEAN_ERRORS`); a `KeyError`/`TypeError`/`AttributeError` is read as a crash path and fails the check. This is why connectors carry offline config-shape helpers (e.g. gdrive's `_has_valid_auth_keys`) instead of probing the API.

Exit codes: 0 = clean (warnings allowed), 1 = failures, 2 = usage error. Check ids in the output (`contract.source.pull-no-creds`, `hygiene.version-sync`, …) name the exact rule.

### Adding a connector

`pipe new-connector <name>` scaffolds it. Beyond implementing the interface, three registrations are easy to forget and all are enforced or expected:

1. `[project.entry-points."aisquare_pipe.connectors"]` in the connector's `pyproject.toml` — entry-point name must equal `name` or start with `name-` (`gdrive-source`, `gdrive-sink`)
2. Connector class `version` must equal the `pyproject.toml` version (`hygiene.version-sync`)
3. Add the package to the release matrix in `.github/workflows/publish.yml` — nothing else picks it up

Tier placement (`[popular]` / `[full]` extras in the root `pyproject.toml`) is a separate decision; absence from both is a warning, not a failure. See `AGENTS.md`.

## Known Windows friction

Both are pre-existing and platform-specific — not signals that your change broke something:

- `tests/test_validation.py::TestNoNetworkGuard::test_allows_af_unix` fails with `AttributeError: module 'socket' has no attribute 'AF_UNIX'`. Framework suite is otherwise green (151 passed, 1 failed).
- `pipe validate` reports installed editable connectors as `install-state ... (repo moved?)`. `hygiene.load_dist_info` (`testing/hygiene.py:130`) does `Path(url.removeprefix("file://"))`, and pip writes `file:///N:/Projects/...` on Windows, leaving a leading slash — so the resolved path never equals the connector dir. Verify install state on Linux/CI, or read `direct_url.json` directly, before trusting a "broken install" verdict here.

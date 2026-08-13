# Google Drive Connector Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Ship `aisquare-pipe-gdrive`, a duplex Google Drive connector that pulls files from Drive (exporting Google-native Docs/Sheets/Slides to Office formats) and pushes files back, passing `pipe validate gdrive`.

**Architecture:** A single pip package at `connectors/gdrive/` following the `onedrive` connector's structure exactly — `client.py` wraps the Drive v3 REST API over a `google-auth` `AuthorizedSession`, `connector.py` holds `GDriveSource` and `GDriveSink`, `constants.py` holds URLs/limits/MIME maps. Credentials come from `config`; all runtime options come from `PullParams`/`PushParams`.

**Tech Stack:** Python 3.11+, `requests`, `google-auth` (no `google-api-python-client`), pytest with `unittest.mock`.

## Global Constraints

- All new code lives under `connectors/gdrive/`. Never modify `src/aisquare/pipe/`. The single exception is the `.github/workflows/publish.yml` release matrix in Task 10 — CI config, not framework code, and required for the package to publish.
- Never import another connector's module (`hygiene.no-cross-connector-imports` scans the AST for any `aisquare_pipe_*` root that is not `aisquare_pipe_gdrive`).
- Never write a bare `except:` — always `except Exception:` (`hygiene.no-bare-except`).
- `version = "0.1.0"` must be identical in `pyproject.toml` and on **both** connector classes (`hygiene.version-sync`).
- `requires-python = ">=3.11"`, dependency on `aisquare-pipe>=0.1.0` (`hygiene.requires-python`, `hygiene.framework-dep`).
- Package name `aisquare-pipe-gdrive`, module name `aisquare_pipe_gdrive`, directory `connectors/gdrive/` (`hygiene.package-name`, `hygiene.module-name`).
- `validate_config({})` must return `False` without touching the network. `pull({})` must return an iterator or raise `PipeError`/`ValueError` without touching the network. Both run under a socket guard in `validation.py`.
- Class `name` attributes are `"gdrive-source"` and `"gdrive-sink"`, matching the `local`/`dropbox`/`onedrive` siblings.
- Do **not** add `aisquare-pipe-gdrive` to the root `pyproject.toml` extras. `hygiene.tier-listed` emits a WARNING for this, which is expected and does not fail validation.
- Activate the venv before any Python command.

## Git discipline

- All work happens on `feat/gdrive-connector`. Never commit to `main`.
- The authenticated user (`NishilRathod`) has **no push access** to
  `AISquare-Studio/pipe` (`"push": false`), so pushes go to a personal fork and
  the work lands as a PR.
- One commit per task, [Conventional Commits](https://www.conventionalcommits.org/),
  scope `gdrive` — matching the repo's existing log (`feat(graphify): …`,
  `ci(publish): …`, `fix(composio): …`).
- **Stage explicit paths only — never `git add .` or `git add -A`.** `docs/` is
  untracked and is *not* covered by `.gitignore` (only `docs/_build/` is), so a
  blanket add sweeps this plan document into the PR.
- Before every commit, confirm what is staged:

```bash
git status --short
git diff --cached --stat
```

- Never commit a service-account key, an OAuth token, or a `config.json` used for
  manual testing. The PR template has a checklist line for exactly this.
- Never pass `--no-verify`. Never force-push a branch that is under review.

## Task 0: Environment and repository setup

The clone at `N:\Projects\pipe` has **no `.venv` yet**, the framework is not
installed, and there is no fork to push to — nothing in this plan runs until this
is done once.

- [ ] **Step 1: Create the fork and wire up remotes**

```bash
cd /n/Projects/pipe
gh repo fork AISquare-Studio/pipe --clone=false    # creates NishilRathod/pipe
git remote add fork https://github.com/NishilRathod/pipe.git
git remote -v
```

Expected: `origin` points at `AISquare-Studio/pipe` (pull only), `fork` points at
`NishilRathod/pipe` (the only push target).

- [ ] **Step 2: Create the working branch**

```bash
git fetch origin
git checkout -b feat/gdrive-connector origin/main
```

- [ ] **Step 3: Create the venv and install the framework**

```bash
cd /n/Projects/pipe
python -m venv .venv
source .venv/Scripts/activate   # Git Bash on Windows; use .venv/bin/activate on macOS/Linux
pip install -e ".[dev]"
```

- [ ] **Step 4: Verify the toolchain**

```bash
pipe list
pytest connectors/local/tests -q
```

Expected: `pipe list` prints the registered connectors; the `local` suite passes.
If `pytest connectors/local/tests` fails on imports, run it as
`cd connectors/local && pytest tests` — every later `pytest connectors/gdrive/tests`
in this plan takes the same form.

---

### Task 1: Package skeleton that passes compliance

**Files:**
- Create: `connectors/gdrive/pyproject.toml`
- Create: `connectors/gdrive/README.md`
- Create: `connectors/gdrive/src/aisquare_pipe_gdrive/__init__.py`
- Create: `connectors/gdrive/src/aisquare_pipe_gdrive/constants.py`
- Create: `connectors/gdrive/src/aisquare_pipe_gdrive/connector.py`
- Test: `connectors/gdrive/tests/__init__.py`, `connectors/gdrive/tests/test_compliance.py`

**Interfaces:**
- Consumes: nothing.
- Produces: `GDriveSource` and `GDriveSink` classes (stub `pull`/`push`), plus every constant later tasks import from `constants.py`.

- [ ] **Step 1: Create the directory structure**

```bash
mkdir -p connectors/gdrive/src/aisquare_pipe_gdrive connectors/gdrive/tests
```

- [ ] **Step 2: Write `connectors/gdrive/pyproject.toml`**

```toml
[build-system]
requires = ["setuptools>=68.0"]
build-backend = "setuptools.build_meta"

[project]
name = "aisquare-pipe-gdrive"
version = "0.1.0"
description = "Google Drive connector for aisquare.pipe"
readme = "README.md"
requires-python = ">=3.11"
license = {text = "Apache-2.0"}
authors = [{name = "AISquare Studio"}]
dependencies = [
    "aisquare-pipe>=0.1.0",
    "google-auth>=2.28.0",
    "requests>=2.20.0",
]

[project.optional-dependencies]
dev = ["pytest>=7.0", "pytest-cov", "ruff", "mypy"]

[project.entry-points."aisquare_pipe.connectors"]
gdrive-source = "aisquare_pipe_gdrive.connector:GDriveSource"
gdrive-sink = "aisquare_pipe_gdrive.connector:GDriveSink"

[tool.setuptools.packages.find]
where = ["src"]

[tool.pytest.ini_options]
testpaths = ["tests"]
```

- [ ] **Step 3: Write `connectors/gdrive/src/aisquare_pipe_gdrive/constants.py`**

```python
"""Constants for the Google Drive connector."""

DRIVE_API_BASE = "https://www.googleapis.com/drive/v3"
DRIVE_UPLOAD_BASE = "https://www.googleapis.com/upload/drive/v3"

# OAuth scopes. The sink cannot use drive.file: that scope only grants access to
# files the app itself created, so writing into a pre-existing folder fails.
SCOPE_READONLY = "https://www.googleapis.com/auth/drive.readonly"
SCOPE_FULL = "https://www.googleapis.com/auth/drive"

# Google-native files have no downloadable bytes; they must be exported.
NATIVE_MIME_PREFIX = "application/vnd.google-apps."
FOLDER_MIME = "application/vnd.google-apps.folder"

# Short config key -> native MIME type. export_formats is keyed by short name.
NATIVE_SHORT_NAMES = {
    "document": "application/vnd.google-apps.document",
    "spreadsheet": "application/vnd.google-apps.spreadsheet",
    "presentation": "application/vnd.google-apps.presentation",
    "drawing": "application/vnd.google-apps.drawing",
}

# Native MIME -> default export target (Office formats: highest fidelity,
# round-trippable to onedrive/dropbox).
DEFAULT_EXPORT_FORMATS = {
    "application/vnd.google-apps.document": (
        "application/vnd.openxmlformats-officedocument.wordprocessingml.document"
    ),
    "application/vnd.google-apps.spreadsheet": (
        "application/vnd.openxmlformats-officedocument.spreadsheetml.sheet"
    ),
    "application/vnd.google-apps.presentation": (
        "application/vnd.openxmlformats-officedocument.presentationml.presentation"
    ),
    "application/vnd.google-apps.drawing": "image/png",
}

# Export target -> filename extension, so a downstream file sink writes
# something openable.
EXPORT_EXTENSIONS = {
    "application/vnd.openxmlformats-officedocument.wordprocessingml.document": ".docx",
    "application/vnd.openxmlformats-officedocument.spreadsheetml.sheet": ".xlsx",
    "application/vnd.openxmlformats-officedocument.presentationml.presentation": ".pptx",
    "application/pdf": ".pdf",
    "application/rtf": ".rtf",
    "application/vnd.oasis.opendocument.text": ".odt",
    "text/markdown": ".md",
    "text/csv": ".csv",
    "text/tab-separated-values": ".tsv",
    "text/plain": ".txt",
    "text/html": ".html",
    "image/png": ".png",
    "image/jpeg": ".jpg",
    "image/svg+xml": ".svg",
}

# Drive caps files.export output at 10 MB regardless of target format.
EXPORT_SIZE_LIMIT = 10 * 1024 * 1024  # 10 MB

# Upload: multipart below this limit, resumable session above.
SIMPLE_UPLOAD_LIMIT = 5 * 1024 * 1024  # 5 MB

# Resumable upload chunk size — must be a multiple of 256 KiB.
# Using 8 MiB (= 32 x 256 KiB).
CHUNK_SIZE = 8 * 1024 * 1024  # 8 MB

# Download: stream above this threshold.
STREAM_THRESHOLD = 50 * 1024 * 1024  # 50 MB

# Fields requested from files.list / files.get.
FILE_FIELDS = "id,name,mimeType,size,modifiedTime,md5Checksum,parents,webViewLink"

# Retry config for 429/500/502/503/504 responses.
MAX_RETRIES = 5
INITIAL_BACKOFF = 1.0  # seconds

# Per-request timeout in seconds.
REQUEST_TIMEOUT = 300
```

- [ ] **Step 4: Write `connectors/gdrive/src/aisquare_pipe_gdrive/connector.py` with stub methods**

```python
"""Google Drive source and sink connectors for aisquare.pipe."""

from __future__ import annotations

import logging
from collections.abc import Iterator
from typing import Any

from aisquare.pipe.core.connector import AuthType, SinkConnector, SourceConnector
from aisquare.pipe.core.envelope import (
    DataEnvelope,
    MetaField,
    PullParams,
    PushParams,
    PushResult,
    RateLimit,
)

logger = logging.getLogger("aisquare.pipe.gdrive")


def _has_valid_auth_keys(config: dict[str, Any]) -> bool:
    """Check whether config carries a usable credential set.

    Offline and total — never raises, never touches the network. This is what
    keeps validate_config({}) honest under the compliance socket guard.
    """
    if not isinstance(config, dict):
        return False
    if config.get("access_token"):
        return True
    if config.get("service_account_json"):
        return True
    return all(config.get(k) for k in ("client_id", "client_secret", "refresh_token"))


class GDriveSource(SourceConnector):
    """Pull files from Google Drive via the Drive v3 API."""

    name = "gdrive-source"
    version = "0.1.0"
    output_types = ["*/*"]
    auth_type = AuthType.OAUTH2
    description = "Pull files from Google Drive"
    docs_url = "https://developers.google.com/drive/api/v3/reference"
    metadata_spec = {
        "filename": MetaField(type=str, required=True, description="Original filename"),
        "file_id": MetaField(type=str, required=True, description="Drive file ID"),
        "mime_type": MetaField(
            type=str, required=True, description="MIME type as reported by Drive"
        ),
        "size": MetaField(type=int, required=True, description="File size in bytes"),
        "modified_time": MetaField(
            type=str, required=False, description="ISO timestamp of last modification"
        ),
        "web_view_link": MetaField(
            type=str, required=False, description="Browser URL for the file"
        ),
        "md5_checksum": MetaField(
            type=str, required=False, description="MD5 of the content, when Drive provides one"
        ),
        "parents": MetaField(
            type=list, required=False, description="Parent folder IDs"
        ),
        "exported_from": MetaField(
            type=str,
            required=False,
            description="Original Google-native MIME type, set only on exported files",
        ),
    }

    def pull(
        self, config: dict, params: PullParams | None = None
    ) -> Iterator[DataEnvelope]:
        raise NotImplementedError

    def validate_config(self, config: dict) -> bool:
        return _has_valid_auth_keys(config)

    def supports_streaming(self) -> bool:
        return True

    def rate_limit(self) -> RateLimit | None:
        # Drive's default quota is 12,000 queries per 60 seconds per project.
        return RateLimit(requests_per_minute=12000, concurrent=1)


class GDriveSink(SinkConnector):
    """Push files to Google Drive via the Drive v3 API."""

    name = "gdrive-sink"
    version = "0.1.0"
    input_types = ["*/*"]
    auth_type = AuthType.OAUTH2
    description = "Push files to Google Drive"
    docs_url = "https://developers.google.com/drive/api/v3/reference"
    metadata_spec = {
        "filename": MetaField(type=str, required=True, description="Target filename"),
        "size": MetaField(
            type=int, required=False, description="Byte size, used to pick the upload path"
        ),
    }

    def push(
        self,
        envelope: DataEnvelope,
        config: dict,
        params: PushParams | None = None,
    ) -> PushResult:
        raise NotImplementedError

    def validate_config(self, config: dict) -> bool:
        return _has_valid_auth_keys(config)

    def max_size(self) -> int | None:
        # Drive's per-file ceiling is 5 TB; no practical guard is useful here.
        return None
```

- [ ] **Step 5: Write `connectors/gdrive/src/aisquare_pipe_gdrive/__init__.py`**

```python
"""aisquare-pipe-gdrive — Google Drive source and sink connectors."""

from aisquare_pipe_gdrive.connector import GDriveSink, GDriveSource

__all__ = ["GDriveSource", "GDriveSink"]
```

- [ ] **Step 6: Write `connectors/gdrive/tests/__init__.py` (empty) and `connectors/gdrive/tests/test_compliance.py`**

```python
"""Framework compliance for the Google Drive connectors."""

from aisquare.pipe.testing.compliance import connector_compliance_suite

from aisquare_pipe_gdrive.connector import GDriveSink, GDriveSource


class TestGDriveSourceCompliance(connector_compliance_suite(GDriveSource)):
    pass


class TestGDriveSinkCompliance(connector_compliance_suite(GDriveSink)):
    pass
```

- [ ] **Step 7: Write a minimal `connectors/gdrive/README.md`**

`hygiene.scaffold-files` requires `README.md` to exist. A one-liner is enough for now; Task 9 fills it in.

```markdown
# aisquare-pipe-gdrive

Google Drive source and sink connectors for aisquare.pipe.

Full documentation lands in Task 9.
```

- [ ] **Step 8: Install and run compliance to verify it fails on `pull`**

```bash
source .venv/bin/activate
pip install -e connectors/gdrive
pytest connectors/gdrive/tests/test_compliance.py -v
```

Expected: `test_pull_returns_iterator` and `test_pull_no_creds` FAIL, because `pull` raises `NotImplementedError`, which is not in `CLEAN_ERRORS = (PipeError, ValueError)`. Every other check passes.

- [ ] **Step 9: Make `pull` and `push` compliance-clean**

Replace the two stub bodies. `pull` must be a generator that yields nothing rather than raising, and `push` must return a failure result rather than raising.

```python
    def pull(
        self, config: dict, params: PullParams | None = None
    ) -> Iterator[DataEnvelope]:
        if not _has_valid_auth_keys(config):
            raise ConfigValidationError(
                "gdrive config requires 'service_account_json', or "
                "'client_id' + 'client_secret' + 'refresh_token', or 'access_token'"
            )
        return
        yield  # pragma: no cover — makes this a generator
```

```python
    def push(
        self,
        envelope: DataEnvelope,
        config: dict,
        params: PushParams | None = None,
    ) -> PushResult:
        if not _has_valid_auth_keys(config):
            return PushResult(success=False, error="gdrive config is missing credentials")
        return PushResult(success=False, error="not implemented")
```

Add the import at the top of `connector.py`:

```python
from aisquare.pipe.errors import ConfigValidationError
```

- [ ] **Step 10: Run compliance to verify it passes**

```bash
pytest connectors/gdrive/tests -v
```

Expected: all tests PASS.

- [ ] **Step 11: Run the full validator**

```bash
pipe validate gdrive
```

Expected: contract and hygiene layers pass. One WARNING for `hygiene.tier-listed` (not in `[popular]`/`[full]`) — this is intentional and does not fail the run.

- [ ] **Step 12: Commit**

The branch already exists from Task 0. Check what is staged before committing —
`connectors/gdrive` only, no `docs/`, no `.venv`.

```bash
git add connectors/gdrive
git status --short
git commit -m "feat(gdrive): scaffold Google Drive connector package"
```

---

### Task 2: Client construction and credential resolution

**Files:**
- Create: `connectors/gdrive/src/aisquare_pipe_gdrive/client.py`
- Test: `connectors/gdrive/tests/conftest.py`, `connectors/gdrive/tests/test_client.py`

**Interfaces:**
- Consumes: constants from Task 1.
- Produces: `GDriveClient(config: dict)` with `_session` (an `AuthorizedSession`), `_request(method, url, **kw) -> requests.Response`, and `validate() -> bool`. Tasks 3, 4 and 7 add methods to this class.

- [ ] **Step 1: Write `connectors/gdrive/tests/conftest.py`**

```python
"""Shared pytest fixtures for Google Drive connector tests."""

from __future__ import annotations

from unittest.mock import MagicMock, patch

import pytest


@pytest.fixture
def sample_config() -> dict:
    return {"access_token": "test-token-abc"}


@pytest.fixture
def sample_config_refresh() -> dict:
    return {
        "client_id": "test-client-id",
        "client_secret": "test-client-secret",
        "refresh_token": "test-refresh-token",
    }


@pytest.fixture
def sample_service_account() -> dict:
    return {
        "type": "service_account",
        "project_id": "test-project",
        "private_key_id": "key-id",
        "private_key": "-----BEGIN PRIVATE KEY-----\nfake\n-----END PRIVATE KEY-----\n",
        "client_email": "svc@test-project.iam.gserviceaccount.com",
        "token_uri": "https://oauth2.googleapis.com/token",
    }


@pytest.fixture
def mock_session():
    """Patch AuthorizedSession so no credentials or network are needed."""
    with patch("aisquare_pipe_gdrive.client.AuthorizedSession") as cls:
        session = MagicMock()
        cls.return_value = session
        yield session
```

- [ ] **Step 2: Write the failing tests in `connectors/gdrive/tests/test_client.py`**

```python
"""GDriveClient — credential resolution, request retry, error mapping."""

from __future__ import annotations

from unittest.mock import MagicMock, patch

import pytest

from aisquare.pipe.errors import ConfigValidationError, PipelineError

from aisquare_pipe_gdrive.client import GDriveClient


class TestCredentialResolution:
    def test_empty_config_raises_config_validation_error(self):
        with pytest.raises(ConfigValidationError):
            GDriveClient({})

    def test_access_token_config_builds_client(self, sample_config, mock_session):
        client = GDriveClient(sample_config)
        assert client._session is mock_session

    def test_refresh_token_config_builds_client(self, sample_config_refresh, mock_session):
        client = GDriveClient(sample_config_refresh)
        assert client._session is mock_session

    def test_service_account_dict_builds_client(self, sample_service_account, mock_session):
        with patch(
            "aisquare_pipe_gdrive.client.service_account.Credentials."
            "from_service_account_info"
        ) as from_info:
            from_info.return_value = MagicMock()
            GDriveClient({"service_account_json": sample_service_account})
        from_info.assert_called_once()

    def test_service_account_path_builds_client(self, tmp_path, sample_service_account, mock_session):
        import json

        key_file = tmp_path / "svc.json"
        key_file.write_text(json.dumps(sample_service_account))
        with patch(
            "aisquare_pipe_gdrive.client.service_account.Credentials."
            "from_service_account_file"
        ) as from_file:
            from_file.return_value = MagicMock()
            GDriveClient({"service_account_json": str(key_file)})
        from_file.assert_called_once()

    def test_service_account_subject_applies_delegation(
        self, sample_service_account, mock_session
    ):
        creds = MagicMock()
        with patch(
            "aisquare_pipe_gdrive.client.service_account.Credentials."
            "from_service_account_info"
        ) as from_info:
            from_info.return_value = creds
            GDriveClient(
                {
                    "service_account_json": sample_service_account,
                    "subject": "user@example.com",
                }
            )
        creds.with_subject.assert_called_once_with("user@example.com")

    def test_service_account_takes_precedence_over_refresh_token(
        self, sample_service_account, sample_config_refresh, mock_session
    ):
        merged = {**sample_config_refresh, "service_account_json": sample_service_account}
        with patch(
            "aisquare_pipe_gdrive.client.service_account.Credentials."
            "from_service_account_info"
        ) as from_info:
            from_info.return_value = MagicMock()
            GDriveClient(merged)
        from_info.assert_called_once()


class TestRequest:
    def test_success_returns_response(self, sample_config, mock_session):
        resp = MagicMock(status_code=200)
        mock_session.request.return_value = resp
        client = GDriveClient(sample_config)
        assert client._request("GET", "https://example.test") is resp

    def test_401_raises_config_validation_error(self, sample_config, mock_session):
        mock_session.request.return_value = MagicMock(status_code=401, text="bad creds")
        client = GDriveClient(sample_config)
        with pytest.raises(ConfigValidationError):
            client._request("GET", "https://example.test")

    def test_404_raises_pipeline_error(self, sample_config, mock_session):
        mock_session.request.return_value = MagicMock(status_code=404, text="not found")
        client = GDriveClient(sample_config)
        with pytest.raises(PipelineError):
            client._request("GET", "https://example.test")

    def test_429_retries_then_succeeds(self, sample_config, mock_session):
        throttled = MagicMock(status_code=429, headers={"Retry-After": "0"})
        ok = MagicMock(status_code=200)
        mock_session.request.side_effect = [throttled, ok]
        client = GDriveClient(sample_config)
        with patch("aisquare_pipe_gdrive.client.time.sleep"):
            assert client._request("GET", "https://example.test") is ok
        assert mock_session.request.call_count == 2

    def test_persistent_429_raises_after_max_retries(self, sample_config, mock_session):
        mock_session.request.return_value = MagicMock(
            status_code=429, headers={"Retry-After": "0"}
        )
        client = GDriveClient(sample_config)
        with patch("aisquare_pipe_gdrive.client.time.sleep"):
            with pytest.raises(PipelineError):
                client._request("GET", "https://example.test")

    def test_error_body_is_truncated(self, sample_config, mock_session):
        # Must use a NON-retryable status. 500 is in _RETRY_STATUS, so it would
        # retry to exhaustion and raise the rate-limit message — which carries no
        # body at all, making the length assertion pass vacuously.
        mock_session.request.return_value = MagicMock(status_code=404, text="x" * 5000)
        client = GDriveClient(sample_config)
        with patch("aisquare_pipe_gdrive.client.time.sleep"):
            with pytest.raises(PipelineError) as exc:
                client._request("GET", "https://example.test")
        message = str(exc.value)
        assert len(message) < 1200
        assert message.count("x") < 5000  # fails if _body_tail returned everything
```

- [ ] **Step 3: Run tests to verify they fail**

```bash
pytest connectors/gdrive/tests/test_client.py -v
```

Expected: FAIL — `ModuleNotFoundError: No module named 'aisquare_pipe_gdrive.client'`.

- [ ] **Step 4: Write `connectors/gdrive/src/aisquare_pipe_gdrive/client.py`**

```python
"""Drive v3 REST wrapper for the Google Drive connector.

Auth uses google-auth directly rather than google-api-python-client: the
discovery-based client is heavy and we need only a handful of endpoints.
AuthorizedSession refreshes tokens transparently on each request.

Credentials never reach argv and are never logged — only their kind is.
"""

from __future__ import annotations

import json
import logging
import os
import time
from typing import Any

import requests
from google.auth.transport.requests import AuthorizedSession
from google.oauth2 import service_account
from google.oauth2.credentials import Credentials

from aisquare.pipe.errors import ConfigValidationError, PipelineError

from aisquare_pipe_gdrive.constants import (
    INITIAL_BACKOFF,
    MAX_RETRIES,
    REQUEST_TIMEOUT,
    SCOPE_FULL,
)

logger = logging.getLogger("aisquare.pipe.gdrive")

_RETRY_STATUS = (429, 500, 502, 503, 504)
_ERROR_BODY_LIMIT = 800


class GDriveClient:
    """Wraps the Drive v3 API for file listing, download, export and upload."""

    def __init__(self, config: dict[str, Any]) -> None:
        config = config or {}
        scopes = config.get("scopes") or [SCOPE_FULL]
        credentials = self._resolve_credentials(config, scopes)
        self._session = AuthorizedSession(credentials)
        self._drive_id: str = config.get("drive_id") or ""

    @staticmethod
    def _resolve_credentials(config: dict[str, Any], scopes: list[str]):
        """Build credentials from config. Offline — no network, no token fetch.

        Precedence: service account, then refresh token, then bare access token.
        """
        sa = config.get("service_account_json")
        if sa:
            try:
                if isinstance(sa, dict):
                    creds = service_account.Credentials.from_service_account_info(
                        sa, scopes=scopes
                    )
                elif isinstance(sa, str) and os.path.exists(sa):
                    creds = service_account.Credentials.from_service_account_file(
                        sa, scopes=scopes
                    )
                elif isinstance(sa, str):
                    creds = service_account.Credentials.from_service_account_info(
                        json.loads(sa), scopes=scopes
                    )
                else:
                    raise ConfigValidationError(
                        "gdrive 'service_account_json' must be a dict, a JSON string, "
                        "or a path to a key file"
                    )
            except ConfigValidationError:
                raise
            except Exception as e:  # noqa: BLE001 — message must not leak the key
                raise ConfigValidationError(
                    f"gdrive service account credentials are invalid: {type(e).__name__}"
                ) from e
            subject = config.get("subject")
            if subject:
                creds = creds.with_subject(subject)
            logger.debug("gdrive: authenticating with a service account")
            return creds

        if all(config.get(k) for k in ("client_id", "client_secret", "refresh_token")):
            logger.debug("gdrive: authenticating with an OAuth refresh token")
            return Credentials(
                token=None,
                refresh_token=config["refresh_token"],
                token_uri="https://oauth2.googleapis.com/token",
                client_id=config["client_id"],
                client_secret=config["client_secret"],
                scopes=scopes,
            )

        if config.get("access_token"):
            logger.debug("gdrive: authenticating with a bare access token")
            return Credentials(token=config["access_token"], scopes=scopes)

        raise ConfigValidationError(
            "gdrive config requires 'service_account_json', or "
            "'client_id' + 'client_secret' + 'refresh_token', or 'access_token'"
        )

    def _request(
        self,
        method: str,
        url: str,
        *,
        headers: dict[str, str] | None = None,
        params: dict[str, Any] | None = None,
        json_body: dict | None = None,
        data: bytes | None = None,
        stream: bool = False,
    ) -> requests.Response:
        """Issue a request, retrying on 429/5xx and mapping errors to PipeErrors."""
        for attempt in range(MAX_RETRIES):
            resp = self._session.request(
                method,
                url,
                headers=headers,
                params=params,
                json=json_body,
                data=data,
                stream=stream,
                timeout=REQUEST_TIMEOUT,
            )

            if resp.status_code in _RETRY_STATUS:
                retry_after = resp.headers.get("Retry-After")
                wait = (
                    float(retry_after)
                    if retry_after
                    else INITIAL_BACKOFF * (2**attempt)
                )
                logger.warning(
                    "gdrive throttled (HTTP %d, attempt %d/%d), retrying in %.1fs",
                    resp.status_code,
                    attempt + 1,
                    MAX_RETRIES,
                    wait,
                )
                time.sleep(wait)
                continue

            if resp.status_code in (401, 403) and self._is_auth_failure(resp):
                raise ConfigValidationError(
                    f"gdrive auth failed (HTTP {resp.status_code}): "
                    f"{self._body_tail(resp)}"
                )

            if resp.status_code >= 400:
                raise PipelineError(
                    f"gdrive API error (HTTP {resp.status_code}): {self._body_tail(resp)}"
                )

            return resp

        raise PipelineError(f"gdrive rate limit exceeded after {MAX_RETRIES} retries")

    @staticmethod
    def _is_auth_failure(resp: requests.Response) -> bool:
        """A 401 is always auth; a 403 is auth only when it is not a quota or
        export-size refusal (those are surfaced by their own call sites)."""
        if resp.status_code == 401:
            return True
        return "insufficient" in (resp.text or "").lower()

    @staticmethod
    def _body_tail(resp: requests.Response) -> str:
        """Truncated response body — full bodies can carry tokens back in echoes."""
        return (resp.text or "")[:_ERROR_BODY_LIMIT]

    def validate(self) -> bool:
        """Confirm credentials work by fetching the About resource."""
        self._request(
            "GET",
            f"{DRIVE_API_BASE}/about",
            params={"fields": "user"},
        )
        return True
```

`DRIVE_API_BASE` goes in the constants import alongside `SCOPE_FULL` — never
re-spell a base URL that `constants.py` already defines.

- [ ] **Step 5: Run tests to verify they pass**

```bash
pytest connectors/gdrive/tests/test_client.py -v
```

Expected: all PASS.

- [ ] **Step 6: Commit**

```bash
git add connectors/gdrive
git commit -m "feat(gdrive): add client with credential resolution and retry"
```

---

### Task 3: File listing with pagination and recursion

**Files:**
- Modify: `connectors/gdrive/src/aisquare_pipe_gdrive/client.py`
- Test: `connectors/gdrive/tests/helpers.py`, `connectors/gdrive/tests/test_client.py`

**Interfaces:**
- Consumes: `GDriveClient._request` from Task 2.
- Produces: `GDriveClient.list_files(folder_id: str = "root", recursive: bool = False, query: str = "") -> Iterator[dict]` yielding raw Drive file dicts with the `FILE_FIELDS` keys.

- [ ] **Step 1: Write `connectors/gdrive/tests/helpers.py`**

```python
"""Shared test helpers for building mock Drive API payloads."""

from __future__ import annotations

from typing import Any


def make_file(
    name: str = "document.pdf",
    file_id: str = "file-abc123",
    mime_type: str = "application/pdf",
    size: int = 2048,
    parents: list[str] | None = None,
) -> dict[str, Any]:
    """Create a mock Drive API file resource."""
    return {
        "id": file_id,
        "name": name,
        "mimeType": mime_type,
        "size": str(size),
        "modifiedTime": "2026-06-15T12:00:00.000Z",
        "md5Checksum": "d41d8cd98f00b204e9800998ecf8427e",
        "parents": parents or ["root"],
        "webViewLink": f"https://drive.google.com/file/d/{file_id}/view",
    }


def make_folder(
    name: str = "Documents",
    file_id: str = "folder-abc123",
) -> dict[str, Any]:
    """Create a mock Drive API folder resource. Folders carry no size."""
    return {
        "id": file_id,
        "name": name,
        "mimeType": "application/vnd.google-apps.folder",
        "modifiedTime": "2026-06-15T12:00:00.000Z",
        "parents": ["root"],
        "webViewLink": f"https://drive.google.com/drive/folders/{file_id}",
    }


def make_native(
    name: str = "Report",
    file_id: str = "doc-abc123",
    mime_type: str = "application/vnd.google-apps.document",
) -> dict[str, Any]:
    """Create a mock Google-native file. Native files report no size."""
    return {
        "id": file_id,
        "name": name,
        "mimeType": mime_type,
        "modifiedTime": "2026-06-15T12:00:00.000Z",
        "parents": ["root"],
        "webViewLink": f"https://docs.google.com/document/d/{file_id}/edit",
    }


def make_list_response(
    files: list[dict[str, Any]],
    next_page_token: str | None = None,
) -> dict[str, Any]:
    """Create a mock files.list response."""
    result: dict[str, Any] = {"files": files}
    if next_page_token:
        result["nextPageToken"] = next_page_token
    return result
```

- [ ] **Step 2: Add the failing listing tests to `connectors/gdrive/tests/test_client.py`**

Append to the existing imports at the top of the file, then add the helper and the test class below. The `tests.helpers` import path is what `onedrive` uses — it resolves because `tests/__init__.py` makes `tests` a package, so pytest puts `connectors/gdrive/` on `sys.path`. No `pythonpath` setting is needed.

```python
from tests.helpers import make_file, make_folder, make_list_response


def _json_response(payload: dict) -> MagicMock:
    resp = MagicMock(status_code=200)
    resp.json.return_value = payload
    return resp


class TestListFiles:
    def test_yields_files_from_single_page(self, sample_config, mock_session):
        files = [make_file(name="a.pdf"), make_file(name="b.txt", file_id="file-2")]
        mock_session.request.return_value = _json_response(make_list_response(files))
        client = GDriveClient(sample_config)
        assert [f["name"] for f in client.list_files()] == ["a.pdf", "b.txt"]

    def test_follows_pagination(self, sample_config, mock_session):
        page1 = make_list_response([make_file(name="a.pdf")], next_page_token="tok")
        page2 = make_list_response([make_file(name="b.pdf", file_id="file-2")])
        mock_session.request.side_effect = [
            _json_response(page1),
            _json_response(page2),
        ]
        client = GDriveClient(sample_config)
        assert [f["name"] for f in client.list_files()] == ["a.pdf", "b.pdf"]
        assert mock_session.request.call_count == 2

    def test_scopes_query_to_parent_folder(self, sample_config, mock_session):
        mock_session.request.return_value = _json_response(make_list_response([]))
        client = GDriveClient(sample_config)
        list(client.list_files(folder_id="folder-xyz"))
        sent = mock_session.request.call_args.kwargs["params"]["q"]
        assert "'folder-xyz' in parents" in sent
        assert "trashed = false" in sent

    def test_extra_query_is_conjoined(self, sample_config, mock_session):
        mock_session.request.return_value = _json_response(make_list_response([]))
        client = GDriveClient(sample_config)
        list(client.list_files(query="mimeType = 'application/pdf'"))
        sent = mock_session.request.call_args.kwargs["params"]["q"]
        assert "mimeType = 'application/pdf'" in sent
        assert " and " in sent

    def test_recursive_descends_into_subfolders(self, sample_config, mock_session):
        root_page = make_list_response([make_folder(file_id="sub-1"), make_file()])
        sub_page = make_list_response([make_file(name="nested.txt", file_id="file-9")])
        mock_session.request.side_effect = [
            _json_response(root_page),
            _json_response(sub_page),
        ]
        client = GDriveClient(sample_config)
        names = [f["name"] for f in client.list_files(recursive=True)]
        assert "nested.txt" in names

    def test_non_recursive_does_not_descend(self, sample_config, mock_session):
        mock_session.request.return_value = _json_response(
            make_list_response([make_folder(file_id="sub-1")])
        )
        client = GDriveClient(sample_config)
        list(client.list_files(recursive=False))
        assert mock_session.request.call_count == 1

    def test_shared_drive_params_included_when_drive_id_set(self, sample_config, mock_session):
        mock_session.request.return_value = _json_response(make_list_response([]))
        client = GDriveClient({**sample_config, "drive_id": "drive-123"})
        list(client.list_files())
        params = mock_session.request.call_args.kwargs["params"]
        assert params["driveId"] == "drive-123"
        assert params["corpora"] == "drive"
        assert params["includeItemsFromAllDrives"] is True
        assert params["supportsAllDrives"] is True
```

- [ ] **Step 3: Run tests to verify they fail**

```bash
pytest connectors/gdrive/tests/test_client.py::TestListFiles -v
```

Expected: FAIL with `AttributeError: 'GDriveClient' object has no attribute 'list_files'`.

- [ ] **Step 4: Add `list_files` to `client.py`**

Add `from collections.abc import Iterator` to the imports, add `DRIVE_API_BASE, FILE_FIELDS, FOLDER_MIME` to the constants import, then append this method to `GDriveClient`:

```python
    def _shared_drive_params(self) -> dict[str, Any]:
        """Params that let a query see shared drives, when one is configured."""
        if not self._drive_id:
            return {}
        return {
            "driveId": self._drive_id,
            "corpora": "drive",
            "includeItemsFromAllDrives": True,
            "supportsAllDrives": True,
        }

    def list_files(
        self,
        folder_id: str = "root",
        recursive: bool = False,
        query: str = "",
    ) -> Iterator[dict[str, Any]]:
        """Yield Drive file resources under folder_id, following pagination.

        Folders are yielded like any other item; callers filter them out. When
        recursive is set, subfolders are descended into breadth-first after the
        current level is exhausted.
        """
        clauses = [f"'{folder_id}' in parents", "trashed = false"]
        if query:
            clauses.append(f"({query})")
        params: dict[str, Any] = {
            "q": " and ".join(clauses),
            "fields": f"nextPageToken, files({FILE_FIELDS})",
            "pageSize": 100,
            **self._shared_drive_params(),
        }

        subfolders: list[str] = []
        page_token: str | None = None
        while True:
            if page_token:
                params["pageToken"] = page_token
            resp = self._request("GET", f"{DRIVE_API_BASE}/files", params=params)
            payload = resp.json()
            for item in payload.get("files", []):
                if recursive and item.get("mimeType") == FOLDER_MIME:
                    subfolders.append(item["id"])
                yield item
            page_token = payload.get("nextPageToken")
            if not page_token:
                break

        for subfolder_id in subfolders:
            yield from self.list_files(subfolder_id, recursive=True, query=query)
```

- [ ] **Step 5: Run tests to verify they pass**

```bash
pytest connectors/gdrive/tests/test_client.py -v
```

Expected: all PASS.

- [ ] **Step 6: Commit**

```bash
git add connectors/gdrive
git commit -m "feat(gdrive): add paginated, recursive file listing"
```

---

### Task 4: Download and export

**Files:**
- Modify: `connectors/gdrive/src/aisquare_pipe_gdrive/client.py`
- Test: `connectors/gdrive/tests/test_client.py`

**Interfaces:**
- Consumes: `GDriveClient._request` from Task 2.
- Produces: `download(file_id) -> bytes`, `download_stream(file_id) -> IO[bytes]`, `export(file_id, target_mime) -> bytes`.

- [ ] **Step 1: Add the failing tests to `connectors/gdrive/tests/test_client.py`**

```python
class TestDownloadAndExport:
    def test_download_returns_bytes(self, sample_config, mock_session):
        resp = MagicMock(status_code=200, content=b"hello")
        mock_session.request.return_value = resp
        client = GDriveClient(sample_config)
        assert client.download("file-1") == b"hello"
        assert mock_session.request.call_args.kwargs["params"]["alt"] == "media"

    def test_download_stream_returns_readable(self, sample_config, mock_session):
        resp = MagicMock(status_code=200)
        resp.raw = MagicMock()
        mock_session.request.return_value = resp
        client = GDriveClient(sample_config)
        stream = client.download_stream("file-1")
        assert hasattr(stream, "read")
        assert mock_session.request.call_args.kwargs["stream"] is True

    def test_export_returns_bytes_and_sends_target_mime(self, sample_config, mock_session):
        resp = MagicMock(status_code=200, content=b"docx-bytes")
        mock_session.request.return_value = resp
        client = GDriveClient(sample_config)
        target = (
            "application/vnd.openxmlformats-officedocument."
            "wordprocessingml.document"
        )
        assert client.export("doc-1", target) == b"docx-bytes"
        assert mock_session.request.call_args.kwargs["params"]["mimeType"] == target

    def test_export_size_limit_raises_clear_pipeline_error(self, sample_config, mock_session):
        mock_session.request.return_value = MagicMock(
            status_code=403,
            text='{"error": {"errors": [{"reason": "exportSizeLimitExceeded"}]}}',
        )
        client = GDriveClient(sample_config)
        with pytest.raises(PipelineError) as exc:
            client.export("doc-1", "application/pdf")
        assert "10 MB" in str(exc.value)
        assert "doc-1" in str(exc.value)
```

- [ ] **Step 2: Run tests to verify they fail**

```bash
pytest connectors/gdrive/tests/test_client.py::TestDownloadAndExport -v
```

Expected: FAIL with `AttributeError: 'GDriveClient' object has no attribute 'download'`.

- [ ] **Step 3: Add the three methods to `client.py`**

Add `import io` and `from typing import IO` to the imports, and `EXPORT_SIZE_LIMIT` to the constants import.

```python
    def download(self, file_id: str) -> bytes:
        """Download a binary file's content in full."""
        resp = self._request(
            "GET",
            f"{DRIVE_API_BASE}/files/{file_id}",
            params={"alt": "media", **self._shared_drive_params()},
        )
        return resp.content

    def download_stream(self, file_id: str) -> IO[bytes]:
        """Download a file as a stream. The caller must close it."""
        resp = self._request(
            "GET",
            f"{DRIVE_API_BASE}/files/{file_id}",
            params={"alt": "media", **self._shared_drive_params()},
            stream=True,
        )
        resp.raw.decode_content = True
        return resp.raw

    def export(self, file_id: str, target_mime: str) -> bytes:
        """Export a Google-native file to target_mime.

        Drive caps exported output at EXPORT_SIZE_LIMIT regardless of format, and
        signals the refusal as a 403 with reason exportSizeLimitExceeded. That is
        surfaced as a clear PipelineError rather than a bare HTTP error.
        """
        try:
            resp = self._request(
                "GET",
                f"{DRIVE_API_BASE}/files/{file_id}/export",
                params={"mimeType": target_mime},
            )
        except PipelineError as e:
            if "exportSizeLimitExceeded" in str(e):
                limit_mb = EXPORT_SIZE_LIMIT // (1024 * 1024)
                raise PipelineError(
                    f"gdrive cannot export file {file_id}: Drive caps exported "
                    f"content at {limit_mb} MB and this document exceeds it"
                ) from e
            raise
        return resp.content
```

- [ ] **Step 4: Run tests to verify they pass**

```bash
pytest connectors/gdrive/tests/test_client.py -v
```

Expected: all PASS.

- [ ] **Step 5: Commit**

```bash
git add connectors/gdrive
git commit -m "feat(gdrive): add download, streaming download and native export"
```

---

### Task 5: Source pull for binary files

**Files:**
- Modify: `connectors/gdrive/src/aisquare_pipe_gdrive/connector.py`
- Test: `connectors/gdrive/tests/test_source.py`

**Interfaces:**
- Consumes: `GDriveClient.list_files`, `.download`, `.download_stream` from Tasks 3–4.
- Produces: a working `GDriveSource.pull` for non-native files. Task 6 adds the export branch.

- [ ] **Step 1: Write `connectors/gdrive/tests/test_source.py`**

```python
"""GDriveSource.pull — emission shape, filters, streaming, folder skipping."""

from __future__ import annotations

from unittest import mock

import pytest

from aisquare.pipe.core.envelope import PullParams
from aisquare.pipe.errors import ConfigValidationError

from aisquare_pipe_gdrive.connector import GDriveSource
from tests.helpers import make_file, make_folder

CONFIG = {"access_token": "test-token"}


@pytest.fixture()
def fake_client():
    """Patch GDriveClient with a recording fake."""
    inst = mock.Mock()
    inst.download.return_value = b"file-content"
    inst.download_stream.return_value = mock.MagicMock()
    with mock.patch("aisquare_pipe_gdrive.connector.GDriveClient") as cls:
        cls.return_value = inst
        yield inst


class TestPull:
    def test_emits_one_envelope_per_file(self, fake_client):
        fake_client.list_files.return_value = iter(
            [make_file(name="a.pdf"), make_file(name="b.txt", file_id="file-2")]
        )
        envelopes = list(GDriveSource().pull(dict(CONFIG)))
        assert len(envelopes) == 2

    def test_content_type_comes_from_drive_not_filename(self, fake_client):
        # Deliberately mismatched: Drive says CSV, the name says .pdf.
        fake_client.list_files.return_value = iter(
            [make_file(name="weird.pdf", mime_type="text/csv")]
        )
        env = next(iter(GDriveSource().pull(dict(CONFIG))))
        assert env.content_type == "text/csv"

    def test_metadata_shape(self, fake_client):
        fake_client.list_files.return_value = iter([make_file(name="a.pdf")])
        env = next(iter(GDriveSource().pull(dict(CONFIG))))
        assert env.metadata["filename"] == "a.pdf"
        assert env.metadata["file_id"] == "file-abc123"
        assert env.metadata["mime_type"] == "application/pdf"
        assert env.metadata["size"] == 2048
        assert env.metadata["modified_time"] == "2026-06-15T12:00:00.000Z"
        assert "exported_from" not in env.metadata

    def test_folders_are_skipped(self, fake_client):
        fake_client.list_files.return_value = iter([make_folder(), make_file()])
        envelopes = list(GDriveSource().pull(dict(CONFIG)))
        assert len(envelopes) == 1

    def test_extension_filter(self, fake_client):
        fake_client.list_files.return_value = iter(
            [make_file(name="a.pdf"), make_file(name="b.txt", file_id="file-2")]
        )
        params = PullParams(params={"extensions": [".pdf"]})
        envelopes = list(GDriveSource().pull(dict(CONFIG), params))
        assert [e.metadata["filename"] for e in envelopes] == ["a.pdf"]

    def test_glob_filter(self, fake_client):
        fake_client.list_files.return_value = iter(
            [make_file(name="report.csv"), make_file(name="a.pdf", file_id="file-2")]
        )
        params = PullParams(params={"glob": "*.csv"})
        envelopes = list(GDriveSource().pull(dict(CONFIG), params))
        assert [e.metadata["filename"] for e in envelopes] == ["report.csv"]

    def test_limit_stops_early(self, fake_client):
        fake_client.list_files.return_value = iter(
            [make_file(name=f"f{i}.pdf", file_id=f"file-{i}") for i in range(5)]
        )
        params = PullParams(params={"limit": 2})
        assert len(list(GDriveSource().pull(dict(CONFIG), params))) == 2

    def test_large_file_streams(self, fake_client):
        big = make_file(name="big.bin", size=100 * 1024 * 1024)
        fake_client.list_files.return_value = iter([big])
        env = next(iter(GDriveSource().pull(dict(CONFIG))))
        assert env.stream is not None
        assert env.data == b""
        fake_client.download.assert_not_called()

    def test_small_file_buffers(self, fake_client):
        fake_client.list_files.return_value = iter([make_file(size=1024)])
        env = next(iter(GDriveSource().pull(dict(CONFIG))))
        assert env.data == b"file-content"
        assert env.stream is None
        fake_client.download_stream.assert_not_called()

    def test_folder_id_and_recursive_forwarded(self, fake_client):
        fake_client.list_files.return_value = iter([])
        params = PullParams(params={"folder_id": "folder-9", "recursive": True})
        list(GDriveSource().pull(dict(CONFIG), params))
        fake_client.list_files.assert_called_once_with(
            folder_id="folder-9", recursive=True, query=""
        )


class TestValidateConfig:
    def test_empty_config_is_false_and_does_not_raise(self):
        assert GDriveSource().validate_config({}) is False

    def test_access_token_is_true(self):
        assert GDriveSource().validate_config({"access_token": "x"}) is True

    def test_partial_oauth_keys_is_false(self):
        assert GDriveSource().validate_config({"client_id": "x"}) is False


class TestPullNoCreds:
    def test_pull_with_empty_config_raises_clean_error(self):
        gen = GDriveSource().pull({})
        with pytest.raises(ConfigValidationError):
            next(gen)
```

- [ ] **Step 2: Run tests to verify they fail**

```bash
pytest connectors/gdrive/tests/test_source.py -v
```

Expected: FAIL — `pull` currently yields nothing, so the emission tests fail on empty results.

- [ ] **Step 3: Implement `GDriveSource.pull` in `connector.py`**

Add these imports at the top of `connector.py`:

```python
import fnmatch
import os

from aisquare_pipe_gdrive.client import GDriveClient
from aisquare_pipe_gdrive.constants import FOLDER_MIME, STREAM_THRESHOLD
```

Replace the stub `pull` with:

```python
    def pull(
        self, config: dict, params: PullParams | None = None
    ) -> Iterator[DataEnvelope]:
        """Yield a DataEnvelope for each file under the configured folder.

        Supported PullParams keys:
            folder_id (str): Folder to list (default: "root")
            recursive (bool): Descend into subfolders (default: False)
            query (str): Raw Drive query, ANDed with the parent/trashed clauses
            extensions (list[str]): Filter by extension, e.g. [".pdf", ".docx"]
            glob (str): Glob pattern matched against the filename
            limit (int): Maximum number of files to emit
            stream_threshold (int): Byte size above which streaming is used
        """
        client = GDriveClient(config)

        folder_id = params.get("folder_id", "root") if params else "root"
        recursive = params.get("recursive", False) if params else False
        query = params.get("query", "") if params else ""
        extensions = params.get("extensions", None) if params else None
        glob_pattern = params.get("glob", None) if params else None
        limit = params.get("limit", None) if params else None
        stream_threshold = (
            params.get("stream_threshold", STREAM_THRESHOLD)
            if params
            else STREAM_THRESHOLD
        )

        count = 0
        for item in client.list_files(
            folder_id=folder_id, recursive=recursive, query=query
        ):
            if item.get("mimeType") == FOLDER_MIME:
                continue

            name = item.get("name", "")

            if extensions:
                ext = os.path.splitext(name)[1].lower()
                if ext not in extensions:
                    continue

            if glob_pattern and not fnmatch.fnmatch(name, glob_pattern):
                continue

            if limit is not None and count >= limit:
                return

            envelope = self._build_envelope(client, item, stream_threshold)
            if envelope is None:
                continue

            yield envelope
            count += 1

    def _build_envelope(
        self,
        client: GDriveClient,
        item: dict[str, Any],
        stream_threshold: int,
    ) -> DataEnvelope | None:
        """Turn one Drive file resource into an envelope, or None to skip it."""
        mime_type = item.get("mimeType", "application/octet-stream")
        size = int(item.get("size") or 0)
        metadata = self._base_metadata(item, size)

        if size > stream_threshold:
            return DataEnvelope(
                content_type=mime_type,
                data=b"",
                source_id=self.name,
                stream=client.download_stream(item["id"]),
                metadata=metadata,
            )

        return DataEnvelope(
            content_type=mime_type,
            data=client.download(item["id"]),
            source_id=self.name,
            metadata=metadata,
        )

    @staticmethod
    def _base_metadata(item: dict[str, Any], size: int) -> dict[str, Any]:
        """Metadata common to every emitted envelope."""
        metadata: dict[str, Any] = {
            "filename": item.get("name", ""),
            "file_id": item.get("id", ""),
            "mime_type": item.get("mimeType", ""),
            "size": size,
        }
        for src_key, dst_key in (
            ("modifiedTime", "modified_time"),
            ("webViewLink", "web_view_link"),
            ("md5Checksum", "md5_checksum"),
            ("parents", "parents"),
        ):
            if item.get(src_key):
                metadata[dst_key] = item[src_key]
        return metadata
```

- [ ] **Step 4: Run tests to verify they pass**

```bash
pytest connectors/gdrive/tests -v
```

Expected: all PASS, including the compliance suite.

- [ ] **Step 5: Commit**

```bash
git add connectors/gdrive
git commit -m "feat(gdrive): implement source pull for binary files"
```

---

### Task 6: Google-native export path

**Files:**
- Modify: `connectors/gdrive/src/aisquare_pipe_gdrive/connector.py`
- Test: `connectors/gdrive/tests/test_source.py`

**Interfaces:**
- Consumes: `GDriveClient.export` from Task 4; `_build_envelope` and `_base_metadata` from Task 5.
- Produces: native-file handling inside `_build_envelope`, plus a module-level `_resolve_export_formats(overrides) -> dict[str, str]`.

- [ ] **Step 1: Add the failing tests to `connectors/gdrive/tests/test_source.py`**

```python
from tests.helpers import make_native

DOCX = "application/vnd.openxmlformats-officedocument.wordprocessingml.document"
XLSX = "application/vnd.openxmlformats-officedocument.spreadsheetml.sheet"


class TestNativeExport:
    def test_google_doc_exports_to_docx_by_default(self, fake_client):
        fake_client.export.return_value = b"docx-bytes"
        fake_client.list_files.return_value = iter([make_native(name="Report")])
        env = next(iter(GDriveSource().pull(dict(CONFIG))))
        assert env.content_type == DOCX
        assert env.data == b"docx-bytes"
        fake_client.export.assert_called_once_with("doc-abc123", DOCX)

    def test_exported_filename_gains_extension(self, fake_client):
        fake_client.export.return_value = b"docx-bytes"
        fake_client.list_files.return_value = iter([make_native(name="Report")])
        env = next(iter(GDriveSource().pull(dict(CONFIG))))
        assert env.metadata["filename"] == "Report.docx"

    def test_exported_from_records_original_type(self, fake_client):
        fake_client.export.return_value = b"docx-bytes"
        fake_client.list_files.return_value = iter([make_native(name="Report")])
        env = next(iter(GDriveSource().pull(dict(CONFIG))))
        assert env.metadata["exported_from"] == "application/vnd.google-apps.document"

    def test_spreadsheet_exports_to_xlsx(self, fake_client):
        fake_client.export.return_value = b"xlsx-bytes"
        fake_client.list_files.return_value = iter(
            [make_native(name="Budget", mime_type="application/vnd.google-apps.spreadsheet")]
        )
        env = next(iter(GDriveSource().pull(dict(CONFIG))))
        assert env.content_type == XLSX
        assert env.metadata["filename"] == "Budget.xlsx"

    def test_export_formats_override_by_short_name(self, fake_client):
        fake_client.export.return_value = b"md-bytes"
        fake_client.list_files.return_value = iter([make_native(name="Report")])
        params = PullParams(params={"export_formats": {"document": "text/markdown"}})
        env = next(iter(GDriveSource().pull(dict(CONFIG), params)))
        assert env.content_type == "text/markdown"
        assert env.metadata["filename"] == "Report.md"

    def test_unsupported_native_type_is_skipped(self, fake_client):
        form = make_native(name="Survey", mime_type="application/vnd.google-apps.form")
        fake_client.list_files.return_value = iter([form, make_file(name="a.pdf")])
        envelopes = list(GDriveSource().pull(dict(CONFIG)))
        assert [e.metadata["filename"] for e in envelopes] == ["a.pdf"]
        fake_client.export.assert_not_called()

    def test_skip_google_native_bypasses_export(self, fake_client):
        fake_client.list_files.return_value = iter(
            [make_native(name="Report"), make_file(name="a.pdf")]
        )
        params = PullParams(params={"skip_google_native": True})
        envelopes = list(GDriveSource().pull(dict(CONFIG), params))
        assert [e.metadata["filename"] for e in envelopes] == ["a.pdf"]
        fake_client.export.assert_not_called()

    def test_existing_extension_is_not_doubled(self, fake_client):
        fake_client.export.return_value = b"docx-bytes"
        fake_client.list_files.return_value = iter([make_native(name="Report.docx")])
        env = next(iter(GDriveSource().pull(dict(CONFIG))))
        assert env.metadata["filename"] == "Report.docx"
```

- [ ] **Step 2: Run tests to verify they fail**

```bash
pytest connectors/gdrive/tests/test_source.py::TestNativeExport -v
```

Expected: FAIL — native files currently fall through to `download`, so `content_type` stays `application/vnd.google-apps.document`.

- [ ] **Step 3: Implement the export path in `connector.py`**

Extend the constants import:

```python
from aisquare_pipe_gdrive.constants import (
    DEFAULT_EXPORT_FORMATS,
    EXPORT_EXTENSIONS,
    FOLDER_MIME,
    NATIVE_MIME_PREFIX,
    NATIVE_SHORT_NAMES,
    STREAM_THRESHOLD,
)
```

Add this module-level function next to `_has_valid_auth_keys`:

```python
def _resolve_export_formats(overrides: dict[str, str] | None) -> dict[str, str]:
    """Merge user overrides into the default native-MIME -> target-MIME map.

    Overrides are keyed by short name ("document", "spreadsheet", ...) for config
    readability; the returned map is keyed by full native MIME type.
    """
    formats = dict(DEFAULT_EXPORT_FORMATS)
    for short_name, target_mime in (overrides or {}).items():
        native_mime = NATIVE_SHORT_NAMES.get(short_name, short_name)
        formats[native_mime] = target_mime
    return formats
```

In `pull`, read the two new params and pass them through — replace the `stream_threshold` assignment block and the `_build_envelope` call site:

```python
        stream_threshold = (
            params.get("stream_threshold", STREAM_THRESHOLD)
            if params
            else STREAM_THRESHOLD
        )
        export_formats = _resolve_export_formats(
            params.get("export_formats", None) if params else None
        )
        skip_native = params.get("skip_google_native", False) if params else False
```

```python
            envelope = self._build_envelope(
                client, item, stream_threshold, export_formats, skip_native
            )
```

Replace `_build_envelope` with the native-aware version:

```python
    def _build_envelope(
        self,
        client: GDriveClient,
        item: dict[str, Any],
        stream_threshold: int,
        export_formats: dict[str, str],
        skip_native: bool,
    ) -> DataEnvelope | None:
        """Turn one Drive file resource into an envelope, or None to skip it."""
        mime_type = item.get("mimeType", "application/octet-stream")

        if mime_type.startswith(NATIVE_MIME_PREFIX):
            return self._build_exported_envelope(
                client, item, mime_type, export_formats, skip_native
            )

        size = int(item.get("size") or 0)
        metadata = self._base_metadata(item, size)

        if size > stream_threshold:
            return DataEnvelope(
                content_type=mime_type,
                data=b"",
                source_id=self.name,
                stream=client.download_stream(item["id"]),
                metadata=metadata,
            )

        return DataEnvelope(
            content_type=mime_type,
            data=client.download(item["id"]),
            source_id=self.name,
            metadata=metadata,
        )

    def _build_exported_envelope(
        self,
        client: GDriveClient,
        item: dict[str, Any],
        native_mime: str,
        export_formats: dict[str, str],
        skip_native: bool,
    ) -> DataEnvelope | None:
        """Export a Google-native file, or return None when it cannot be exported.

        Native files carry no bytes and report no size, so files.get?alt=media
        fails on them. Forms, Apps Script and Shortcuts have no export path at
        all — those are logged and skipped rather than failing the whole run.
        """
        if skip_native:
            logger.debug("gdrive: skipping native file %r", item.get("name"))
            return None

        target_mime = export_formats.get(native_mime)
        if not target_mime:
            logger.warning(
                "gdrive: no export format for %r (%s) — skipping",
                item.get("name"),
                native_mime,
            )
            return None

        data = client.export(item["id"], target_mime)

        metadata = self._base_metadata(item, len(data))
        metadata["exported_from"] = native_mime
        metadata["mime_type"] = target_mime
        metadata["filename"] = self._with_extension(item.get("name", ""), target_mime)

        return DataEnvelope(
            content_type=target_mime,
            data=data,
            source_id=self.name,
            metadata=metadata,
        )

    @staticmethod
    def _with_extension(name: str, target_mime: str) -> str:
        """Append the export target's extension unless the name already has it."""
        ext = EXPORT_EXTENSIONS.get(target_mime, "")
        if not ext or name.lower().endswith(ext):
            return name
        return f"{name}{ext}"
```

- [ ] **Step 4: Run tests to verify they pass**

```bash
pytest connectors/gdrive/tests -v
```

Expected: all PASS.

- [ ] **Step 5: Commit**

```bash
git add connectors/gdrive
git commit -m "feat(gdrive): export Google-native files to Office formats"
```

---

### Task 7: Upload and folder resolution

**Files:**
- Modify: `connectors/gdrive/src/aisquare_pipe_gdrive/client.py`
- Test: `connectors/gdrive/tests/test_client.py`

**Interfaces:**
- Consumes: `GDriveClient._request` from Task 2.
- Produces: `find_child(name, parent_id) -> dict | None`, `ensure_folder_path(path, parent_id) -> str`, `upload(name, parent_id, mime_type, data) -> dict`, `upload_resumable(name, parent_id, mime_type, stream, size) -> dict`, `update_content(file_id, mime_type, data) -> dict`, `should_chunk(size) -> bool`.

- [ ] **Step 1: Add the failing tests to `connectors/gdrive/tests/test_client.py`**

```python
class TestUpload:
    def test_should_chunk_threshold(self, sample_config, mock_session):
        client = GDriveClient(sample_config)
        assert client.should_chunk(6 * 1024 * 1024) is True
        assert client.should_chunk(1024) is False

    def test_upload_sends_multipart_and_returns_file(self, sample_config, mock_session):
        mock_session.request.return_value = _json_response(
            {"id": "new-1", "name": "a.txt", "webViewLink": "https://drive/x"}
        )
        client = GDriveClient(sample_config)
        result = client.upload("a.txt", "root", "text/plain", b"hello")
        assert result["id"] == "new-1"
        assert mock_session.request.call_args.kwargs["params"]["uploadType"] == "multipart"

    def test_update_content_patches_existing_file(self, sample_config, mock_session):
        mock_session.request.return_value = _json_response({"id": "old-1"})
        client = GDriveClient(sample_config)
        assert client.update_content("old-1", "text/plain", b"new")["id"] == "old-1"
        assert mock_session.request.call_args.args[0] == "PATCH"

    def test_upload_resumable_uploads_in_chunks(self, sample_config, mock_session):
        import io

        session_resp = MagicMock(status_code=200, headers={"Location": "https://upload/x"})
        final = MagicMock(status_code=200)
        final.json.return_value = {"id": "big-1"}
        mock_session.request.side_effect = [session_resp, final]
        client = GDriveClient(sample_config)
        payload = b"z" * 1024
        result = client.upload_resumable(
            "big.bin", "root", "application/octet-stream", io.BytesIO(payload), len(payload)
        )
        assert result["id"] == "big-1"

    def test_find_child_returns_none_when_absent(self, sample_config, mock_session):
        mock_session.request.return_value = _json_response({"files": []})
        client = GDriveClient(sample_config)
        assert client.find_child("nope.txt", "root") is None

    def test_find_child_returns_first_match(self, sample_config, mock_session):
        mock_session.request.return_value = _json_response(
            {"files": [{"id": "f-1", "name": "a.txt"}]}
        )
        client = GDriveClient(sample_config)
        assert client.find_child("a.txt", "root")["id"] == "f-1"

    def test_ensure_folder_path_creates_missing_segments(self, sample_config, mock_session):
        # "a/b": a is missing (create), b is missing (create).
        mock_session.request.side_effect = [
            _json_response({"files": []}),
            _json_response({"id": "folder-a"}),
            _json_response({"files": []}),
            _json_response({"id": "folder-b"}),
        ]
        client = GDriveClient(sample_config)
        assert client.ensure_folder_path("a/b", "root") == "folder-b"

    def test_ensure_folder_path_reuses_existing(self, sample_config, mock_session):
        mock_session.request.return_value = _json_response(
            {"files": [{"id": "folder-a", "name": "a"}]}
        )
        client = GDriveClient(sample_config)
        assert client.ensure_folder_path("a", "root") == "folder-a"

    def test_ensure_folder_path_empty_returns_parent(self, sample_config, mock_session):
        client = GDriveClient(sample_config)
        assert client.ensure_folder_path("", "root") == "root"
```

- [ ] **Step 2: Run tests to verify they fail**

```bash
pytest connectors/gdrive/tests/test_client.py::TestUpload -v
```

Expected: FAIL with `AttributeError: 'GDriveClient' object has no attribute 'should_chunk'`.

- [ ] **Step 3: Add the upload methods to `client.py`**

Add `CHUNK_SIZE, DRIVE_UPLOAD_BASE, FOLDER_MIME, SIMPLE_UPLOAD_LIMIT` to the constants import, then append to `GDriveClient`:

```python
    def should_chunk(self, size: int) -> bool:
        """Return True when a file needs a resumable upload session."""
        return size > SIMPLE_UPLOAD_LIMIT

    def find_child(self, name: str, parent_id: str) -> dict[str, Any] | None:
        """Return the first non-trashed child of parent_id named `name`."""
        escaped = name.replace("\\", "\\\\").replace("'", "\\'")
        resp = self._request(
            "GET",
            f"{DRIVE_API_BASE}/files",
            params={
                "q": (
                    f"name = '{escaped}' and '{parent_id}' in parents "
                    "and trashed = false"
                ),
                "fields": "files(id,name,mimeType)",
                "pageSize": 1,
                **self._shared_drive_params(),
            },
        )
        files = resp.json().get("files", [])
        return files[0] if files else None

    def create_folder(self, name: str, parent_id: str) -> str:
        """Create a folder under parent_id and return its ID."""
        resp = self._request(
            "POST",
            f"{DRIVE_API_BASE}/files",
            json_body={
                "name": name,
                "mimeType": FOLDER_MIME,
                "parents": [parent_id],
            },
            params={"fields": "id", **self._shared_drive_params()},
        )
        return resp.json()["id"]

    def ensure_folder_path(self, path: str, parent_id: str) -> str:
        """Resolve a slash-separated path under parent_id, creating as needed."""
        current = parent_id
        for segment in [s for s in path.split("/") if s]:
            existing = self.find_child(segment, current)
            if existing and existing.get("mimeType") == FOLDER_MIME:
                current = existing["id"]
            else:
                current = self.create_folder(segment, current)
        return current

    def upload(
        self, name: str, parent_id: str, mime_type: str, data: bytes
    ) -> dict[str, Any]:
        """Upload a small file via a multipart request (metadata + content)."""
        metadata = {"name": name, "parents": [parent_id]}
        boundary = "aisquare-pipe-gdrive-boundary"
        body = (
            f"--{boundary}\r\n"
            "Content-Type: application/json; charset=UTF-8\r\n\r\n"
            f"{json.dumps(metadata)}\r\n"
            f"--{boundary}\r\n"
            f"Content-Type: {mime_type}\r\n\r\n"
        ).encode("utf-8") + data + f"\r\n--{boundary}--\r\n".encode("utf-8")

        resp = self._request(
            "POST",
            f"{DRIVE_UPLOAD_BASE}/files",
            headers={"Content-Type": f"multipart/related; boundary={boundary}"},
            params={
                "uploadType": "multipart",
                "fields": "id,name,size,webViewLink",
                **self._shared_drive_params(),
            },
            data=body,
        )
        return resp.json()

    def update_content(
        self, file_id: str, mime_type: str, data: bytes
    ) -> dict[str, Any]:
        """Replace an existing file's content, keeping its ID."""
        resp = self._request(
            "PATCH",
            f"{DRIVE_UPLOAD_BASE}/files/{file_id}",
            headers={"Content-Type": mime_type},
            params={
                "uploadType": "media",
                "fields": "id,name,size,webViewLink",
                **self._shared_drive_params(),
            },
            data=data,
        )
        return resp.json()

    def upload_resumable(
        self,
        name: str,
        parent_id: str,
        mime_type: str,
        stream: IO[bytes],
        size: int,
    ) -> dict[str, Any]:
        """Upload a large file through a resumable session.

        Chunks must be a multiple of 256 KiB; CHUNK_SIZE satisfies that. Drive
        answers each intermediate chunk with 308 and the final chunk with 200/201.
        """
        session = self._request(
            "POST",
            f"{DRIVE_UPLOAD_BASE}/files",
            headers={"X-Upload-Content-Type": mime_type},
            params={"uploadType": "resumable", **self._shared_drive_params()},
            json_body={"name": name, "parents": [parent_id]},
        )
        upload_url = session.headers.get("Location")
        if not upload_url:
            raise PipelineError("gdrive resumable upload session returned no Location")

        offset = 0
        while offset < size:
            chunk = stream.read(CHUNK_SIZE)
            if not chunk:
                break
            end = offset + len(chunk) - 1
            resp = self._session.request(
                "PUT",
                upload_url,
                headers={
                    "Content-Length": str(len(chunk)),
                    "Content-Range": f"bytes {offset}-{end}/{size}",
                },
                data=chunk,
                timeout=REQUEST_TIMEOUT,
            )

            if resp.status_code in _RETRY_STATUS:
                retry_after = resp.headers.get("Retry-After")
                wait = float(retry_after) if retry_after else INITIAL_BACKOFF
                logger.warning("gdrive upload throttled, retrying in %.1fs", wait)
                time.sleep(wait)
                stream.seek(offset)
                continue

            if resp.status_code in (200, 201):
                return resp.json()

            if resp.status_code != 308:
                raise PipelineError(
                    f"gdrive upload chunk failed (HTTP {resp.status_code}): "
                    f"{self._body_tail(resp)}"
                )

            offset += len(chunk)

        raise PipelineError("gdrive upload session ended without a final response")
```

- [ ] **Step 4: Run tests to verify they pass**

```bash
pytest connectors/gdrive/tests/test_client.py -v
```

Expected: all PASS.

- [ ] **Step 5: Commit**

```bash
git add connectors/gdrive
git commit -m "feat(gdrive): add upload, resumable upload and folder resolution"
```

---

### Task 8: Sink push with conflict handling

**Files:**
- Modify: `connectors/gdrive/src/aisquare_pipe_gdrive/connector.py`
- Test: `connectors/gdrive/tests/test_sink.py`

**Interfaces:**
- Consumes: every `GDriveClient` upload method from Task 7.
- Produces: a working `GDriveSink.push`.

- [ ] **Step 1: Write `connectors/gdrive/tests/test_sink.py`**

```python
"""GDriveSink.push — data coercion, conflict modes, failure reporting."""

from __future__ import annotations

import io
from unittest import mock

import pytest

from aisquare.pipe.core.envelope import DataEnvelope, PushParams

from aisquare_pipe_gdrive.connector import GDriveSink

CONFIG = {"access_token": "test-token"}


@pytest.fixture()
def fake_client():
    inst = mock.Mock()
    inst.should_chunk.side_effect = lambda size: size > 5 * 1024 * 1024
    inst.ensure_folder_path.side_effect = lambda path, parent: parent
    inst.find_child.return_value = None
    inst.upload.return_value = {
        "id": "new-1",
        "name": "a.txt",
        "webViewLink": "https://drive/x",
    }
    inst.update_content.return_value = {"id": "old-1", "name": "a.txt"}
    inst.upload_resumable.return_value = {"id": "big-1", "name": "big.bin"}
    with mock.patch("aisquare_pipe_gdrive.connector.GDriveClient") as cls:
        cls.return_value = inst
        yield inst


def _envelope(data=b"hello", filename="a.txt", content_type="text/plain", stream=None):
    return DataEnvelope(
        content_type=content_type,
        data=data,
        source_id="test",
        metadata={"filename": filename},
        stream=stream,
    )


class TestPush:
    def test_uploads_bytes_and_returns_success(self, fake_client):
        result = GDriveSink().push(_envelope(), dict(CONFIG))
        assert result.success is True
        assert result.ref == "new-1"
        assert result.metadata["web_view_link"] == "https://drive/x"

    def test_str_data_is_encoded(self, fake_client):
        GDriveSink().push(_envelope(data="hello"), dict(CONFIG))
        assert fake_client.upload.call_args.args[3] == b"hello"

    def test_dict_data_is_json_encoded(self, fake_client):
        GDriveSink().push(_envelope(data={"k": "v"}), dict(CONFIG))
        assert fake_client.upload.call_args.args[3] == b'{"k": "v"}'

    def test_large_bytes_use_resumable_upload(self, fake_client):
        big = b"z" * (6 * 1024 * 1024)
        result = GDriveSink().push(_envelope(data=big, filename="big.bin"), dict(CONFIG))
        assert result.ref == "big-1"
        fake_client.upload_resumable.assert_called_once()
        fake_client.upload.assert_not_called()

    def test_stream_envelope_uses_resumable_upload(self, fake_client):
        env = _envelope(data=b"", filename="big.bin", stream=io.BytesIO(b"z" * 100))
        env.metadata["size"] = 100
        GDriveSink().push(env, dict(CONFIG))
        fake_client.upload_resumable.assert_called_once()

    def test_target_path_is_resolved(self, fake_client):
        params = PushParams(params={"target_path": "reports/2026"})
        GDriveSink().push(_envelope(), dict(CONFIG), params)
        fake_client.ensure_folder_path.assert_called_once_with("reports/2026", "root")

    def test_missing_filename_is_a_clean_failure(self, fake_client):
        env = DataEnvelope(
            content_type="text/plain", data=b"x", source_id="test", metadata={}
        )
        result = GDriveSink().push(env, dict(CONFIG))
        assert result.success is False
        assert "filename" in (result.error or "")

    def test_client_exception_becomes_failure_result(self, fake_client):
        fake_client.upload.side_effect = RuntimeError("boom")
        result = GDriveSink().push(_envelope(), dict(CONFIG))
        assert result.success is False
        assert "boom" in (result.error or "")

    def test_unsupported_data_type_is_a_clean_failure(self, fake_client):
        env = DataEnvelope(
            content_type="text/plain",
            data=12345,  # type: ignore[arg-type]
            source_id="test",
            metadata={"filename": "a.txt"},
        )
        result = GDriveSink().push(env, dict(CONFIG))
        assert result.success is False
        assert "Unsupported data type" in (result.error or "")


class TestConflictModes:
    def test_fail_mode_refuses_when_file_exists(self, fake_client):
        fake_client.find_child.return_value = {"id": "old-1", "name": "a.txt"}
        result = GDriveSink().push(_envelope(), dict(CONFIG))
        assert result.success is False
        assert "already exists" in (result.error or "")
        fake_client.upload.assert_not_called()

    def test_overwrite_mode_updates_existing(self, fake_client):
        fake_client.find_child.return_value = {"id": "old-1", "name": "a.txt"}
        params = PushParams(params={"conflict": "overwrite"})
        result = GDriveSink().push(_envelope(), dict(CONFIG), params)
        assert result.success is True
        assert result.ref == "old-1"
        fake_client.update_content.assert_called_once()

    def test_rename_mode_uploads_with_suffix(self, fake_client):
        fake_client.find_child.side_effect = [
            {"id": "old-1", "name": "a.txt"},
            None,
        ]
        params = PushParams(params={"conflict": "rename"})
        result = GDriveSink().push(_envelope(), dict(CONFIG), params)
        assert result.success is True
        assert fake_client.upload.call_args.args[0] == "a (1).txt"

    def test_no_conflict_check_when_file_absent(self, fake_client):
        result = GDriveSink().push(_envelope(), dict(CONFIG))
        assert result.success is True
        fake_client.upload.assert_called_once()


class TestValidateConfig:
    def test_empty_config_is_false(self):
        assert GDriveSink().validate_config({}) is False

    def test_max_size_is_none(self):
        assert GDriveSink().max_size() is None
```

- [ ] **Step 2: Run tests to verify they fail**

```bash
pytest connectors/gdrive/tests/test_sink.py -v
```

Expected: FAIL — `push` returns `PushResult(success=False, error="not implemented")`.

- [ ] **Step 3: Implement `GDriveSink.push` in `connector.py`**

Add `import io` and `import json` to the top of `connector.py`, then replace the stub `push`:

```python
    def push(
        self,
        envelope: DataEnvelope,
        config: dict,
        params: PushParams | None = None,
    ) -> PushResult:
        """Upload an envelope's payload to Google Drive.

        Supported PushParams keys:
            folder_id (str): Destination folder ID (default: "root")
            target_path (str): Slash-separated subfolder path, created as needed
            conflict (str): "fail" (default), "overwrite", or "rename"

        Never raises: every failure comes back as PushResult(success=False).
        """
        try:
            filename = envelope.metadata.get("filename")
            if not filename:
                return PushResult(
                    success=False,
                    error="envelope metadata is missing 'filename'",
                )

            client = GDriveClient(config)

            folder_id = params.get("folder_id", "root") if params else "root"
            target_path = params.get("target_path", "") if params else ""
            conflict = params.get("conflict", "fail") if params else "fail"

            parent_id = (
                client.ensure_folder_path(target_path, folder_id)
                if target_path
                else folder_id
            )

            mime_type = envelope.content_type or "application/octet-stream"

            # Stream envelopes always take the resumable path.
            if envelope.stream is not None:
                size = int(envelope.metadata.get("size") or 0)
                resolved = self._resolve_conflict(client, filename, parent_id, conflict)
                if resolved.error:
                    return PushResult(success=False, error=resolved.error)
                if resolved.existing_id and conflict == "overwrite":
                    data = envelope.stream.read()
                    result = client.update_content(resolved.existing_id, mime_type, data)
                else:
                    result = client.upload_resumable(
                        resolved.name, parent_id, mime_type, envelope.stream, size
                    )
                return self._success(result)

            data = self._coerce(envelope.data)
            if data is None:
                return PushResult(
                    success=False,
                    error=f"Unsupported data type: {type(envelope.data).__name__}",
                )

            resolved = self._resolve_conflict(client, filename, parent_id, conflict)
            if resolved.error:
                return PushResult(success=False, error=resolved.error)

            if resolved.existing_id and conflict == "overwrite":
                result = client.update_content(resolved.existing_id, mime_type, data)
            elif client.should_chunk(len(data)):
                result = client.upload_resumable(
                    resolved.name, parent_id, mime_type, io.BytesIO(data), len(data)
                )
            else:
                result = client.upload(resolved.name, parent_id, mime_type, data)

            return self._success(result)

        except Exception as e:  # noqa: BLE001 — push must never raise
            logger.error("gdrive push failed: %s", e)
            return PushResult(success=False, error=str(e))

    @staticmethod
    def _coerce(data: Any) -> bytes | None:
        """Normalize envelope payloads to bytes. None means unsupported."""
        if isinstance(data, bytes):
            return data
        if isinstance(data, str):
            return data.encode("utf-8")
        if isinstance(data, dict):
            return json.dumps(data, ensure_ascii=False).encode("utf-8")
        return None

    def _resolve_conflict(
        self, client: GDriveClient, filename: str, parent_id: str, conflict: str
    ) -> _Resolved:
        """Apply the conflict policy, returning the name to write under.

        Drive permits duplicate names in a folder, so the check is explicit
        rather than delegated to the API.
        """
        existing = client.find_child(filename, parent_id)
        if not existing:
            return _Resolved(name=filename)

        if conflict == "overwrite":
            return _Resolved(name=filename, existing_id=existing["id"])

        if conflict == "rename":
            stem, ext = os.path.splitext(filename)
            for n in range(1, 1000):
                candidate = f"{stem} ({n}){ext}"
                if client.find_child(candidate, parent_id) is None:
                    return _Resolved(name=candidate)
            return _Resolved(
                name=filename,
                error=f"could not find a free name for {filename!r} after 999 tries",
            )

        return _Resolved(
            name=filename,
            error=(
                f"{filename!r} already exists in the target folder "
                "(set conflict to 'overwrite' or 'rename')"
            ),
        )

    @staticmethod
    def _success(result: dict[str, Any]) -> PushResult:
        """Build a PushResult from a Drive file resource."""
        return PushResult(
            success=True,
            ref=result.get("id"),
            metadata={
                "file_id": result.get("id", ""),
                "filename": result.get("name", ""),
                "web_view_link": result.get("webViewLink", ""),
            },
        )
```

Add this dataclass just above `class GDriveSink` (and `from dataclasses import dataclass` to the imports):

```python
@dataclass
class _Resolved:
    """Outcome of applying the sink's conflict policy to a target filename."""

    name: str
    existing_id: str = ""
    error: str = ""
```

- [ ] **Step 4: Run the full suite**

```bash
pytest connectors/gdrive/tests -v
```

Expected: all PASS.

- [ ] **Step 5: Commit**

```bash
git add connectors/gdrive
git commit -m "feat(gdrive): implement sink push with conflict handling"
```

---

### Task 9: Documentation and final validation

**Files:**
- Modify: `connectors/gdrive/README.md`

**Interfaces:**
- Consumes: everything from Tasks 1–8.
- Produces: no code.

- [ ] **Step 1: Write the full `connectors/gdrive/README.md`**

````markdown
# aisquare-pipe-gdrive

Google Drive source and sink connectors for aisquare.pipe.

## Install

```bash
pip install aisquare-pipe-gdrive
```

## Auth

Three credential shapes, in precedence order. Credentials go in `config`; everything
else goes in pull/push params.

**Service account** (recommended for unattended pipelines):

```json
{"gdrive-source": {"service_account_json": "/path/to/key.json"}}
```

`service_account_json` accepts a path, a JSON string, or an inline object. For
Workspace domain-wide delegation, add `"subject": "user@example.com"`.

**OAuth refresh token:**

```json
{"gdrive-source": {
  "client_id": "...", "client_secret": "...", "refresh_token": "..."
}}
```

**Access token** (testing only): `{"access_token": "..."}`.

### Scopes

The source defaults to `drive.readonly`; the sink defaults to full `drive`. The sink
**cannot** use `drive.file` against folders it did not create — that scope only grants
access to files the app itself created, so writing into a pre-existing `folder_id`, and
the `overwrite`/`rename` conflict modes, will fail. Override with `"scopes": [...]` only
when the app owns the target folder.

## Source params

| Key | Default | Meaning |
|---|---|---|
| `folder_id` | `"root"` | Folder to list |
| `recursive` | `false` | Descend into subfolders |
| `query` | `""` | Raw Drive query, ANDed with the parent/trashed clauses |
| `extensions` | — | Filter by extension, e.g. `[".pdf"]` |
| `glob` | — | Glob matched against the filename |
| `limit` | — | Max files to emit |
| `stream_threshold` | 50 MB | Size above which `envelope.stream` is used |
| `export_formats` | Office formats | Override native export targets |
| `skip_google_native` | `false` | Skip Docs/Sheets/Slides entirely |

`content_type` comes from Drive's own `mimeType` field, not from the filename.

## Google-native files

Docs, Sheets and Slides have no downloadable bytes — they are exported. Defaults:

| Native type | Exported as |
|---|---|
| `document` | `.docx` |
| `spreadsheet` | `.xlsx` |
| `presentation` | `.pptx` |
| `drawing` | `.png` |

Override by short name: `{"export_formats": {"document": "text/markdown"}}`.

The exported filename gains the target extension, and `metadata["exported_from"]`
records the original native MIME type.

Two limits worth knowing. Drive caps exported content at **10 MB** regardless of
format; larger documents surface a clear `PipelineError`. Forms, Apps Script and
Shortcuts have no export path at all — they are logged and skipped rather than
failing the run.

## Sink params

| Key | Default | Meaning |
|---|---|---|
| `folder_id` | `"root"` | Destination folder |
| `target_path` | `""` | Slash-separated subfolders, created as needed |
| `conflict` | `"fail"` | `fail`, `overwrite`, or `rename` |

Drive permits duplicate filenames in a folder, so the conflict check is explicit.
`rename` appends ` (1)`, ` (2)`, … before the extension.

`push()` never raises; failures return `PushResult(success=False, error=...)`.

## Shared drives

Set `"drive_id": "..."` in config to target a shared drive. This adds `driveId`,
`corpora=drive`, `includeItemsFromAllDrives` and `supportsAllDrives` to every query.

## Example

```bash
pipe run --source gdrive-source --sink local-sink --config config.json
```

```json
{
  "gdrive-source": {"service_account_json": "/path/to/key.json"},
  "local-sink": {"base_path": "./downloads"}
}
```

## Development

```bash
pip install -e ".[dev]"
pytest tests -v
pipe validate gdrive
```
````

- [ ] **Step 2: Run the full validator**

```bash
source .venv/bin/activate
pip install -e connectors/gdrive
pipe validate gdrive
```

Expected: contract, hygiene and unit layers all pass. One WARNING for
`hygiene.tier-listed` — intentional, since the connector ships standalone.

- [ ] **Step 3: Confirm registry discovery**

```bash
pipe list
```

Expected: `gdrive-source` and `gdrive-sink` both appear.

- [ ] **Step 4: Lint and type-check**

```bash
ruff check connectors/gdrive
mypy connectors/gdrive/src
```

Expected: clean. Fix anything reported.

- [ ] **Step 5: Commit**

```bash
git add connectors/gdrive
git commit -m "docs(gdrive): document auth, params, export policy and limits"
```

---

### Task 10: Add the connector to the release matrix

**Files:**
- Modify: `.github/workflows/publish.yml`

**Interfaces:**
- Consumes: the package name established in Task 1.
- Produces: no code.

`publish.yml` publishes each package in a hardcoded `matrix.package` list. A
connector missing from that list is never published to PyPI. The repo already hit
this: PR #6 added the `github` and `graphify` connectors, and commit `ca82def`
had to follow up with *"ci(publish): add the github + graphify connectors to the
release matrix."* This task avoids repeating that.

- [ ] **Step 1: Add the matrix entry**

In `.github/workflows/publish.yml`, add one line to `matrix.package`, after
`connectors/graphify`:

```yaml
        package:
          - "."
          - connectors/local
          - connectors/dropbox
          - connectors/onedrive
          - connectors/salesforce
          - connectors/docusign
          - connectors/composio
          - connectors/gateway
          - connectors/n8n
          - connectors/github
          - connectors/graphify
          - connectors/gdrive
```

- [ ] **Step 2: Verify nothing else in the file changed**

```bash
git diff .github/workflows/publish.yml
```

Expected: exactly one added line.

- [ ] **Step 3: Commit as its own commit**

Kept separate from the connector commits so the CODEOWNERS-gated CI change is
reviewable on its own — `/.github/` is owned by `@AnmolMajithia`.

```bash
git add .github/workflows/publish.yml
git status --short
git commit -m "ci(publish): add the gdrive connector to the release matrix"
```

---

### Task 11: Push and open the pull request

**Files:**
- Create: `.git/PR_BODY.md` (scratch file, never committed — `.git/` is not tracked)

**Interfaces:**
- Consumes: every commit from Tasks 1–10.
- Produces: an open PR against `AISquare-Studio/pipe`.

- [ ] **Step 1: Audit the branch before pushing**

```bash
git log --oneline origin/main..HEAD
git diff --stat origin/main...HEAD
```

Expected: one commit per task, all Conventional Commits. The diff touches
`connectors/gdrive/**` and `.github/workflows/publish.yml` — **nothing else**. If
`docs/` or `.venv` appears, unstage it and amend before pushing.

- [ ] **Step 2: Confirm no secrets are in the history**

```bash
git log -p origin/main..HEAD | grep -inE "private_key|refresh_token|client_secret|BEGIN PRIVATE|ya29\." || echo "clean"
```

Expected: `clean`. Matches inside `constants.py` key *names* are fine; actual
values are not. Read any hit before proceeding.

- [ ] **Step 3: Push to the fork**

```bash
git push -u fork feat/gdrive-connector
```

- [ ] **Step 4: Write the PR body**

Write `.git/PR_BODY.md` following `.github/PULL_REQUEST_TEMPLATE.md`. The last
checklist item claims connector changes stay inside `connectors/<name>/`, so the
`publish.yml` entry must be called out explicitly or it reads as a violation.

```markdown
## What does this PR do?

Adds `aisquare-pipe-gdrive`, a duplex Google Drive connector — `GDriveSource`
pulls files from Drive and `GDriveSink` pushes them back.

Google Drive is the one member of the consumer file-sync set that `local`,
`dropbox`, and `onedrive` do not already cover. Two behaviours are worth
highlighting for review:

- **`content_type` comes from Drive's own `mimeType` field**, not from sniffing
  the filename as `dropbox` does — Drive reports it authoritatively.
- **Google-native files are exported, not downloaded.** Docs/Sheets/Slides have
  no bytes behind `files.get?alt=media`, so they go through `files.export` with a
  configurable target, defaulting to DOCX/XLSX/PPTX. Types with no export path
  (Forms, Apps Script, Shortcuts) are logged and skipped rather than failing the
  run, and Drive's 10 MB export cap surfaces as a clear `PipelineError`.

Auth supports service accounts (with domain-wide delegation) and OAuth refresh
tokens. The sink defaults to the full `drive` scope rather than `drive.file`,
because `drive.file` only grants access to files the app itself created and so
cannot write into a pre-existing folder.

## Type of change

- [ ] Bug fix
- [ ] New feature
- [x] New connector
- [ ] Documentation
- [ ] Refactor / chore

## Checklist

- [x] `pipe validate` passes locally (contract + hygiene + unit suites)
- [x] Tests added or updated for the change
- [x] Docs / README updated if behavior changed
- [x] No credentials, tokens, or secrets are included in the diff
- [x] Connector changes stay inside `connectors/<name>/` and don't modify framework code

One file falls outside `connectors/gdrive/`: `.github/workflows/publish.yml`, which
needs a matrix entry or the package never publishes to PyPI. It is a separate
commit, and follows the precedent of `ca82def`. No framework code under
`src/aisquare/pipe/` is touched.

`aisquare-pipe-gdrive` is deliberately **not** added to the `[popular]` or `[full]`
extras — per AGENTS.md, "when uncertain, omit; promotion later is simpler than
demotion." `pipe validate` reports this as a WARNING (`hygiene.tier-listed`),
which is expected.
```

- [ ] **Step 5: Open the PR**

```bash
gh pr create --repo AISquare-Studio/pipe \
  --base main --head NishilRathod:feat/gdrive-connector \
  --title "feat(gdrive): add Google Drive source and sink connectors" \
  --body-file .git/PR_BODY.md
```

- [ ] **Step 6: Watch CI**

```bash
gh pr checks --watch
```

`validate.yml` installs the framework plus **every** connector into one
environment on **Python 3.11**, then runs `pipe validate --json`. Two classes of
failure can only appear here: a `google-auth` dependency conflict with another
connector, and any 3.12-only syntax that passed locally. Fix on the branch with a
new commit (`fix(gdrive): …`) and push again — never force-push.

---

## Manual end-to-end verification

Automated tests mock every HTTP call, so run this once against a real Drive before
opening the PR.

- [ ] Create a Drive folder containing: a binary file (PDF or image), a Google Doc,
      a Google Sheet, a Google Form, and a file larger than 50 MB.
- [ ] Pull to local and confirm the Doc arrives as `.docx`, the Sheet as `.xlsx`, the
      Form is skipped with a warning, and the large file streams:

```bash
pipe run --source gdrive-source --sink local-sink --config config.json
```

- [ ] Push back the other direction and exercise each conflict mode:

```bash
pipe run --source local-source --sink gdrive-sink --config config.json
```

Run it three times with `conflict` set to `fail`, `overwrite`, and `rename`, and
confirm each behaves as documented.

- [ ] Confirm a Doc larger than 10 MB produces the clear export-size `PipelineError`
      rather than a bare HTTP 403.

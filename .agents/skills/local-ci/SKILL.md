---
name: local-ci
description: Run every CI check locally — ruff, ty, vulture, jscpd, gitleaks, import-linter, OpenAPI freshness, entry point validation, tech-debt scan, large-file check, deptry, and tests. Use when GitHub Actions is down, out of minutes, or you want a fast pre-push gate.
---

# Local CI

Run the full CI pipeline locally so the team can still ship while Actions is unavailable. Mirrors `.github/workflows/ci.yml`.

```md
Human: Run local CI before I push.
Human: Actions is down — run the full pipeline locally.
Human: Run lint + typecheck + tests locally.
Human: /local-ci
```

## Checks (in order, fast-fail)

Each step exits non-zero on failure. Stop on first failure unless the user says otherwise.

### 1. ruff check (repo root)

```
uvx ruff check .
```

### 2. Tech-debt scan

```
uv run python scripts/tech_debt_scan.py
```

### 3. Large-file check

```
uv run python scripts/large_file_check.py
```

### 4. Vulture (dead code)

```
uvx vulture --config .vulture.toml
```

### 5. jscpd (duplicate code)

```
bunx --bun jscpd --config .jscpd.json src services/api/src services/searcher/src services/indexer/src services/worker/src "pipelines/*/src" --reporters console
```

### 6. gitleaks (secret scanning)

```
gitleaks detect --no-banner --source .
```

If gitleaks is not installed, skip and note it.

### 7. OpenAPI freshness

```
uv run --with pyyaml python scripts/dump_openapi.py
git diff --exit-code services/api/openapi.yaml
```

### 8. Validate entry points

```
python3 scripts/validate_entrypoints.py
```

### 9. deptry (unused/missing deps, report only — always exits 0)

```
for wd in pipelines/video-ingestion pipelines/scene-detection \
  pipelines/keyframe-extraction pipelines/subtitles-extraction \
  pipelines/color-detection pipelines/video-summarization \
  pipelines/keyframe-embedding \
  pipelines/ocr-detection pipelines/object-detection \
  pipelines/document-assembly \
  services/searcher services/indexer services/worker services/api; do
  echo "=== $wd ===" && (cd "$wd" && uvx deptry . || true)
done
```

### 10. import-linter (modularization)

```
uv run --with import-linter --with grimp import-linter lint
```

### 11. ty (type-check, per-package)

```
for wd in shared/logging services/api services/searcher services/indexer services/worker \
  pipelines/video-ingestion pipelines/scene-detection pipelines/keyframe-extraction \
  pipelines/subtitles-extraction pipelines/color-detection \
  pipelines/video-summarization pipelines/keyframe-embedding \
  pipelines/ocr-detection pipelines/object-detection pipelines/document-assembly; do
  echo "=== $wd ===" && (cd "$wd" && uv run --extra test --with ty ty check src tests) || exit 1
done
```

### 12. pytest + coverage + hypothesis (per-package)

Each package's `[tool.pytest.ini_options]` addopts already injects `--cov=src --cov-report=term-missing` (plus `--cov-fail-under=<N>` on most packages), so coverage runs automatically with pytest. Hypothesis property-based tests (keyframe-extraction) also run as normal pytest tests — no special invocation needed.

```
for wd in shared/logging pipelines/video-ingestion pipelines/scene-detection \
  pipelines/keyframe-extraction pipelines/subtitles-extraction \
  pipelines/color-detection pipelines/keyframe-embedding \
  pipelines/ocr-detection pipelines/object-detection \
  pipelines/document-assembly pipelines/video-summarization \
  services/searcher services/indexer services/worker services/api; do
  echo "=== $wd ===" && (cd "$wd" && uv run --extra test pytest -v) || exit 1
done
```

Coverage thresholds per package (from `cov-fail-under` in each `pyproject.toml`):

| Package | Threshold |
|---|---|
| color-detection | 87% |
| searcher | 71% |
| video-summarization | 68% |
| subtitles-extraction | 65% |
| keyframe-extraction | 59% |
| api | 50% |
| video-ingestion | 37% |
| keyframe-embedding | 32% |
| scene-detection | 33% |
| logging, fs, io, indexer, worker, ocr-detection, object-detection, document-assembly, audio-intent-detection | no threshold (coverage reported only) |

## Report

After all checks pass (or on first failure), report:

- Which check failed and the exit code / key error
- How many checks passed before the failure
- The command to re-run that specific check

## What this skips

- `ruff format` — formatting-only, not a gate. The pre-commit hook catches it.
- `ty check src` on the repo root — the CI `types / repo` matrix job type-checks root CLI; run manually if needed: `uv run --all-extras --with ty ty check src`
- Install step (`uv sync --all-extras` + `uv pip install -e services/*`) — assumed already done in the dev environment.

## Related skills

- `/deslopify` — clean up AI slop from the branch diff before running CI
- `/leave-no-case-behind` — enumerate test cases for a feature before writing them
